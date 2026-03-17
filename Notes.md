# Architecture du projet - Fil Rouge Plateforme

## Stack technique

| Couche | Techno |
|--------|--------|
| **Monorepo** | Turborepo + Bun |
| **API** | NestJS (Express) + TypeORM + PostgreSQL |
| **Frontend** | Next.js 16 (App Router) + TailwindCSS + shadcn/ui |
| **Package partagé** | `@repo/shared` (Zod schemas, types, enums, codes erreur) |
| **Monitoring** | Prometheus + Grafana (`@willsoto/nestjs-prometheus`) |

---

## Authentification (JWT double token)

### Flux login/register

1. L'utilisateur POST `/auth/login` ou `/auth/register`
2. L'API valide les credentials (Argon2 pour le hash)
3. Génère un **access token** (courte durée, 15min prod) et un **refresh token** (7 jours)
4. Les deux sont envoyés en **cookies httpOnly**
5. Le hash du refresh token est stocké en DB (table `refresh_tokens`)

### Refresh token rotation

- À chaque refresh, l'ancien token est supprimé de la DB et un nouveau est créé
- Le token en DB est hashé avec Argon2 (pas stocké en clair)
- Fichier : `apps/api/src/auth/auth.service.ts`

### Cookies

access_token  → httpOnly, secure (prod), sameSite: lax, path: /
refresh_token → httpOnly, secure (prod), sameSite: lax, path: /
XSRF-TOKEN    → NON httpOnly (lisible par JS), secure (prod), sameSite: lax, path: /

- `secure` conditionné par `NODE_ENV === 'production'`
- `clearCookie` dans logout spécifie `path: '/'` pour matcher les cookies créés
- Fichier : `apps/api/src/auth/auth.controller.ts`

---

## Protection des routes

**Passport** est une librairie qui centralise l'authentification. Au lieu d'écrire la logique de vérification à la main dans chaque route, on définit une Strategy — une classe qui décrit où trouver les credentials (cookie, header, body) et comment les vérifier. Dans NestJS, PassportStrategy adapte ces stratégies au framework, et chaque stratégie s'enregistre automatiquement sous un nom (ex: 'jwt', 'local', 'google'). Le Guard (AuthGuard('jwt')) fait le lien : placé sur une route, il demande à Passport d'exécuter la stratégie correspondante. Si la vérification réussit, la méthode validate() est appelée et son retour est injecté dans request.user, rendant l'utilisateur disponible dans tout le reste de la requête. Passport gère uniquement l'authentification (qui est-ce ?) — l'autorisation (a-t-il le droit ?) se gère ensuite avec des guards de rôles ou de permissions par-dessus.

### Côté API (NestJS)

| Guard | Rôle | Fichier |
|-------|------|---------|
| **JwtAuthGuard** | Vérifie le JWT access token (Passport) | `auth/guards/jwt-auth.guard.ts` |
| **RolesGuard** | Vérifie le rôle de l'utilisateur via `@Roles()` | `auth/guards/roles.guard.ts` |
| **CsrfGuard** | Vérifie que le header `X-XSRF-TOKEN` == cookie `XSRF-TOKEN` | `auth/guards/csrf.guard.ts` |
| **ThrottlerGuard** | Rate limiting global (100/min, 500/10min) | `@nestjs/throttler` dans `app.module.ts` |

### Décorateurs custom

- `@CurrentUser()` → extrait `{ userId, role, email }` du JWT payload (`auth/decorators/current-user.decorator.ts`)
- `@Roles(Role.ADMIN)` → définit les rôles requis (`auth/decorators/roles.decorator.ts`)
- `@SkipCsrf()` → bypass le CSRF guard (utilisé sur login, register, refresh, logout) (`auth/decorators/skip-csrf.decorator.ts`)

### Exemple d'utilisation

    @Get('admin-only')
    @UseGuards(JwtAuthGuard, RolesGuard)
    @Roles(Role.ADMIN)
    getAdminData() { ... }

### Côté Frontend (Next.js 16)

**proxy.ts** (remplace middleware.ts depuis Next.js 16) :

- Intercepte **toutes les routes** (sauf assets statiques)
- Si access token valide → laisse passer
- Si access token expiré + refresh token présent → appelle `/auth/refresh` côté serveur (fetch server-to-server), recopie les `Set-Cookie` dans la réponse
- Si aucun token valide → redirige vers `/login`
- Routes publiques (`/login`, `/register`) : redirige vers `/dashboard` si déjà connecté
- Fichier : `apps/web/proxy.ts`

**Layouts serveur (Server Components) :**

- `(auth)/layout.tsx` → `GetSession()` vérifie que l'utilisateur est connecté, sinon `redirect("/login")`
- `(auth)/(admin)/layout.tsx` → vérifie `session.role === Role.ADMIN`, sinon `redirect("/unauthorized")`
- `GetSession()` vérifie le JWT localement avec `jose` + `JWT_ACCESS_SECRET` (server-only)
- Fichier : `apps/web/lib/auth.ts`

### Double couche de protection

1. `proxy.ts` → refresh + auth check avant le rendu
2. Layout serveur → vérification rôle avant envoi du HTML
3. API → `JwtAuthGuard` + `RolesGuard` sur chaque endpoint

---

## CSRF

- **Middleware** (`middlewares/csrf.middleware.ts`) : si pas de cookie `XSRF-TOKEN`, en génère un (crypto.randomBytes)
- **Guard** (`auth/guards/csrf.guard.ts`) : pour chaque requête mutante (POST, PUT, DELETE...), vérifie que `header X-XSRF-TOKEN === cookie XSRF-TOKEN`
- **Skip** : login, register, refresh, logout sont exemptés via `@SkipCsrf()` (pas de token CSRF avant d'être authentifié)
- **Côté client** : Axios est configuré avec `xsrfCookieName: "XSRF-TOKEN"` et `xsrfHeaderName: "X-XSRF-TOKEN"` → envoie automatiquement le header

---

## Rate Limiting

- **Global** : 100 req/min (short) + 500 req/10min (long) — `ThrottlerModule` dans `app.module.ts`
- **Login spécifique** : 5 req/min — `@Throttle({ short: { ttl: 60000, limit: 5 } })` sur `/auth/login`
- Basé sur l'IP par défaut

---

## Gestion des erreurs unifiée

### Shared (`@repo/shared`)

- `ErrorCode` enum : AUTH_INVALID_CREDENTIALS, USER_NOT_FOUND, USER_ALREADY_EXISTS, VALIDATION_ERROR, INTERNAL_SERVER_ERROR, UNAUTHORIZED, FORBIDDEN
- `ApiErrorResponse` interface : { code, statusCode, message, details? }
- `ValidationErrorDetail` interface : { field, message }

### API

- `ApiException` (`common/api.exception.ts`) : exception custom qui structure la réponse avec `ErrorCode`
- `GlobalExceptionFilter` (`common/global-exception.filter.ts`) : catch-all qui normalise toutes les erreurs (Zod validation, HttpException, erreurs inattendues) au format `ApiErrorResponse`

### Frontend

- `ERROR_MESSAGES` (`lib/error-messages.ts`) : mapping ErrorCode → message français user-facing (Record exhaustif)
- `handleApiFormErrors` (`lib/form-errors.ts`) : injecte les erreurs de validation champ par champ dans react-hook-form via `setError`
- `useFormMutation` (`lib/useFormMutation.ts`) : hook TanStack Query qui gère automatiquement les erreurs API (toast + erreurs de champs) et les messages de succès (sonner toast)

### Flux d'erreur complet

    API throw ApiException(ErrorCode.USER_ALREADY_EXISTS, 409, ...)
      → GlobalExceptionFilter → JSON { code, statusCode, message, details }
        → Axios intercepte → useFormMutation.onError
          → Si details[] → setError sur chaque champ
          → Sinon → toast.error(ERROR_MESSAGES[code])

---

## Validation

- **Schemas Zod** dans `@repo/shared` : UserSchema, UserCreateSchema, UserLoginSchema, UserResponseSchema
- **API** : `ZodValidationPipe` global (`nestjs-zod`) dans `main.ts`
- **Frontend** : `zodResolver` avec `react-hook-form` pour validation côté client
- Validation identique front et back grâce au package partagé

---

## Rôles

- Enum `Role` dans `@repo/shared` : USER = "role_user", ADMIN = "role_admin"
- Utilisé dans : entity TypeORM, Zod schema, guards API, layouts Next.js
- Stocké en DB comme enum PostgreSQL

---

## CORS

    app.enableCors({
      origin: process.env.FRONTEND_URL,
      credentials: true,
      allowedHeaders: ['Content-Type', 'X-XSRF-TOKEN'],
    });

- Seul le frontend autorisé (origin unique)
- `credentials: true` pour les cookies cross-origin
- `X-XSRF-TOKEN` explicitement autorisé pour le CSRF

---

## Passwords

- **Hash** : Argon2 (via `argon2` npm)
- **Validation Zod** : min 8 caractères, au moins 1 chiffre, au moins 1 majuscule
- **Colonne DB** : `select: false` → jamais retourné dans les requêtes par défaut

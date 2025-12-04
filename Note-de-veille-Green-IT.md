# Note de Veille Technologique & Green IT  
## Choix d’infrastructure : performance et éco-responsabilité

---

## 1. Présentation des technologies utilisées

### 1.1 Traefik (Reverse Proxy)

**Caractéristiques principales de Traefik :**
- Intégration native avec Docker : il découvre automatiquement les conteneurs via des labels.
- Gestion automatique de HTTPS avec Let’s Encrypt.
- Routage dynamique : pas besoin de reconfigurer manuellement à chaque nouveau service.

**Intérêt pour la performance :**
- Réduction de la latence grâce à un routage rapide.
- Possibilité de mettre en cache certaines réponses.
- Centralisation du chiffrement TLS.

**Intérêt pour le Green IT :**
- Un seul composant gère l’ensemble du trafic.
- Moins de services redondants et moins de configuration manuelle.
- Infrastructure plus simple ⇒ moins de ressources consommées pour l’exploitation et la maintenance.

---

### 1.2 Bun (Runtime JavaScript)

**Caractéristiques principales de Bun :**
- Utilise le moteur JavaScriptCore (le moteur JS de Safari).
- Écrit en Zig, un langage système conçu pour la performance.
- Intègre un gestionnaire de paquets, un bundler et un test runner.
- Compatible avec beaucoup de projets prévus pour Node.js.

**Intérêt pour la performance :**
- Temps d’exécution plus rapide que Node.js dans de nombreux cas.
- Installation des dépendances plus rapide.
- Gestion optimisée des accès disque et réseau.

**Intérêt pour le Green IT :**
- Moins de cycles CPU utilisés pour les mêmes traitements.
- Builds et tests plus rapides ⇒ moins de consommation dans les pipelines CI/CD.
- Meilleure efficience énergétique pour le backend.

---

### 1.3 NestJS (Framework Backend)

**Caractéristiques principales :**
- Architecture claire et maintenable.
- Support natif de TypeScript.
- Intégration simple avec des bases de données (via TypeORM).
- Facilite la mise en place de bonnes pratiques (tests, séparation des responsabilités).

**Intérêt pour la performance :**
- Organisation du code qui facilite les optimisations.
- Meilleure maîtrise des flux et des dépendances.
- Permet de structurer un backend scalable.

**Intérêt pour le Green IT :**
- Une architecture claire prolonge la durée de vie du projet (moins de réécriture complète).
- Moins de “code spaghetti” ⇒ moins de bugs ⇒ moins de temps et de ressources dépensées en corrections.
- Facilite le refactoring progressif au lieu de tout recommencer.

---

### 1.4 Next.js (Framework Frontend)

**Caractéristiques principales :**
- SSR (Server-Side Rendering) : les pages sont générées côté serveur avant d’être envoyées au navigateur.
- SSG (Static Site Generation) : les pages sont générées une fois au build, puis servies comme des fichiers statiques.
- Optimisation automatique des images (compression, redimensionnement).
- Découpage automatique du code (code splitting).

**Intérêt pour la performance :**
- Temps de chargement plus rapide grâce au pré-rendu.
- Meilleure expérience utilisateur (pages plus réactives, optimisées).
- Diminution des ressources chargées inutilement.

**Intérêt pour le Green IT :**
- Moins de données transférées sur le réseau.
- Pages statiques très peu coûteuses à servir.
- Moins de rechargements complets de page.

---

### 1.5 Docker & Docker Compose (Conteneurisation)

**Différence avec une machine virtuelle :**
- Une VM embarque un système d’exploitation complet.
- Un conteneur partage le noyau de l’OS hôte et n’embarque que ce qui est nécessaire à l’application.

**Docker Compose :**
- Fichier de configuration (YAML) décrivant l’ensemble des services : proxy, frontend, backend, base de données, etc.
- Permet de lancer toute l’infrastructure avec une seule commande (`docker compose up`).

**Intérêt pour la performance :**
- Démarrage rapide des services.
- Faible consommation au niveau CPU/RAM.
- Isolation propre entre les composants (moins de conflits).

**Intérêt pour le Green IT :**
- Une même machine physique peut héberger plusieurs conteneurs efficacement.
- Moins de serveurs nécessaires pour héberger la même application.
- Simplification du déploiement, limitant les erreurs et les redéploiements inutiles.

---

## 2. Analyse des choix sous l’angle de la performance

1. **Traefik** :  
   - Améliore la vitesse de réponse grâce à un routage optimisé.
   - Centralise HTTPS, ce qui simplifie la configuration et réduit les erreurs.

2. **Bun + NestJS** :  
   - Bun exécute le JavaScript plus rapidement que Node.js dans de nombreux cas.
   - NestJS fournit une structure qui aide à garder le backend performant et organisé.

3. **Next.js** :  
   - Le pré-rendu des pages (SSR/SSG) réduit le travail du navigateur.
   - L’optimisation des images et des scripts diminue le temps de chargement.

4. **Docker** :  
   - Permet d’exécuter plusieurs services sur la même machine avec peu d’overhead.
   - Facilite le scaling horizontal si nécessaire (ajout de conteneurs).

---

## 3. Analyse des choix sous l’angle Green IT

1. **Efficience du backend (Bun)** :  
   - Moins de cycles CPU pour exécuter les mêmes traitements que Node.js.
   - Réduction de la consommation énergétique globale du serveur.

2. **Optimisation du front (Next.js)** :  
   - Pages et assets optimisés = moins de données transférées.
   - Moins de bande passante utilisée ⇒ moins d’énergie côté serveur et côté client.

3. **Conteneurisation (Docker)** :  
   - Une meilleure utilisation du matériel physique.
   - Moins de serveurs requis pour faire tourner l’application.

4. **Architecture durable (NestJS)** :  
   - Code mieux structuré = projet plus facilement maintenable.
   - Moins de réécriture complète = moins d’énergie consommée sur le long terme.

5. **Traefik comme point d’entrée unique** :  
   - Réduit la complexité de l’architecture réseau.
   - Simplifie la gestion des certificats et des règles de routage.
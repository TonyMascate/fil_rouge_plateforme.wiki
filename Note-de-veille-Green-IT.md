Choix d’infrastructure : performance et éco-responsabilité
1. Introduction

Dans le cadre de la conception d'une application web moderne composée d’un frontend Next.js, d’une API NestJS exécutée avec Bun, d’une base de données et d’un reverse proxy Traefik orchestrés via Docker, il est essentiel de sélectionner des technologies à la fois performantes, pérennes et éco-responsables.

Cette note présente une veille technologique structurée et explique les raisons pour lesquelles ces technologies ont été retenues, sous l’angle de :

la performance globale (rapidité, latence, efficacité),

la maintenabilité de l’infrastructure,

la réduction de l’impact environnemental (Green IT).

2. Présentation des technologies sélectionnées

Chaque technologie est expliquée comme si le lecteur ne la connaissait pas.

2.1 Traefik — Reverse Proxy moderne et léger

Traefik est un reverse proxy, c’est-à-dire un serveur placé devant toutes les autres applications.
Il reçoit les requêtes des utilisateurs et les redirige vers le bon service (frontend, backend…).

Pourquoi un reverse proxy ?

Il centralise la gestion du trafic.

Il applique du HTTPS, des règles de sécurité et de compression.

Il peut router différents chemins vers différents services (/ → front, /api → back).

Pourquoi Traefik ?

Très bien intégré à Docker (auto-découverte des conteneurs).

Configuration simple grâce aux labels Docker.

Léger et extrêmement rapide.

Gère automatiquement les certificats HTTPS avec Let’s Encrypt.

Avantage Green IT :
Un seul composant remplace plusieurs configurations manuelles → moins de serveurs → moins de consommation.

2.2 Bun — Runtime JavaScript ultrarapide et économe

Bun est un runtime JavaScript (comme Node.js) mais beaucoup plus moderne et rapide.

Comment fonctionne Bun ?

Utilise le moteur JavaScriptCore (Safari), plus performant dans certains cas.

Écrit en Zig, un langage bas niveau optimisé.

Contient un gestionnaire de packages et un bundler intégrés.

Pourquoi Bun est performant ?

Build plus rapides (5 à 20× plus rapide que Node).

Exécution plus efficace en CPU.

Moins de overhead dans les opérations réseau et fichiers.

Avantage Green IT :
Des tâches plus rapides = moins de cycles CPU = moins d'énergie consommée.

2.3 NestJS — Framework backend structuré et durable

NestJS est un framework backend basé sur TypeScript proposant une architecture modulaire et claire.

Ce qu’apporte NestJS :

Organisation en contrôleurs, services, modules.

Injection de dépendances (design propre et testable).

Structure qui évite le code spaghetti.

Compatible avec Bun pour de meilleures performances.

Avantage Green IT :
Une architecture durable = moins de réécritures = moins de ressources consommées à long terme.

2.4 Next.js — Framework React orienté performance

Next.js est un framework basé sur React qui améliore la performance et l'expérience utilisateur.

Capacités importantes :

SSR : rendu côté serveur.

SSG : génération de pages statiques ultra-rapides.

Image Optimization : compression et redimensionnement automatiques.

Code splitting : chargement uniquement du nécessaire.

Avantage Green IT :

Moins de données transférées.

Pages statiques = coûts serveurs très faibles.

Une UX améliorée → moins de rechargements inutiles.

2.5 Docker & Docker Compose — Conteneurs légers et efficaces
Qu’est-ce qu’un conteneur ?

Un conteneur est une “mini-application” isolée, plus légère qu’une machine virtuelle car elle ne contient pas un OS complet, mais partage le kernel hôte.

Pourquoi Docker ?

Démarrage très rapide.

Excellente portabilité.

Consommation de ressources beaucoup plus faible qu'une VM.

Avantage Green IT :
Une machine peut héberger beaucoup plus de conteneurs que de machines virtuelles → efficacité énergétique supérieure.
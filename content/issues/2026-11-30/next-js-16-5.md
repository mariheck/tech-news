---
title: "Next.js 16.5 : Turbopack accéléré, cache distant"
excerpt: "Builds plus rapides, cache cross-déploiement, routes Go"
summary: "Next.js 16.5 accélère les builds Turbopack, introduit un cache réutilisable entre déploiements et teste des Route Handlers écrits en Go."
date: 2026-11-30T00:00:00Z
reading_time: 4
sources:
  [
    { label: "Next.js Blog", url: "https://nextjs.org/blog/next-16-5" }
  ]
category: 'frontend'
---

# Next.js 16.5 : Turbopack accéléré, cache distant

Le 2 décembre 2026, Vercel a publié **Next.js 16.5**, une mise à jour mineure qui s'attaque surtout à la vitesse des builds et à la mise en cache, tout en ouvrant une piste expérimentale vers des handlers de routes écrits en Go.

## Turbopack encore plus rapide

Le point le plus visible de cette version : les builds de production via **Turbopack** sont nettement plus rapides qu'avec les versions précédentes de Next.js 16. Pour des projets de taille moyenne à grande, c'est directement du temps gagné à chaque déploiement, sans changement de code à faire côté application.

## Un cache qui survit aux déploiements

Nouveauté plus structurelle : le support de `'use cache: remote'`. Jusqu'ici, le cache de données construit pendant un build ou lors de l'exécution ne survivait pas forcément d'un déploiement à l'autre. Avec ce nouveau mode, Next.js peut réutiliser des entrées de cache produites par un déploiement précédent. La clé de cache est construite à partir de la fonction concernée, de ses dépendances, et des variables d'environnement qu'elle lit — ce qui garantit qu'un changement de code ou de configuration invalide bien l'entrée correspondante plutôt que de servir une donnée périmée.

Pour des applications qui déploient souvent, ce mécanisme peut réduire le nombre de recalculs inutiles juste après une mise en production, typiquement sur des pages dont les données changent peu entre deux déploiements.

## Des Route Handlers en Go, à titre expérimental

Autre piste, plus exploratoire : Next.js 16.5 permet d'écrire des Route Handlers (`route.go`) directement en langage Go. Turbopack les compile en exécutable natif. La fonctionnalité est désactivée par défaut et nécessite d'activer `experimental: { goRoutes: true }`, ainsi qu'une installation de Go 1.24 ou supérieure sur la machine de build.

L'intérêt principal visé est la performance brute pour des handlers particulièrement sensibles au CPU (traitement intensif, calculs lourds) qui profiteraient d'un runtime compilé plutôt que du runtime JavaScript habituel.

## Pourquoi ça compte

Rien de cette version n'impose de migration : elle s'inscrit dans la continuité de Next.js 16, avec un gain de vitesse de build immédiat et sans effort, et deux portes ouvertes pour l'avenir — le cache distant pour les déploiements fréquents, et Go pour les cas limites de performance côté serveur.

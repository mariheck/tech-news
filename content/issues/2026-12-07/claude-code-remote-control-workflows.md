---
title: "Claude Code muscle Remote Control et le sandbox"
excerpt: "Remote Control étendu, sandbox plus isolé par défaut"
summary: "En une semaine, Claude Code étend Remote Control et Code Mode, isole par défaut les identifiants SSH et cloud dans le sandbox, et rend les workflows reprenables après un échec."
date: 2026-12-07T00:00:00Z
reading_time: 3
sources:
  [
    { label: "Claude Code Changelog", url: "https://code.claude.com/docs/en/changelog" }
  ]
category: 'dev-ia'
---

# Claude Code muscle Remote Control et le sandbox

Entre le 7 et le 11 décembre 2026, Anthropic a publié cinq versions de **Claude Code** (de la 2.1.339 à la 2.1.346), qui étendent Remote Control et Code Mode tout en resserrant par défaut l'accès du sandbox aux identifiants de l'utilisateur.

## Remote Control et Code Mode s'étendent

La version 2.1.339 (7 décembre) ajoute **Remote Control**, `/background` et `/fork` au Code Mode, ainsi que **Claude Haiku 5.5** dans `/model` sur Bedrock, Vertex et Foundry. La 2.1.340 (8 décembre) donne aux organisations un réglage `lockedEffortLevel` pour verrouiller le niveau d'effort de leurs utilisateurs.

## Le sandbox n'ouvre plus les identifiants par défaut

Changement le plus net : depuis la 2.1.341 (9 décembre), les commandes exécutées dans le sandbox ne lisent plus par défaut les identifiants SSH, cloud et assimilés sauvegardés sur la machine. Il faut désormais les autoriser explicitement via `sandbox.filesystem.allowRead`, ou désactiver entièrement cette isolation avec `sandbox.credentials.preset: "none"`. La même version ajoute `customHeadersHelper`, pour injecter des en-têtes HTTP (jetons de courte durée) dans les requêtes vers le modèle.

## Workflows reprenables et renommage

La 2.1.345 (10 décembre) permet de reprendre un workflow qui a échoué ou que l'utilisateur a arrêté, sans rejouer les agents déjà terminés ; `/release-notes` devient `/changelog`. La 2.1.346 (11 décembre) ajoute `sandbox.allowNewRepositories` sur macOS, pour autoriser le clonage ou la création de dépôts git depuis le sandbox.

## Pourquoi ça compte

L'isolation des identifiants par défaut est un vrai changement de posture pour les équipes qui faisaient tourner Claude Code en CI ou sur des dépôts partagés : un script qui dépendait d'un accès SSH implicite au sandbox va désormais échouer tant que l'autorisation n'est pas explicitement accordée.

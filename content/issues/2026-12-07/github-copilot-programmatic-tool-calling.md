---
title: "GitHub Copilot écrit du code pour chaîner ses outils"
excerpt: "Tool calling programmatique, en préversion publique"
summary: "GitHub Copilot teste en préversion publique un mode où il écrit un programme JavaScript dans un sandbox pour enchaîner plusieurs appels d'outils en un seul aller-retour. Disponible en CLI, app, VS Code et SDK, désactivé par défaut."
date: 2026-12-07T00:00:00Z
reading_time: 2
sources:
  [
    { label: "GitHub Changelog", url: "https://github.blog/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/" }
  ]
category: 'dev-ia'
---

# GitHub Copilot écrit du code pour chaîner ses outils

Le 10 décembre 2026, GitHub a mis en préversion publique le **tool calling programmatique** dans Copilot : au lieu d'enchaîner ses appels d'outils un par un, l'agent peut désormais écrire un court programme qu'il exécute lui-même pour les combiner.

## Un programme plutôt qu'une suite d'allers-retours

Le mécanisme repose sur un outil sandboxé nommé `run_program` : Copilot génère un petit script JavaScript qui orchestre plusieurs appels d'outils, puis l'exécute en une seule fois. L'objectif affiché par GitHub est de réduire le nombre d'allers-retours avec le modèle, donc la latence perçue sur les tâches qui enchaînent plusieurs outils.

## Disponible partout, mais désactivé par défaut

La fonctionnalité est accessible dans Copilot CLI, l'application Copilot, VS Code et le Copilot SDK, mais reste **désactivée par défaut** : elle doit être activée explicitement.

## Pourquoi ça compte

Pour un développeur qui s'appuie déjà sur Copilot pour des tâches multi-outils (recherche, édition, exécution de tests), ce mode en préversion annonce une agentique moins bavarde : moins d'allers-retours visibles, au prix d'une étape de génération de code supplémentaire à qui faire confiance.

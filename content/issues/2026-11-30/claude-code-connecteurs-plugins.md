---
title: "Claude Code : connecteurs web, plugins Git, skills"
excerpt: "Quatre mises à jour en une semaine"
summary: "En une semaine, Claude Code gagne les connecteurs MCP web, l'installation de plugins depuis Git, l'exécution de skills en arrière-plan et des hooks pilotés en entreprise."
date: 2026-11-30T00:00:00Z
reading_time: 4
sources:
  [
    { label: "Claude Code Changelog", url: "https://code.claude.com/docs/en/changelog" }
  ]
category: 'dev-ia'
---

# Claude Code : connecteurs web, plugins Git, skills

Entre le 1er et le 4 décembre 2026, Anthropic a publié quatre mises à jour successives de **Claude Code** (v2.1.334 à v2.1.337), qui touchent aussi bien le confort d'usage quotidien que le pilotage de l'outil en entreprise.

## Plus facile à configurer au quotidien

La v2.1.334 (1er décembre) ajoute une recherche dans le sélecteur `/model`, qui référence désormais plus de 25 modèles — un simple filtre texte remplace le défilement manuel d'une longue liste. Elle abaisse aussi la fenêtre d'auto-compact par défaut à environ 400 000 tokens sur les modèles à contexte 1M, et ajoute la prise en charge d'un fichier `REVIEW.md` par dossier pour `/code-review`, permettant de définir des consignes de revue différentes selon la partie du dépôt.

La v2.1.335 (3 décembre) introduit `claude mcp add --web`, qui permet d'ajouter des connecteurs MCP directement depuis claude.ai sans configuration manuelle, la complétion par tabulation sur `/model`, `/effort` et `/mcp`, un nouveau hook `Interrupt` déclenché quand l'utilisateur interrompt l'agent, et la commande `/access`.

## Des leviers pensés pour l'entreprise

La v2.1.336, publiée le même jour, ajoute la possibilité de piloter les hooks et la status line depuis la console d'administration entreprise — un moyen pour une organisation d'imposer des comportements ou des informations d'affichage communs à toute une équipe, sans que chaque développeur les configure individuellement.

## Plugins depuis Git et skills en arrière-plan

La v2.1.337 (4 décembre) ajoute `/plugin install <adresse git>`, qui permet d'installer un plugin directement depuis son dépôt Git plutôt que via un registre centralisé, l'exécution de skills en arrière-plan (sur desktop, en session cloud, ou via Remote Control), et des cartes images pour les mods.

## Pourquoi ça compte

Prises isolément, ces quatre mises à jour sont incrémentales. Mises ensemble sur une semaine, elles dessinent une direction claire : rendre Claude Code plus facile à étendre (plugins Git, connecteurs web en un clic) et plus facile à administrer à l'échelle d'une équipe (hooks pilotés en entreprise), tout en gardant l'usage individuel fluide (recherche de modèles, skills en fond).

---
title: "Firefox 162 active l'API CSS Typed OM"
excerpt: "Manipuler le CSSOM sans parser des chaînes"
summary: "Dans la même release 162, Firefox active par défaut sur tous les canaux l'API CSS Typed Object Model, qui permet de lire et écrire les valeurs CSS depuis JavaScript sans passer par des chaînes de caractères."
date: 2026-12-07T00:00:00Z
reading_time: 2
sources:
  [
    { label: "MDN Firefox 162", url: "https://developer.mozilla.org/en-US/Firefox/Releases/162" }
  ]
category: 'frontend'
---

# Firefox 162 active l'API CSS Typed OM

Toujours dans la version 162 livrée le 8 décembre 2026, Mozilla active par défaut, sur tous les canaux de Firefox, l'**API CSS Typed Object Model (Typed OM)**, jusque-là réservée aux essais d'origine (origin trials).

## Des valeurs CSS typées plutôt que des chaînes

Typed OM expose les valeurs CSS sous forme d'objets JavaScript typés (longueurs, nombres, couleurs) plutôt que de chaînes de caractères à parser soi-même. `element.attributeStyleMap` remplace ainsi une partie des usages de `element.style` qui obligeaient à construire et relire des chaînes comme `"10px"`.

## Un passage en stable, pas une nouveauté

L'API elle-même n'est pas nouvelle : elle était déjà disponible dans Chrome et expérimentée par origin trial ailleurs. Son activation par défaut dans Firefox 162 la fait sortir de ce statut expérimental sur ce navigateur.

## Pourquoi ça compte

Pour du code qui manipule beaucoup de styles dynamiquement (animations pilotées en JS, bibliothèques de layout), Typed OM évite les allers-retours de parsing de chaînes et les erreurs d'unité qui vont avec, un gain surtout sensible sur du code qui touche au style à haute fréquence.

---
title: "Firefox 162 : les transitions de vue en Baseline"
excerpt: "Chrome, Edge, Safari et Firefox enfin alignés"
summary: "Firefox 162 ajoute le support des transitions de vue inter-documents (règle @view-transition), ce qui complète la prise en charge cross-navigateur et fait passer la fonctionnalité en Baseline Newly available."
date: 2026-12-07T00:00:00Z
reading_time: 2
sources:
  [
    { label: "MDN Firefox 162", url: "https://developer.mozilla.org/en-US/Firefox/Releases/162" },
    { label: "Frontend Focus", url: "https://frontendfoc.us/issues/770" }
  ]
category: 'design'
---

# Firefox 162 : les transitions de vue en Baseline

Le 8 décembre 2026, Mozilla a livré **Firefox 162**, qui ajoute le support des **transitions de vue inter-documents** : la règle `@view-transition` fonctionne désormais aussi lors d'une navigation classique entre deux pages de même origine, et pas seulement dans une SPA.

## Les quatre navigateurs majeurs alignés

Chrome, Edge et Safari prenaient déjà en charge ces transitions inter-documents. Avec Firefox 162, la fonctionnalité atteint le statut **Baseline Newly available** : elle est désormais disponible nativement, sans polyfill, sur l'ensemble des navigateurs majeurs.

## Ce que ça change pour les transitions de page

Un site qui navigue entre deux documents HTML distincts, plutôt qu'une SPA qui simule la navigation, peut désormais animer ce changement de page nativement en CSS, avec le même mécanisme que les transitions internes à une application.

## Pourquoi ça compte

Les transitions de vue inter-documents sortent du statut de fonctionnalité "Chrome-only" qu'elles traînaient depuis leur introduction : un développeur peut désormais s'appuyer dessus en production sur un site multi-pages classique, sans réserver l'effet aux seules SPA.

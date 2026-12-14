---
title: "Node.js corrige 17 failles de sécurité en urgence"
excerpt: "Un crash HTTP/2 à distance, sans authentification"
summary: "Node.js publie des releases de sécurité sur ses trois lignes LTS (26, 24, 22) pour corriger 17 CVE, dont une faille HTTP/2 permettant à un client distant non authentifié de crasher le serveur via respondWithFD()."
date: 2026-12-07T00:00:00Z
reading_time: 3
sources:
  [
    { label: "Node.js Security", url: "https://nodejs.org/blog/vulnerability/december-2026-security-releases" },
    { label: "Node.js v26.15.0", url: "https://nodejs.org/en/blog/release/v26.15.0" }
  ]
category: 'frontend'
---

# Node.js corrige 17 failles de sécurité en urgence

Le 9 décembre 2026, le projet Node.js a publié des releases de sécurité coordonnées sur ses trois lignes LTS actives : **v26.15.0** ("Lithium"), **v24.24.0** et **v22.24.0**, qui corrigent **17 CVE** au total, dont quatre classées "High".

## La plus sérieuse : un crash HTTP/2 à distance

La faille la plus marquante, **CVE-2026-143941**, touche `stream.respondWithFD()` dans le module `http2`. Un client distant et non authentifié peut déclencher un `use-after-free` en envoyant un `RST_STREAM` pendant une lecture de fichier en cours, ce qui libère une structure encore référencée par libuv et fait crasher le processus par segmentation fault. L'attaque fonctionne aussi bien en TLS qu'en clair, avec les réglages par défaut.

## Un correctif large, au-delà du HTTP/2

Les 16 autres CVE touchent notamment la vérification TLS (ré-authentification après renégociation, correspondance des identités IPv6, résumption de session), le module `fs` (une race TOCTOU sur les chemins `Buffer`) et une fuite d'identifiants de proxy dans les messages d'erreur.

## Pourquoi ça compte

Une faille exploitable à distance sans authentification et avec les réglages par défaut sur un module aussi répandu que `http2` justifie une mise à jour rapide, en particulier pour tout serveur Node.js qui utilise `respondWithFD()` pour servir des fichiers.

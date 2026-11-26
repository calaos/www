---
title: "Calaos 2026.12 : chauffage programmé et retour en arrière"
slug: "calaos-2026-12"
date: 2026-11-26
draft: true
summary: "Calaos 2026.12 apporte le programme horaire du chauffage, directement dans l'interface, et la possibilité de revenir à une version précédente de Calaos OS en cas de pépin."
description: "Calaos 2026.12 : programme horaire hebdomadaire pour thermostats et clim, et retour en arrière de Calaos OS depuis l'interface d'administration."
---

Deux nouveautés dans Calaos 2026.12, pensées pour le quotidien : un chauffage qui suit votre semaine, et un filet de sécurité pour les mises à jour.

## Le chauffage suit votre semaine

Plus besoin d'écrire des règles pour baisser le chauffage la nuit. Chaque thermostat ou clim peut maintenant porter un **programme horaire hebdomadaire** : pour chaque jour, vous posez des plages avec leur température, et Calaos s'occupe du reste. Le chauffage et la clim ont chacun leur programme.

- Jusqu'à 10 températures différentes dans la semaine, de 7 à 30 °C.
- Une température par défaut quand aucune plage n'est active.
- Une mise en pause en un geste, et une copie d'un jour vers les autres.
- Le programme se modifie dans l'interface web, sur l'application mobile et sur l'écran mural ; les règles de chauffage restent là pour l'absence, la fenêtre ouverte ou le hors-gel.

![L'éditeur de programme d'un thermostat : une frise de 24 heures par jour de la semaine, avec les plages de chauffe et leur température.](/media/program-editor-fr.webp)

Le programme demande calaos_base 4.9.0, calaos-web-app 4.3.0 et calaos_mobile 4.6.0 au minimum. Tout est expliqué dans la page [Programme horaire](https://doc.calaos.fr/fr/calaos_installer/devices/program/).

## Revenir en arrière, simplement

Une mise à jour s'est mal passée ? Calaos OS enregistre l'état du système avant chaque mise à jour, et régulièrement. Ces points de restauration, les **snapshots**, sont listés dans l'onglet **Admin** de l'interface web.

![La page Snapshots de l'administration : la liste des versions précédentes du système, avec leur date, leur type et un bouton pour redémarrer dessus.](/media/snapshots-list-fr.webp)

On redémarre d'abord sur un snapshot **en mode d'essai** : rien n'est conservé sur le disque, et un simple redémarrage ramène le système actuel. Si c'est bien le bon, un bandeau propose de **rendre le retour permanent**, après une confirmation explicite.

![Le mode secours : un bandeau prévient que le système tourne sur un snapshot, avec les boutons pour rendre le retour permanent ou revenir au système normal.](/media/rollback-rescue-fr.webp)

Attention : revenir en arrière restaure aussi votre configuration Calaos. Mettez-la de côté avant de confirmer ; la page [Revenir en arrière](https://doc.calaos.fr/fr/calaos_os/rollback/) détaille les étapes.

## Et maintenant

Pour poser une question ou montrer votre programme de chauffage, le [Discord](https://discord.gg/FpBT9yhZxp) est ouvert à tous.

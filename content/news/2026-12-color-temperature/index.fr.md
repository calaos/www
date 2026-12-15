---
title: "Température de couleur des lumières, partout"
slug: "temperature-de-couleur"
date: 2026-12-15
summary: "Réglez le blanc chaud ou froid de vos lumières depuis le serveur, l'interface web, l'application mobile et les écrans remote_ui. Les lampes Zigbee retrouvent aussi leur état au redémarrage, les favoris affichent leur pièce, et plusieurs correctifs et mises à jour de sécurité sont inclus."
description: "Température de couleur des lumières dans calaos-server 4.10.0, l'interface web, l'application mobile et les écrans remote_ui ; état des lampes Zigbee conservé ; installer Windows corrigé."
---

Cette mise à jour apporte le réglage de la **température de couleur** des lumières sur tous les écrans de Calaos, ainsi que plusieurs améliorations du quotidien. Il n'y a pas de nouvelle image Calaos OS cette fois : les paquets se mettent à jour sur une box déjà installée.

## Du blanc chaud au blanc froid, partout

Les lumières qui savent régler leur blanc (ampoules Zigbee, lumières MQTT) peuvent maintenant être réglées du chaud au froid, au même endroit que l'intensité et la couleur :

- le serveur gère la température de couleur dans son API, ses événements, ses règles et le serveur MCP ;
- l'interface web et l'application mobile ajoutent le réglage dans la fiche de la lumière ;
- les écrans remote_ui l'affichent sur les tuiles et dans le détail, avec un mode blanc.

La température de couleur demande calaos-server 4.10.0 : un écran ou une application plus récent face à un serveur plus ancien ignore simplement le réglage. Les pages [MQTT](https://doc.calaos.fr/fr/hardware/mqtt/) et [Zigbee](https://doc.calaos.fr/fr/hardware/zigbee/) de la documentation expliquent comment déclarer vos lumières.

## Les lampes Zigbee retrouvent leur état

Au redémarrage du serveur, Calaos relit maintenant l'état des lampes Zigbee au lieu de repartir de zéro : plus de faux événements qui déclenchent des règles au démarrage. Le paquet zigbee2mqtt passe en version 2.14.4 et conserve l'état des appareils.

## Favoris avec leur pièce

Dans l'application mobile, chaque favori affiche maintenant la pièce où se trouve l'équipement, ce qui lève l'ambiguïté entre plusieurs « Lumière » du même nom. Merci à Nicolas pour cette contribution !

## Installer Windows corrigé

La version [4.9.2](https://github.com/calaos/calaos_installer/releases/tag/v4.9.2) de l'éditeur de configuration calaos_installer corrige un problème sous Windows.

## Mises à jour de sécurité

Les dépendances du serveur, de l'interface web et des workflows de construction ont été mises à jour, dont plusieurs correctifs de sécurité.

## Les versions

- calaos-server 4.10.0
- calaos-home 4.7.0
- calaos-web-app 4.4.0
- firmwares remote_ui : 1.3.0 (waveshare-86-panel) et 0.3.0 (touchlcd 7, 8 et 10 pouces)
- zigbee2mqtt 2.14.4
- calaos_installer 4.9.2

## Comment mettre à jour

Depuis l'onglet **Admin** de l'interface web, lancez la mise à jour. Si vous préférez la ligne de commande, sur la box :

    sudo apt update && sudo apt upgrade

Les écrans remote_ui se mettent à jour par OTA. calaos_installer se télécharge sur la [page des versions](https://github.com/calaos/calaos_installer/releases/tag/v4.9.2).

## Et maintenant

Pour poser une question ou montrer vos ambiances, le [Discord](https://discord.gg/FpBT9yhZxp) est ouvert à tous.

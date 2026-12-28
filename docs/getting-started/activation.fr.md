---
description: "Activer un Topolograph 3 auto-hébergé : copier la demande d'activation, obtenir un code d'activation sur topolograph.com, le coller, le renouveler et le conserver."
---

# Activer un serveur auto-hébergé

Un Topolograph 3 auto-hébergé fonctionne dès son installation. Un code
d'activation active les fonctions qui en demandent un :

| Fonction | Sans code | Avec un code |
| --- | --- | --- |
| Import de LSDB et de YAML, graphe, chemins, simulation de pannes, rapports | ✅ | ✅ |
| Topologie BGP depuis un BMP Watcher en mode **Topology only** | ✅ | ✅ |
| Watchers OSPF, IS-IS et BMP avec événements, historique des événements | ❌ | ✅, jusqu'à 3 Watchers par installation, sans compter BMP en mode **Topology only** |
| Ajout ou modification de [tunnels TE](../analysis/mpls-te-tunnels.md), aussi dans un schéma YAML | ❌, les tunnels enregistrés restent lisibles | ✅ |
| Connexion via le fournisseur de l'organisation (OpenID Connect) | ❌ | ✅ |

Le serveur ne contacte pas topolograph.com pour cela : deux chaînes de
caractères passent d'un site à l'autre par copier-coller. Un serveur sans accès
à Internet peut donc aussi être activé.

## Obtenir et installer un code

1. Sur votre serveur, connectez-vous en tant qu'administrateur, le compte défini
   par `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` dans `.env`, puis ouvrez
   **Paramètres** → **Activation**. Les autres comptes ne voient pas cet onglet.
2. Copiez la **Demande d'activation**. Elle est acceptée pendant une heure et une
   seule fois ; rechargez la page pour en obtenir une nouvelle.
3. Sur [topolograph.com](https://topolograph.com), connectez-vous avec un e-mail
   confirmé, ouvrez **Paramètres** → **Codes d'activation**, collez la
   demande et appuyez sur **Obtenir un code d'activation**.
4. Copiez le code, collez-le dans **Code d'activation** sur votre serveur et
   appuyez sur **Activer**.

L'onglet affiche alors **Actif jusqu'au** avec la date de fin et la liste des
fonctionnalités. Vous pouvez maintenant [ajouter un Watcher](../monitoring/index.md)
sur la page Supervision.

## Renouveler

Répétez les mêmes étapes avant la date de fin. Le nouveau code remplace l'ancien,
et les Watchers en cours d'exécution le reprennent d'eux-mêmes.

Quand un code expire, les Watchers s'arrêtent et les tunnels ne peuvent plus être
modifiés. Les graphes, les événements et les tunnels déjà enregistrés restent sur
le serveur et peuvent être consultés. Les Watchers reprennent après
l'installation d'un nouveau code ; les changements survenus dans le réseau
pendant la pause ne figurent pas dans l'historique des événements.

## Conserver la clé de l'installation

Un code appartient à une seule installation. Sa clé est créée au premier
démarrage et se trouve, avec le code, dans le volume Docker `activation`. Le
volume survit à `docker compose pull` et à `docker compose up -d`.
`docker compose down -v` le supprime : le serveur a alors un nouvel
**ID de l'installation**, a besoin d'un nouveau code, et ses Watchers doivent être
ajoutés à nouveau. Sauvegardez le volume avec la base de données et gardez la
copie privée.

## Si le code est refusé

| Message | Que faire |
| --- | --- |
| Le code d'activation est endommagé ou a été émis pour une autre version | Copier à nouveau la chaîne entière |
| Ce code d'activation a été émis pour une autre installation | Obtenir un code avec la demande affichée sur ce serveur |
| L'horloge du serveur est en retard sur le code d'activation | Régler l'heure du serveur, par exemple avec NTP |
| La demande d'activation a expiré | Recharger la page Activation et copier la nouvelle demande |

---

**Suivant :** [Surveillance en temps réel →](../monitoring/index.md)

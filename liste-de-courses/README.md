# Liste de courses partagée

Page web de liste de courses partagée entre deux téléphones, synchronisée en
temps réel, **sans backend, sans compte et sans base de données**.

- **URL publique** : https://akartikus.github.io/public-pages/liste-de-courses/
- **Code** : un seul fichier, [`index.html`](index.html) (HTML + CSS + JS inline,
  aucune dépendance externe)
- **Hébergement** : GitHub Pages, depuis ce dépôt (`akartikus/public-pages`,
  branche `master`, dossier `liste-de-courses/`)
- **Copie locale de travail** (espace Muse) :
  `~/workspace/liste-de-courses-page/liste-de-courses/index.html`

## Principe

Il n'y a pas de serveur à nous. La liste partagée vit comme **message retenu**
(*retained message*) sur un broker MQTT public. Chaque téléphone :

1. se connecte au broker en WebSocket sécurisé (`wss://`),
2. s'abonne au canal de la liste et reçoit immédiatement le dernier état connu
   (c'est le rôle du message retenu),
3. à chaque modification, republie l'état complet de la liste en message
   retenu sur le même canal ; l'autre téléphone le reçoit instantanément.

Le canal est nommé `liste-courses/<secret>`, où `<secret>` est un code
aléatoire de 36 caractères hexadécimaux présent dans le lien, après `#l=`.
**Le lien complet est la clé d'accès** : toute personne qui l'a peut voir et
modifier la liste. Le code est trop long pour être deviné.

Ouvrir l'URL sans code retrouve la dernière liste utilisée sur l'appareil
(mémorisée en `localStorage`, clé `courses:lastSecret`) ; sur un appareil neuf,
un nouveau code est généré. Le bouton « Créer une nouvelle liste » en bas de
page génère un nouveau code (nouvelle liste vide) ; l'ancienne reste accessible
avec son lien d'origine.

## Architecture

```
Téléphone A ──┐                                ┌── Téléphone B
              │  wss:// (MQTT sur WebSocket)   │
              └──────►  Broker MQTT public  ◄──┘
                        canal : liste-courses/<secret>
                        message retenu = état JSON de la liste

GitHub Pages sert uniquement le fichier index.html (statique).
```

Brokers essayés dans l'ordre, avec bascule automatique en cas d'échec
(2 échecs consécutifs → broker suivant, reconnexion toutes les 3 s) :

1. `wss://broker.hivemq.com:8884/mqtt`
2. `wss://broker.emqx.io:8084/mqtt`
3. `wss://test.mosquitto.org:8081/mqtt`

Le client MQTT est écrit à la main dans la page (~150 lignes, MQTT 3.1.1 :
CONNECT, SUBSCRIBE, PUBLISH retenu QoS 0, PINGREQ toutes les 30 s, parsing du
flux en continu). Aucune bibliothèque externe, pour garder la page autonome.

### Données

Le message retenu contient l'état complet, en JSON :

```json
{
  "v": 1,
  "updated_at": 1797065000000,
  "items": [
    { "id": "m1x2y3abc", "name": "Lait", "qty": "2",
      "done": false, "deleted": false,
      "created_at": 1797064900000, "updated_at": 1797064950000 }
  ]
}
```

- **Fusion** : article par article, le `updated_at` le plus récent gagne
  (*last-write-wins*). Si le téléphone détient des données plus récentes que
  celles reçues, il republie l'état fusionné.
- **Suppressions** : marquées `deleted: true` (tombstones) pour se propager ;
  purgées du payload après 7 jours.
- **Cache local** : chaque téléphone garde une copie en `localStorage`
  (clé `courses:<secret>`), affichée immédiatement à l'ouverture et utilisée
  hors ligne. Si le broker a perdu le message retenu (redémarrage, purge) et
  que le cache local n'est pas vide, la page le republie après 2,5 s :
  la liste se « répare » toute seule dès qu'un des deux téléphones l'ouvre.

### Interface

- Ajout avec quantité optionnelle, coche/décoche au tap, suppression,
  « Effacer les cochés », bouton « Partager le lien » (Web Share API ou copie).
- Statut de synchro : point vert + « Synchronisé », orange + « Hors ligne —
  reconnexion… ».
- Style : plat, sans dégradés, palette monochrome douce (variations de jaune),
  mode sombre automatique via `prefers-color-scheme`. L'esthétique est
  entièrement dans le bloc `<style>` : on peut la changer sans toucher aux
  données ni à la synchro.

## Sécurité et limites connues

- **Contenu en clair** : la connexion au broker est chiffrée (TLS), mais le
  contenu de la liste est lisible par le broker, et techniquement par
  quiconque s'abonnerait à `liste-courses/#` sur ce broker public. Le secret
  protège contre la découverte au hasard, pas contre un curieux qui écoute
  tout le broker. Un chiffrement côté page (AES-GCM, clé dérivée du secret,
  nom de canal haché) a été envisagé mais **pas encore implémenté**
  (décision en attente au 12 déc. 2026).
- **Persistance** : les brokers publics peuvent purger les messages retenus.
  Tant qu'un téléphone garde son cache, la liste est restaurée à l'ouverture.
  Si les deux caches sont perdus *et* le message purgé, la liste repart vide.
- **Pas de comptes ni de droits** : lien = accès complet en lecture/écriture.
- **Conflits** : deux modifications simultanées du même article → la plus
  récente gagne, sans historique.

## Historique des choix (déc. 2026)

- Première version : stockage JSON cloud gratuit (npoint, extendsclass,
  jsonblob, jsonstorage). Tous refusent désormais l'écriture anonyme
  (bêta privée, clé API obligatoire, protection anti-robot) — testé le
  12 déc. 2026, 7 endpoints, aucun ne fonctionne sans compte.
- La page n'a pas pu être publiée comme artefact partagé Muse (stockage
  externe non pris en charge), d'où l'hébergement GitHub Pages.
- L'app GitHub de Muse peut écrire dans ce dépôt mais pas créer de dépôt ;
  GitHub Pages a été activé manuellement (Settings → Pages → branche `master`,
  racine).
- La synchro MQTT a été vérifiée depuis le navigateur du téléphone :
  connexion en 1–2 s, ajout visible, persistance après rechargement.

## Modifier et déployer

1. Éditer `index.html` (copie locale dans l'espace Muse ou directement ici).
2. Pousser sur `master`. GitHub Pages redéploie en ~1 minute.
3. Pour contourner le cache du navigateur pendant les tests, ajouter un
   paramètre factice : `…/liste-de-courses/?v=2#l=<secret>`.
4. Tester sans toucher à la vraie liste : ouvrir la page avec un code de
   test, par ex. `#l=test0123456789abcdef`.

Attention : changer le format des données ou le nom du canal casse la
compatibilité avec les téléphones qui ont encore l'ancienne version ouverte ;
leur demander de recharger la page après un tel changement.

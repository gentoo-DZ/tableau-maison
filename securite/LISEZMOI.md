# Centre de sécurité de la maison

## 1. Tester tout de suite (simulation)
Ouvrez https://gentoo-dz.github.io/tableau-maison/securite/ (ou le bouton « 🛡 Sécurité » du tableau).
Tout fonctionne sans appareil réel : 4 caméras simulées, orientation (PTZ) et zoom, positions enregistrées,
écoute / interphone (simulés), photos, journal d'événements, détection de personnes, porte avec code,
reverrouillage automatique, modes Présent / Absent / Nuit, mode confidentialité, 7 scénarios automatiques,
notifications simulées, découverte des équipements. La carte « Simulation » déclenche chaque situation.

Code de la porte : créé à la première ouverture (6 chiffres, pas de 111111 ni 123456). Il est demandé à chaque
ouverture, n'est jamais enregistré en clair (empreinte SHA-256 salée), et 3 codes faux bloquent l'ouverture 5 minutes.

## 2. Passer aux vrais appareils (Home Assistant, en local)
Le mode réel ne fonctionne **que** lorsque la page est servie par votre Home Assistant, sur le réseau de la maison :
les images des caméras et les commandes de la porte ne passent jamais par Internet ni par GitHub.

1. **Installer Home Assistant** sur un appareil allumé en permanence (Raspberry Pi 4/5, mini-PC ou vieux PC).
2. **Ajouter les appareils Xiaomi** : Paramètres → Appareils et services → Ajouter → « Xiaomi Home »
   (intégration officielle de Xiaomi, connexion à votre compte Xiaomi). Pour les caméras, si l'image n'apparaît pas,
   essayer l'intégration communautaire « Xiaomi Miot Auto » (via HACS) — le support vidéo dépend du modèle.
3. **Caméras ONVIF / RTSP** (quand le modèle les gère) : intégration « ONVIF » (découverte automatique, orientation PTZ
   via le service `onvif.ptz`) ou « Generic Camera » avec l'adresse RTSP. Attention : sur certaines caméras Xiaomi,
   activer un firmware RTSP non officiel empêche ensuite d'utiliser l'application Mi Home.
4. **Détection locale (facultatif, recommandé)** : Frigate analyse les images sur votre machine (personnes, voitures)
   sans envoyer de vidéo dans le cloud.
5. **Notifications** : installer l'application Home Assistant sur l'iPhone ; le service `notify.mobile_app_…` apparaît.
6. **Scénarios** : copier `home-assistant-securite.yaml` dans `/config/packages/`, remplacer les noms en MAJUSCULES,
   redémarrer Home Assistant.
7. **Utilisateur dédié** : créer un utilisateur Home Assistant **non administrateur** « tableau », puis dans son profil
   créer un **jeton d'accès longue durée**.
8. **Copier la page** `index.html` dans `/config/www/securite/` puis ouvrir `http://<adresse-ha>:8123/local/securite/index.html`.
   Réglages → « Home Assistant (local) », coller le jeton (il reste sur cet appareil uniquement), indiquer la serrure,
   le capteur de porte, le service de notification et les caméras intérieures. Découverte → choisir les caméras à afficher.

## 3. Porte TTLock
1. **Passerelle Wi-Fi TTLock G2** branchée près de la porte (si la serrure n'a pas le Wi-Fi intégré), ajoutée dans l'application TTLock.
2. Dans l'application TTLock, **près de la porte** : la serrure → Paramètres → **Déverrouillage à distance : activé** (sans cela, l'ouverture depuis Home Assistant est refusée).
3. Créer un compte développeur sur **open.ttlock.com** et y enregistrer une application (validation en quelques jours).
4. Dans Home Assistant : installer HACS puis l'intégration **« TTLock »** (jbergler/hass-ttlock), redémarrer, l'ajouter dans Appareils et services.
5. Dans les Réglages du centre de sécurité : indiquer l'entité `lock.…` créée. L'ouverture demande toujours le code à 6 chiffres de la page.
À savoir : cette intégration passe par le cloud TTLock (pas 100 % local) ; l'historique (code, empreinte, application) remonte dans Home Assistant.

## 4. Robot aspirateur (Xiaomi Home)
Avec l'intégration officielle « Xiaomi Home » de Home Assistant (étape 2), le robot apparaît comme `vacuum.…`.
L'indiquer dans Réglages : boutons Nettoyer / Pause / Retour base / Où es-tu ?, état et batterie, alerte en cas d'erreur,
et scénario « ménage quand la maison est vide ». Si le robot est de marque Roborock ou Dreame et n'apparaît pas,
utiliser l'intégration Roborock (officielle) ou « Dreame Vacuum » (HACS).

## 5. Limites honnêtes
- **iPad mini (iOS 9)** : affichage des caméras par images rafraîchies (et flux MJPEG en plein écran), commandes, porte,
  événements : oui. **Parler dans la caméra : non** (le navigateur d'iOS 9 n'a pas accès au micro). Utiliser l'application
  Xiaomi Home ou Home Assistant sur l'iPhone (audio bidirectionnel via go2rtc / WebRTC).
- **Serrures Xiaomi** : beaucoup de modèles remontent l'état (verrouillée, ouverte, batterie) mais **n'autorisent pas
  l'ouverture à distance** pour des raisons de sécurité. Le bouton « Ouvrir » ne marchera que si la serrure expose
  la commande `lock.unlock` dans Home Assistant. Si la serrure a son propre code, activer « exiger un code » dans
  Home Assistant : le code tapé est alors vérifié deux fois (page + serrure).
- **Accès depuis l'extérieur** : ne pas ouvrir Home Assistant sur Internet sans HTTPS et mot de passe fort ;
  préférer l'application Home Assistant (Nabu Casa) ou un VPN.
- Le dossier `/local/` de Home Assistant est lisible sans connexion par les appareils du réseau local : n'y mettre
  **aucune photo ni vidéo** (les notifications utilisent l'image en direct, jamais un fichier public).

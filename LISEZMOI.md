# Mes déplacements : projet Android

## Avant tout
Dans l'appli Firefox actuelle : onglet Déplacements → Sauvegarde → « Exporter la sauvegarde » (ou « Copier »).

## Option A : sur PC avec Android Studio
1. Installer Node.js 20+ et Android Studio (avec JDK 17).
2. Dans ce dossier : `npm install`
3. `npx cap add android`
4. `npx cap sync android`
5. `npx cap open android`, puis dans Android Studio :
   Build → Build Bundle(s) / APK(s) → Build APK(s).
6. L'APK est dans `android/app/build/outputs/apk/debug/app-debug.apk`.

## Option B : sans rien installer (GitHub)
1. Créer un dépôt GitHub privé et y envoyer le contenu de ce dossier.
2. Onglet Actions → « Construire l'APK » → Run workflow.
3. Quand c'est fini, télécharger l'artefact « mes-deplacements-apk » (zip contenant l'APK).

## Installer sur le téléphone
Copier `app-debug.apk` sur le téléphone, l'ouvrir et autoriser « Installer des applis inconnues » si Android le demande.

## Récupérer ses données
Ouvrir l'appli → Déplacements → Sauvegarde → choisir le fichier .json (ou coller le texte copié) → Importer.

## Mettre à jour l'appli
Modifier `www/index.html`, puis refaire `npx cap sync android` et reconstruire l'APK (ou relancer le workflow).

# Générateur de contacts PerfectCX

Outil web (100% local, sans backend) pour préparer en quelques secondes le fichier `IMPORT-CONTACTS-PCX.xlsx` utilisé pour lancer les campagnes WhatsApp EcolePay dans **PerfectCX** — pour une ou plusieurs écoles à la fois.

Fini le copier-coller manuel numéro par numéro : importe l'export du dashboard école, l'outil extrait les contacts, les met en forme selon le modèle attendu, et génère le fichier `.xlsx` prêt à charger.

## Pourquoi cet outil

Chaque campagne demandait de :
- récupérer les numéros de téléphone des parents à la main,
- construire un identifiant `CODE_ECOLE-01`, `CODE_ECOLE-02`... pour chaque contact,
- ajouter le préfixe `+225` sans espace,
- répéter l'opération école par école.

Ce processus, fait manuellement, prenait du temps et devenait vite fastidieux dès qu'il fallait traiter plusieurs écoles le même jour. Cet outil automatise l'ensemble.

## Fonctionnalités

- **Import direct depuis le dashboard** : glisse un export Excel/CSV du dashboard école (colonnes `Tél. parent` et `Tél. parent 2`), l'outil détecte les colonnes automatiquement et extrait les numéros.
- **Détection intelligente des colonnes** : reconnaît les variantes d'intitulés (avec ou sans accents, "Tél. parent 2", "Téléphone Parent"...), même si l'en-tête n'est pas sur la première ligne.
- **Nettoyage automatique** : ignore les cellules vides, les tirets `—`, et signale les numéros invalides (différents de 10 chiffres) sans bloquer le reste de l'import.
- **Déduplication** : un même numéro de parent qui revient pour plusieurs enfants n'est compté qu'une seule fois.
- **Saisie manuelle possible** : les numéros peuvent aussi être collés à la main (un par ligne, séparés par des virgules, ou même en un seul bloc de chiffres collé sans séparateur).
- **Multi-écoles** : ajoute autant de blocs "école" que nécessaire, chacun avec son propre code, puis exporte tout en **un seul fichier**.
- **Aperçu avant export** : un tableau affiche exactement ce qui sera écrit dans le fichier final (id, name, phone_number, ecole) avant de télécharger.
- **Export conforme au modèle PerfectCX** : génère les colonnes `id, name, email, identifier, phone_number, ip_address, ecole, custom_attribute_1, custom_attribute_2`, avec :
  - `id` : le numéro à 10 chiffres, en texte, sans perte du 0 initial ;
  - `name` : `CODE_ECOLE-01`, `CODE_ECOLE-02`, ... dans l'ordre d'ajout ;
  - `phone_number` : `+225` suivi du numéro, sans espace ;
  - `ecole` : le code école, identique pour tous les contacts du bloc.

## Utilisation

1. Ouvre `generateur-contacts-pcx.html` dans un navigateur (double-clic, ou héberge-le en page statique — voir plus bas).
2. Pour chaque école :
   - renseigne le **code école** (ex : `NDIB01`) ;
   - soit **glisse le fichier export du dashboard** dans la zone d'import, soit **colle les numéros** manuellement ;
   - vérifie les numéros affichés, corrige si besoin ;
   - clique **Ajouter à la liste**.
3. Répète pour chaque école à inclure dans la campagne du jour.
4. Vérifie le tableau **Aperçu avant export**.
5. Clique **Télécharger le .xlsx** → un seul fichier prêt à importer dans PerfectCX.

Aucune installation, aucune dépendance à installer : tout tourne dans le navigateur, aucune donnée n'est envoyée à un serveur.

## Format de fichier reconnu à l'import

L'outil lit un export Excel (`.xlsx`, `.xls`) ou CSV du dashboard école, à condition qu'il contienne au moins une colonne dont l'intitulé ressemble à `Tél. parent` (les variantes avec ou sans accent, majuscule/minuscule, et les colonnes `Tél. parent 2`, `Tél. parent 3`, etc. sont aussi détectées automatiquement).

## Stack technique

- HTML / CSS / JavaScript vanilla — aucun framework, aucune étape de build.
- [SheetJS (xlsx)](https://sheetjs.com/) pour la lecture des fichiers importés et la génération du fichier `.xlsx` exporté, chargé depuis un CDN.

## Déployer sur GitHub Pages (optionnel)

Pour y accéder depuis n'importe où sans garder le fichier en local :

1. Pousse `generateur-contacts-pcx.html` (renommé en `index.html`) à la racine du dépôt.
2. Dans **Settings → Pages**, choisis la branche `main` et le dossier `/ (root)`.
3. L'outil sera accessible à `https://<ton-utilisateur>.github.io/<nom-du-repo>/`.

## Limites connues

- Conçu pour le format de numéro ivoirien à 10 chiffres (indicatif `+225`).
- La détection de colonnes se base sur l'intitulé d'en-tête ; si le dashboard change radicalement de nom de colonne, un ajustement du code peut être nécessaire.

## Licence

Usage interne EcolePay. Adapte cette section selon ce que tu souhaites publier (privé, MIT, etc.).

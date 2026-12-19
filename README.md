<div align="center">

<img src="docs/logo.svg" width="96" alt="Logo AutoBio">

# AutoBio

**L'autobiographie de tes véhicules.**
Entretiens, rappels, pleins, dépenses, documents… et des statistiques pour comprendre ce que ta voiture te coûte vraiment.

*par GenyusLabs · application Android · 100 % en français*

</div>

---

## En un coup d'œil

| | |
|---|---|
| 🔧 **Entretien** | Un plan d'entretien par véhicule, avec des rappels en km et en date |
| ⛽ **Pleins** | Consommation, prix du litre, autonomie, enseignes |
| 📸 **Lecture photo** | Photographie la pompe ou le compteur : litres, montant et kilomètres se remplissent tout seuls |
| 📊 **Statistiques** | Coût au km, coût par mois, records, qualité des données |
| 🔔 **Rappels** | Notifications le matin à 9 h, même appli fermée |
| 📅 **Agenda** | Ajout d'une échéance à Google Agenda en un appui |
| 💾 **Sauvegarde** | Un seul fichier JSON, copies automatiques, restauration facile |

<p align="center">
  <img src="docs/screens/fiche.png" width="190" alt="Fiche véhicule">
  <img src="docs/screens/statistiques.png" width="190" alt="Statistiques">
  <img src="docs/screens/rappels.png" width="190" alt="Rappels">
  <img src="docs/screens/catalogue.png" width="190" alt="Plans constructeur">
</p>

*(captures réalisées avec un véhicule fictif)*

---

## 📸 Lecture photo

Dans les formulaires **Plein**, **Entretien** et **Dépense**, un bouton photographie ce que tu veux saisir :

- **Lire la pompe** : cadre l'écran de la pompe. L'appli repère le montant, les litres et le prix au litre, et vérifie qu'ils sont cohérents entre eux (montant ≈ litres × prix) avant de remplir les champs.
- **Lire le compteur** : cadre le compteur kilométrique. L'appli ignore le compteur partiel et choisit le nombre le plus proche de ton dernier kilométrage connu.

Le bouton ouvre **directement l'appareil photo**. La lecture se fait **sur le téléphone**, sans connexion ni service en ligne (reconnaissance de texte ML Kit embarquée). La photo n'est jamais enregistrée dans ta photothèque : elle reste dans l'espace privé de l'appli le temps de la lecture, puis elle est supprimée. Rien n'est envoyé. Les champs sont seulement pré-remplis, **vérifie toujours les chiffres avant d'enregistrer**. Disponible dans l'application Android uniquement.

## 📊 Statistiques

Un seul écran, léger à lire : un gros chiffre, quatre chiffres clés, un graphique que tu choisis, puis quatre sections repliées.

- **Période** au choix : ce mois, 3 mois, 12 mois, depuis l'achat.
- **Chiffre principal** : coût d'usage (carburant + entretien + autres frais), avec le coût au km, le coût par mois et les kilomètres parcourus.
- **Graphiques** : dépenses par mois, consommation à chaque plein, prix du litre, kilomètres par mois.
- **Carburant** : litres, dépensé, autonomie moyenne, délai entre pleins, détail par enseigne.
- **Coûts** : répartition, derniers entretiens, prix d'achat, coût de possession, projection sur 12 mois.
- **Records** : meilleure et pire consommation, plein le plus cher, plus gros plein, litre le moins cher, plus longue distance.
- **Qualité des données** : repère les intervalles entre pleins exclus des moyennes (par exemple un plein oublié), pour que les chiffres restent justes.

> Le coût réel au km « achat inclus » reste indicatif : il répartit le prix d'achat sur les kilomètres enregistrés dans l'appli.

## 🔧 Entretien et plans constructeur

Dans la fiche véhicule, **Plan d'entretien › Charger un plan constructeur** (proposé automatiquement à la création d'un véhicule Audi).

- Catalogue **Audi** depuis 2019 (`js/catalog.js`), calculé **par modèle et par motorisation** : essence, diesel, hybride rechargeable, sportive, électrique. Un électrique n'a ni vidange ni bougies, un diesel a un filtre à carburant, une Q7 a une boîte tiptronic, un TT une S tronic et un coupleur quattro, etc.
- **Sources uniquement françaises ou d'Europe de l'ouest** : catalogue d'entretien Audi Service France 2016 (TT, A3, A4, A5, A6, A7, Q3, Q5), programme d'étude Audi 438 (version française), Audi France, Audi UK pour l'électrique, guides d'atelier allemands qui s'appuient sur les données constructeur. Chaque opération indique ses sources, avec un lien.
- **Autres marques, par moteur** : Peugeot, Citroën, DS, Opel, Renault, Dacia, Toyota, Volkswagen, Ford, Tesla. Les intervalles changent d'un moteur à l'autre (filtre à air, bougies, courroie…), donc chaque plan correspond à un moteur précis. Couverture partielle pour l'instant : les plans Peugeot et Toyota viennent de documents constructeur, les autres de Haynes UK et sont signalés « source secondaire, à vérifier dans le carnet ». Les données sont dans `data/catalogue/` et se régénèrent avec `node tools/build-catalog-fr.mjs`.
- **Rien n'est deviné.** Audi ne publie pas de tableau public par modèle. Quand les sources ne confirment pas une valeur (huile de boîte tiptronic de l'A8, S tronic à embrayage sec des petits moteurs, courroie ou chaîne selon le moteur…), l'opération est proposée désactivée avec l'explication, ou absente.
- **Valeurs retenues** : entretien LongLife 30 000 km ou 2 ans, liquide de frein au bout de 3 ans puis tous les 2 ans, filtre d'habitacle tous les 2 ans, filtre à air 90 000 km, bougies 60 000 km ou 6 ans, huile de boîte S tronic 60 000 km, électrique : inspection tous les 2 ans.
- Ce sont des repères : **le carnet d'entretien et l'indicateur de service du véhicule restent la référence.**

## 🧩 Widget d'ajout rapide

Sur l'écran d'accueil d'Android : appui long → Widgets → **AutoBio · Ajout rapide**. Il affiche le véhicule (dernière saisie), son kilométrage et la prochaine échéance, avec 4 boutons : **Plein**, **Entretien**, **Dépense**, **Km**. Chaque bouton ouvre directement le bon formulaire (liens `autobio://add/<type>`). Le texte se met à jour dès que les données changent dans l'appli.

## 🌍 Langue, carnet PDF, version

- **Français / English** : Réglages → Langue. Tous les écrans, messages, notifications, dates et nombres suivent la langue choisie. Les notes et sources du catalogue constructeur sont aussi traduites.
- **Carnet d'entretien (PDF)** : fiche du véhicule → *Carnet d'entretien (PDF)*. Historique, échéances, dépenses et synthèse ; sur Android, la feuille de partage s'ouvre (Drive, Mail, WhatsApp…).
- **Plein plus rapide** : la station du dernier plein est préremplie et un champ *Prix au litre* calcule le total.
- **Version installée** : en bas des Réglages.

## ✨ Saisie, rappels et sécurité

- **Échéance estimée** : une échéance en km affiche aussi « vers mars 2027 » d'après ton rythme réel.
- **Relances** : une échéance dépassée est rappelée tous les 3 jours (4 fois). Bouton **Fait** sur la notification : ouvre l'entretien déjà rempli pour cette opération.
- **Dicter** (plein, dépense) : « 42 litres 78 euros 128450 km », « péage 12 euros 50 ». **Lire la facture** (entretien) : date, montant TTC et kilométrage.
- **Archiver un véhicule vendu** (prix de vente facultatif) : il quitte le garage et les rappels, l'historique reste.
- **Export CSV** pour un tableur (Réglages), **thème** clair / sombre / auto, **verrouillage** par le code ou l'empreinte du téléphone, **widget** et raccourcis d'appui long sur l'icône (Plein, Dépense, Km, Entretien), véhicule du widget au choix.

## 🔔 Rappels, notifications et agenda

- **Rappels** : chaque échéance (opération du plan, contrôle technique, assurance) est suivie en km et/ou en date. Les échéances en km sont converties en date estimée d'après ton rythme de conduite.
- **Notifications** : dans l'APK, elles sont programmées à 9 h (quelques jours avant, puis le jour même) et reprogrammées à chaque modification. Sur le web, elles s'affichent à l'ouverture de l'appli.
- **Google Agenda** : un bouton *Ajouter à l'agenda* sur chaque échéance. Sur le web, il ouvre Google Agenda avec l'événement pré-rempli. Dans l'APK, il crée l'événement en un appui. L'aperçu affiche le titre exact avant l'ajout.
- **Pop-up intelligent** : après un entretien, la création d'une opération ou un changement de date de contrôle technique ou d'assurance, l'appli propose d'ajouter la prochaine échéance. Désactivable dans les Réglages.

## 💾 Tes données

Tout vit dans **un seul document de travail JSON**, remplacé automatiquement à chaque modification :

```
AutoBio_live-data.json
```

Il contient une clé `_note` (en anglais) qui rappelle qu'il est créé par AutoBio.

**Où il est rangé.** Dans l'APK, tu choisis l'emplacement avec le sélecteur de fichiers d'Android. Choisis « Drive » pour le retrouver sur tous tes appareils, ou garde-le sur le téléphone. Aucune API Google, aucune configuration. Les photos et documents restent sur le téléphone.

**Nouveau téléphone ou réinstallation.** Au premier lancement, l'appli demande « As-tu déjà utilisé AutoBio ? ». Si oui, elle relie ton document et retrouve tout.

**Dans un navigateur**, sans sélecteur de fichiers, les données restent dans le navigateur, avec copie manuelle et restauration depuis un fichier.

### Les filets de sécurité

| Quoi | Comment |
|---|---|
| Enregistrement | Le document est remplacé 2,5 s après chaque modification |
| Copie datée | `AutoBio_backup_AAAA-MM-JJ.json`, gardée 14 jours sur le téléphone |
| Copies de sécurité | `AutoBio_safety_…` avant une restauration, un remplacement ou un écrasement après conflit |
| Copie manuelle | Réglages › Télécharger une copie |
| Fichier indisponible | Les changements restent sur le téléphone, la pastille l'indique et l'appli réessaie toute seule |
| Restauration | Réglages › Restaurer depuis un fichier .json |

**Format** : `{ _note, schema, updatedAt, vehicles[], maintenances[], fuels[], expenses[], documents[] }`. Dates `AAAA-MM-JJ`, identifiants uniques, montants en euros.

---

## 🚀 Installer l'appli

1. Ouvre l'onglet **Releases** du dépôt.
2. Télécharge le dernier `AutoBio-x.y.z.apk` sur ton téléphone.
3. Installe-le (autorise l'installation depuis cette source si Android le demande). Une mise à jour s'installe par-dessus la version existante, sans perdre de données.

## 🛠️ Pour développer

**Essayer dans un navigateur**

```bash
python3 -m http.server 8080      # puis http://localhost:8080
```

**Tests** (Playwright, plugins Android simulés, jeu de données fictif)

```bash
npm install --no-save playwright
python3 -m http.server 8099 &
node tests/e2e.js
```

**Construire l'APK**

```bash
npm install
npm run sync        # copie l'appli dans www/ et synchronise le projet Android
```

**Publier une version.** Un tag `v*` déclenche `.github/workflows/release.yml` : les tests tournent, puis l'APK est construit, signé et publié dans *Releases*.

```bash
git tag v0.1.9 && git push origin v0.1.7
```

<details>
<summary>Signature de l'APK (une seule fois)</summary>

Crée une clé, puis ajoute trois secrets dans *Settings › Secrets and variables › Actions*.

```bash
keytool -genkeypair -v -keystore autobio.keystore -alias autobio -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 autobio.keystore      # contenu à mettre dans KEYSTORE_BASE64
```

Secrets : `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`autobio`). Sans eux, la release contient un APK de test (debug). **Garde une copie de la clé hors de GitHub** : sans elle, impossible de mettre à jour l'appli installée.

</details>

<details>
<summary>Contrat des plugins natifs (APK)</summary>

- `AutoBioFile.pickFile({ mode: 'open' | 'create', name }) → { uri, name }`, `read({ uri }) → { content }`, `write({ uri, content })` : sélecteur de fichiers Android (Storage Access Framework).
- `AutoBioCalendar.addEvent({ title, start, end, notes, allDay })` : crée un événement dans l'agenda du téléphone.
- `AutoBioOcr.scan() → { text, cancelled }` : ouvre l'appareil photo, lit le texte de la photo (hors connexion) puis supprime la photo aussitôt.
- `AutoBioOcr.readText({ image }) → { text }` : lit le texte d'une image fournie (JPEG en base64).

</details>

<details>
<summary>Organisation du code</summary>

| Fichier | Rôle |
|---|---|
| `index.html`, `styles.css` | Interface, thème clair et sombre automatique |
| `js/ui.js` | Écrans et actions |
| `js/store.js` | Données locales et calculs (consommation, rappels, statistiques) |
| `js/storage.js` | Fichier choisi, file d'envoi, copies locales, restauration |
| `js/agenda.js` | Bouton « Ajouter à l'agenda » |
| `js/notify.js` | Notifications de rappels |
| `js/ocr.js` | Lecture photo : analyse des chiffres de la pompe et du compteur |
| `js/catalog.js`, `js/catalog-fr.js` | Catalogue de plans d'entretien (Audi par famille de moteur, autres marques par moteur ; `catalog-fr.js` est généré) |
| `js/blobs.js` | Photos et documents locaux |
| `android/` | Projet Android (Capacitor) et plugins natifs en Java |
| `tests/e2e.js`, `tests/ocr.test.mjs`, `tests/catalog.test.mjs` | Test de bout en bout, lecture photo et cohérence du catalogue |

</details>

---

<div align="center"><sub>AutoBio · GenyusLabs</sub></div>

## Nouveautés 0.1.18

- **Rappel de kilométrage** (Réglages › Rappels) : une notification toutes les 2, 3 ou 4 semaines après le dernier relevé ; le bouton « Mettre à jour » ouvre directement le pop-up kilométrage.
- **Widget** : jusqu’à 3 échéances affichées (format 4×3).
- **Sauvegarde visible** : « Dernier envoi … · il y a 2 h » dans les Réglages, et une alerte dans le Garage si le fichier n’a pas été mis à jour depuis 24 h, ou si aucune copie n’a été téléchargée depuis 30 jours (sans fichier relié).
- **Annuler une suppression** : bouton « Rétablir » dans la bulle (plein, entretien, dépense, opération du plan, véhicule).
- **Consommation inhabituelle** : alerte après un plein ≥ 25 % (et ≥ 1,5 L/100 km) au-dessus de la moyenne des pleins précédents (5 relevés minimum).
- **Pneus hiver / été** : dates saisies dans la fiche du véhicule, rappel chaque année à la même date.
- **Copier un plan** d’un véhicule vers un autre (Plan d’entretien › Copier depuis un autre véhicule).

## 0.1.19

- **Assurance mensualisée** : dans la fiche du véhicule, « Paiement de l’assurance » Annuel/Mensuel, mensualité, jour de prélèvement et date de début. Une dépense « Assurance » est créée chaque mois échu (modifiable, supprimable, jamais recréée une fois supprimée) et compte dans les statistiques.

## 0.1.20

- **Verrouillage** : correction du prompt d’empreinte qui revenait en boucle à la réouverture de l’appli (les va-et-vient de l’écran de confirmation Android ne relancent plus le verrou).

## 0.1.21

- **Facture de garage → entretien** : bouton « Scanner une facture de garage » sur la fiche du véhicule (APK). La photo remplit la date, le coût, le kilométrage et le garage, et coche les opérations du plan retrouvées sur la facture (vidange, filtres, distribution, freins…). Tout reste à vérifier avant d’enregistrer.

## 0.1.22

- **Navigation par véhicule** : menu burger (en haut à gauche) avec la liste des véhicules, Tous les véhicules, Rappels et Réglages ; barre du bas dédiée au véhicule ouvert : Général, Carburant, Entretien (historique / plan), Dépenses, Stats. L’appli s’ouvre sur le dernier véhicule consulté.
- **Photo du véhicule** : bandeau en tête de la fiche (appareil photo ou galerie), réduite à 1200 px et enregistrée dans le fichier AutoBio.

## 0.1.26
- **Lecture de la pompe fiabilisée** : fonctionne désormais sans prix au litre affiché (montant + litres suffisent), sans libellés, malgré une date ou un n° de pompe sur l'écran, avec chiffres espacés ou lettres confondues avec des chiffres (O/0). En cas d'échec, le texte lu est noté dans le journal de diagnostic (Réglages) pour analyser.

## 0.1.25
- Correctif : une alerte « null » s'affichait sur Mes véhicules quand aucune sauvegarde n'était à signaler ; l'avis de mise à jour s'affiche désormais aussi correctement.

## 0.1.24
- **Avis de mise à jour** : AutoBio compare sa version à la dernière publication GitHub (au plus une fois par 24 h, désactivable dans Réglages) et affiche « Version X disponible » sur le Garage, avec un bouton de téléchargement. Aucune donnée n'est envoyée.
- **Test de non-régression des fichiers** : des fichiers d'anciennes versions (première version, archivage, fusion/photo, fichier dégradé) sont rejoués à chaque build : aucune ligne perdue, aucun NaN, calculs/PDF/CSV/notifications sans erreur, fusion sans perte.

## 0.1.23

- **Rappels plus intelligents** : récapitulatif du lundi à 9 h (option), alerte quand une échéance au kilomètre approche alors que le kilométrage n’a pas été mis à jour depuis 3 semaines, contrôle technique estimé à partir de la date de mise en circulation (avant 4 ans, puis tous les 2 ans) quand aucune date n’est saisie.
- **Coût réel de possession** : valeur estimée (ou prix de vente), dépréciation, dépenses d’usage, coût par mois et par km, objectif au km ; **Bilan à la revente** en PDF (onglet Stats).
- **Plusieurs appareils / plusieurs personnes sur le même fichier** : la synchronisation fusionne ligne par ligne (chaque ligne a sa date de modification, une suppression laisse une trace) au lieu de demander quel fichier garder. Une restauration fait foi pour tous les appareils.
- **Diagnostic** (Réglages) : journal technique gardé sur le téléphone, partageable en .txt ; il ne contient jamais tes données.

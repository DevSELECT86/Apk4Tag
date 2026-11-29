# Apk4Tag (APK Android)

![Capture d'écran de l'application](<apk4tag.png>)

Application .NET MAUI (.NET 10) pour ouvrir, visualiser et mesurer des fichiers techniques (CAO, images, PDF, Excel).

## Fonctionnalités

- Ouverture de fichiers (avec aperçu) :
  - **.tag**
  - **.dxf**
  - **.dwg**
  - **.pdf** (aperçu de la première page)
  - **.xls / .xlsx** (rendu HTML intégré)
  - **images** : `.png`, `.jpg`, `.jpeg`, `.bmp`, `.gif`, `.webp`, `.tif`, `.tiff`
- Navigation visuelle :
  - Pan (déplacement)
  - Zoom / dézoom (dont double-tap)
  - Ajustement à l’écran
- Mesure sur modèles vectoriels (`.tag`, `.dxf`, selon fichier `.dwg`) :
  - **Mode linéaire**
  - **Mode orthogonal**
  - Re-sélection des points d’accroche
- Historique de fichiers récents avec aperçus.

## Stack technique

- **.NET 10**
- **.NET MAUI**
- Principales dépendances :
  - `ACadSharp` (lecture DWG)
  - `ExcelDataReader` + `ExcelDataReader.DataSet` (lecture Excel)

## Plateformes cibles

- **Android** (cible principale)
- **Windows** (activée conditionnellement sous Windows)

## Prérequis

- Visual Studio 2026 avec la charge de travail **.NET MAUI**
- SDK **.NET 10**
- Pour Android : SDK/émulateur Android configuré

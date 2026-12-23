<div align="center">

<img src="icone.png" width="96" alt="">

# Nodum

**Ton planning, tes cours, tes notes et tes mails de l’IUT2 Grenoble, dans une seule application.**

[![Version](https://img.shields.io/github/v/release/aravenad/nodum-releases?label=version&color=b5c6ff&labelColor=161617)](https://github.com/aravenad/nodum-releases/releases/latest)
![Windows 10+](https://img.shields.io/badge/Windows-10%2B-0078d4)
![Linux](https://img.shields.io/badge/Linux-x86__64-fcc624?logo=linux&logoColor=black)
![Android 10+](https://img.shields.io/badge/Android-10%2B-3ddc84?logo=android&logoColor=white)
[![Licence](https://img.shields.io/badge/licence-MIT-b5c6ff?labelColor=161617)](LICENCES.txt)

[Télécharger](https://github.com/aravenad/nodum-releases/releases/latest)

<img src="apercu.webp" alt="Accueil, notes et mails de Nodum sur ordinateur et sur téléphone, avec des données fictives">

</div>

## Installer

- **Windows** : ouvrir `nodum-windows-installer.exe`. L’installeur n’est pas signé : si SmartScreen s’affiche, choisir **Informations complémentaires**, puis **Exécuter quand même**.
- **Linux** : extraire `nodum-linux-x86_64.tar.gz`, puis lancer `sh nodum/installer.sh`. Chrome ou Chromium est nécessaire.
- **Android** : ouvrir `nodum-android.apk` sur le téléphone et autoriser l’installation si Android le demande.

Pour vérifier un fichier, comparer son empreinte SHA-256 à celle de `SHA256SUMS`. Sous Windows : `Get-FileHash nodum-windows-installer.exe`. Sous Linux : `sha256sum --ignore-missing --check SHA256SUMS`.

Nodum vérifie lui-même ses mises à jour, puis les propose à l’ouverture. Les réglages et la session sont conservés.

Projet étudiant personnel, sans lien avec l’Université Grenoble Alpes ni l’IUT2 Grenoble.

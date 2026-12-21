# mga-versions

Versions publiées de **MGA**, lues par l'application pour ses mises à jour automatiques.

- Chaque version (`vX.Y.Z`) contient l'installateur Windows, sa signature (`.sig`) et `latest.json`.
- MGA lit `https://github.com/Niedra7410/mga-versions/releases/latest/download/latest.json`,
  compare la version, puis télécharge l'installateur. Il n'installe qu'un paquet signé avec la clé de MGA.
- Ce dépôt ne contient pas de code : il est rempli depuis le dépôt de MGA
  (`scripts/publier-versions.sh`, ou automatiquement avec le secret `MGA_VERSIONS_TOKEN`).

Installer MGA à la main : ouvrir la dernière version dans **Releases**, télécharger `MGA_x.y.z_x64-setup.exe`, le lancer.

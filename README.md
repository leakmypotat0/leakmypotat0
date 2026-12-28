<img src="banniere.gif" alt="leakmypotat0, analyse de malware, reverse et détection" width="100%">

J'analyse des malwares récents, surtout des infostealers et des RAT vendus comme service. Je les démonte pour comprendre ce qu'ils volent, comment ils parlent à leur serveur, et comment les détecter.

### Malwares analysés

| Malware | Technologie | En une phrase |
| --- | --- | --- |
| Krusty Stealer | Java, Node.js | Un faux Java Updater qui vole les comptes et prend le contrôle du PC |
| MirrorStealer | Electron, bytecode V8 | Un faux composant Microsoft qui piège les wallets crypto |
| Vamp Stealer | Electron | Un faux service Microsoft qui vole les comptes et prend la main sur le PC |
| Hades Stealer | Electron, bytecode V8 | Une fausse appli de soirée film qui cache un contrôle à distance |
| Crave Stealer | Binaire natif | Un programme Microsoft légitime détourné pour charger un voleur |

Pour chacun : chaîne d'infection, indicateurs de compromission, MITRE ATT&CK, détection et remédiation.

### Outils

- **Analyse statique :** Malcat, Detect It Easy, JADX, dnSpy, PyInstxtractor
- **Analyse dynamique :** Tria.ge, Any.run, Windows Sandbox, HTTP Toolkit
- **Détection :** YARA, Sigma
- **Réseau et code :** Wireshark, Python, JavaScript, Bash

Aucun malware n'est partagé ici. Mes analyses servent à détecter et à se protéger.

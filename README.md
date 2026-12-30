<h1 align="center">K. Restore by KAYZEN : téléchargements</h1>

<p align="center"><b>Récupération de fichiers supprimés, de disques formatés et de volumes de NAS pour Windows 10 et 11. Gratuit, sans limite de volume, sans installation ni compte.</b></p>

<p align="center"><img src="docs/fenetre.png" alt="Fenêtre de K. Restore, page des fichiers retrouvés" width="860"></p>

## Avant de télécharger

**N'enregistrez rien sur le disque qui a perdu vos fichiers**, pas même K. Restore : chaque nouveau fichier peut en recouvrir un ancien. Téléchargez-le depuis un autre ordinateur ou sur une clé USB.

## Télécharger

Les fichiers officiels sont dans la **[dernière version](https://github.com/kayzen-lyon/krestore-telechargement/releases/latest)** :

| Fichier | Usage |
|---|---|
| `K-Restore.exe` | La fenêtre. Aucune installation : lancez le fichier. |
| `krestore-cle.iso` | Facultatif : l'image de la clé de démarrage, quand Windows ne démarre plus |
| `krestore-cli.exe` | Facultatif : la ligne de commande |
| `SHA256.txt` | Empreintes pour vérifier les fichiers |
| `LICENCES.txt` | Licences des composants inclus |

`version.txt` est lu par le logiciel pour signaler les mises à jour. Configuration : Windows 10 ou 11, 64 bits.

Mode d'emploi : [restore.kayzen-lyon.com/guide](https://restore.kayzen-lyon.com/guide).

## À savoir

- Le disque analysé est ouvert en lecture seule. Seule exception, toujours demandée : un cliché instantané Windows pour lire un volume BitLocker déjà ouvert.
- **Aucun résultat n'est garanti.** Un contenu recouvert est perdu, et un SSD efface souvent lui-même les données supprimées (TRIM).
- Si le disque fait du bruit ou se bloque, arrêtez-le : chaque lecture peut aggraver la panne.
- La clé de démarrage a été essayée en machine virtuelle, pas encore sur une grande variété d'ordinateurs.

## Questions fréquentes

**Windows SmartScreen affiche un avertissement, est-ce normal ?** K. Restore n'est pas signé numériquement. Vérifiez que le fichier vient de ce dépôt et comparez son empreinte avec `SHA256.txt`.

**K. Restore se connecte-t-il à Internet ?** Seulement pour demander à GitHub, à l'ouverture, s'il existe une version plus récente. Rien n'est envoyé sur vous ou vos fichiers.

**Où signaler un problème ?** À contact@kayzen-lyon.fr.

## Licences

K. Restore est sous licence MIT et fondé sur [OpenRecover](https://github.com/Cukkoo12/OpenRecover), de Cukkoo12 (MIT). Les tables AAC ([sources/aac_tables.rs](sources/aac_tables.rs)) viennent de Symphonia et restent sous MPL 2.0. La clé de démarrage contient un système Debian réduit : la liste des paquets est dans [paquets-cle.txt](paquets-cle.txt), leurs sources sur [snapshot.debian.org](https://snapshot.debian.org/). Détail dans [LICENCES.txt](LICENCES.txt).

---

Créé par [Kayzen Lyon](https://www.kayzen-lyon.com). Voir aussi [K. Erase](https://erase.kayzen-lyon.com), l'effacement définitif.

# Remora — téléchargements

*Ta tablette s'accroche à ton PC, comme le rémora au requin.*

Remora transforme un téléphone ou une tablette en **console de contrôle du PC Windows**, façon
Steam Deck : lancer des applis et des jeux, gérer le son et le micro, la musique (Apple Music,
Spotify, Deezer), voir les stats du PC (CPU, GPU, températures, FPS), des scènes en un appui…
Tout passe par le WiFi de la maison.

Ce dépôt ne contient que les **fichiers d'installation**.

## Télécharger (dernière version)

| | |
|---|---|
| **PC Windows 10 / 11** | [Remora-Setup.exe](https://github.com/bastam-code/remora-releases/releases/latest/download/Remora-Setup.exe) |
| **App Android 6+** (facultatif) | [Remora.apk](https://github.com/bastam-code/remora-releases/releases/latest/download/Remora.apk) |

Toutes les versions : [Releases](https://github.com/bastam-code/remora-releases/releases).

## Installer en 4 étapes

1. **Sur le PC** : lance `Remora-Setup.exe`.
   - « Windows a protégé votre ordinateur » → *Informations complémentaires → Exécuter quand même*
     (le programme n'est pas signé, c'est normal).
   - Erreur **4551** → c'est *Smart App Control* : *Paramètres → Confidentialité et sécurité →
     Sécurité Windows → Contrôle des applications et du navigateur → Smart App Control → Désactivé*.
2. **Mets le WiFi du PC en réseau privé** : *Paramètres → Réseau et Internet → Wi-Fi → ton réseau →
   Réseau privé*. Sinon le téléphone ne trouve pas le PC.
3. **Sur le téléphone** (même WiFi) : scanne le QR code affiché sur le PC (ou installe l'app
   Android, qui trouve le PC toute seule).
4. Tape le **code PIN** affiché sur le PC (une seule fois par appareil).

## Mises à jour

Automatiques : Remora vérifie ce dépôt régulièrement et s'installe tout seul (jamais pendant une
partie). L'app Android affiche « Nouvelle version » : un appui sur *Mettre à jour*, puis *Installer*.

## Sécurité

Remora ne répond qu'aux appareils du réseau de la maison (jamais depuis Internet), demande un code
PIN, et bloque après 5 essais ratés.

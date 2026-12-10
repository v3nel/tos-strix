# Strix for TOS 7 App Center

Packaging repository: **tos-strix** — https://github.com/v3nel/tos-strix

This tree builds two TerraMaster TOS 7 App Center Docker packages for [Strix](https://github.com/eduard256/Strix), a tool that finds the working stream URLs of IP cameras by testing the known URL patterns of 3,600+ camera brands. **It runs in limited mode here** (no host networking, no ARP or mDNS discovery). One archive per architecture, from the same sources: `x86_64` (AMD64) and `aarch64` (ARM64).

The packaging in this repository (Compose templates, language file, icon, build scripts and this README) is Copyright (c) 2026 Venel, under the MIT License in `LICENSE`. Strix itself remains Copyright (c) (c) 2025 eduard256, MIT. This repository does not vendor the application. See `NOTICE`.

`publisher` in `config.ini` and `auth` in all 26 language sections are `Venel`. `help` stays the upstream issue tracker, https://github.com/eduard256/Strix/issues. `official` stays https://github.com/eduard256/Strix. No `TZ` value is set: the NAS decides the timezone (guide chapter 9, rule 7).

Pinned image, Docker Hub only: `eduard256/strix:2.2.0`.

| TOS architecture | OCI manifest |
|---|---|
| `x86_64` (linux/amd64) | `sha256:e2ad36ccb18b5e01279a478aebe5dbadde82f219666ed54a8852f3d0e259435e` |
| `aarch64` (linux/arm64) | `sha256:1cf2a2c4091cf4781d91738cc040b8d2091d1af6dd9b3b2ec1c30bdd4053666d` |

Host port `18096`, user `65534:65534` (the image's `nobody`, verified), `cap_drop: ALL`, `no-new-privileges`. The camera database is baked into the image, so the app keeps no data and there is no data volume. Upstream recommends `network_mode: host` plus `NET_RAW` and `NET_ADMIN` for ARP/mDNS discovery; TOS forbids host networking, so only the probing that works over ordinary TCP connections to the camera address you type in is available. The app has no login.

Build both archives and run the official self-test: `make`. Official self-test on 9 December 2026 (`TOSAppSelfTestingTool` 1.0.3), both archives and both source directories: **check passed**, 0 warnings.

| Archive | SHA-256 |
|---|---|
| `dist/strix_x86_64.tar.gz` | `6d1b339194d7e928fbc81f20d5429c357dfb96d26414baaf6b96156aa253fd92` |
| `dist/strix_aarch64.tar.gz` | `7bb2b9cbc57a0cee2ae853680faab0a71e35888ae31eebfd584fae29423411c5` |

The same sums are in `SHA256SUMS`. The build is reproducible. Not verified on a real TOS NAS: see the test table below.

---

# Paquet TOS 7 App Center pour Strix

Paquet Docker pour le centre d'applications TerraMaster TOS 7 : [Strix](https://github.com/eduard256/Strix) (MIT), outil qui trouve les URL de flux qui fonctionnent pour les caméras IP en testant les modèles d'URL connus de plus de 3 600 marques. **Il fonctionne ici en mode limité** (pas de réseau hôte, pas de découverte ARP ni mDNS). Deux archives, `x86_64` (AMD64) et `aarch64` (ARM64), à partir des mêmes sources.

Guide suivi : [terramaster-tos/tos-app-pkg-tools](https://github.com/terramaster-tos/tos-app-pkg-tools) **v2.7**, chapitres 8, 9, 15 et 16. Outil officiel : `TOSAppSelfTestingTool` **v1.0.3-beta**.

## Ce qui a été construit

Chaque archive contient exactement les quatre fichiers du chapitre 9.2 : `config.ini`, `strix.lang` (26 langues), `strix.svg` (icône originale, pas le logo amont) et `docker-compose.yml` (Compose 3.8, image épinglée par empreinte, utilisateur `65534:65534`, contrôle de santé).

| Chemin | Contenu |
|---|---|
| `package/templates/` | Modèles `config.ini` et `docker-compose.yml` |
| `package/common/` | Fichier de langue et icône |
| `package/x86_64/`, `package/aarch64/` | Arbres rendus |
| `image-lock.json` | Version et empreintes SHA-256 |
| `scripts/build.sh`, `Makefile` | Construction et contrôle |
| `dist/` | Archives, sommes SHA-256, rapports de l'outil officiel |
| `LICENSE` / `NOTICE` | MIT pour le packaging (Venel) ; Strix reste MIT |

L'identifiant est `strix`. Catégories : `Utilities`, `Security`. Interface web sur le port `18096` : `path` = `http://${ip}:18096`, `open_path` = `true`, `x-app-meta` présent.

## Version épinglée

Image `eduard256/strix:2.2.0` (Docker Hub), index `sha256:c000c723b985a5f4a98e8d738dc1b04294e6b7343fcf2576031c2732abb82789`, résolue le 9 décembre 2026. Chaque paquet épingle le manifeste de son architecture (tableau ci-dessus), pas l'index. L'étiquette `latest` n'est pas utilisée. L'image fixe l'utilisateur `nobody` (65534, vérifié) et contient `sh` et `wget`. La base de caméras (`cameras.db`) est dans l'image : l'application ne conserve aucune donnée, d'où l'absence de volume de données (le guide exige des volumes pour les données persistantes ; il n'y en a pas ici).

## Construire

```bash
make
```

Le script télécharge `TOSAppSelfTestingTool_amd64` v1.0.3-beta (SHA-256 vérifié), régénère les arbres, produit des archives reproductibles et relance l'outil officiel.

## Installation et utilisation

1. Installer et activer **DockerEngine**, puis installer l'archive qui correspond au processeur (`uname -m` : `x86_64` ou `aarch64`).
2. Démarrer l'application (rien à préparer) et ouvrir `http://<ip-du-nas>:18096`.
3. Saisir l'adresse IP de la caméra : Strix teste les ports et les modèles d'URL de la base ; renseigner l'identifiant et le mot de passe de la caméra si elle en exige.
4. Copier l'URL de flux trouvée dans Frigate, go2rtc, Home Assistant, etc.

Une application Docker n'est pas mise à jour par la plateforme (chapitre 9.6.2) : nouvelle version = désinstallation puis réinstallation. Les données sont conservées sauf si l'utilisateur coche la suppression.

## Données et droits

| Élément | Valeur |
|---|---|
| Utilisateur du conteneur | `65534:65534` |
| Capacités | `cap_drop: ALL`, `no-new-privileges` |
| Données | aucune (base `cameras.db` dans l'image) |
| Réseau | port hôte `18096` vers le port conteneur `4567`, HTTP ; pas de réseau hôte |
| Limites | 1 CPU, 256 Mo |
| Contrôle de santé | `wget` sur `/` |
| Mode | limité : pas de découverte ARP/mDNS ni d'auto-détection de Frigate/go2rtc sur le réseau |
| Absents | `privileged`, `network_mode: host`, `docker.sock`, `cap_add`, fuseau `TZ` |

L'application n'a pas de connexion : toute personne qui atteint le port peut lancer des sondages depuis le NAS vers l'adresse qu'elle saisit, et les identifiants de caméra saisis passent en clair (HTTP) entre le navigateur et le NAS. À réserver au réseau local de confiance ; à arrêter quand on n'en a plus besoin.

## Ce qui a été testé

| Test | Résultat |
|---|---|
| `TOSAppSelfTestingTool -c` sur les deux archives et les deux dossiers | **check passed**, 0 avertissement |
| `docker compose config` sur le Compose rendu | Valide (Compose v5.7.1 ; clé `version` signalée obsolète, conservée car le chapitre 9 exige un Compose 3.8) |
| `x86_64`, Compose rendu | Conteneur `healthy`, UID 65534, `GET /` renvoie 200, la recherche dans la base (`/api/search?q=hikvision`) renvoie la marque Hikvision |
| `aarch64` (**émulation QEMU**) | Conteneur `healthy`, UID 65534, `GET /` renvoie 200 |
| Sondage d'une vraie caméra | **Non testé** (aucune caméra disponible) |
| Installation réelle sur un NAS TOS 7 | **Non faite** : aucun NAS ni VM TOS disponible |

L'outil officiel valide les deux archives sans aucun avertissement (le Compose n'a pas de montage). Le sondage hors mode hôte n'a pas été comparé au mode recommandé par l'amont.

## Liste de contrôle avant soumission (chapitre 16)

| Contrôle | État |
|---|---|
| `config.ini` JSON valide, champs exigés présents, `low_version` = `7.0` | Fait |
| `open_path: true`, `path` en `http://${ip}:18096`, `x-app-meta` présent | Fait |
| Pas de réseau hôte, pas de capacité ajoutée | Fait (au prix du mode limité) |
| `depend` contient `DockerEngine` ; `relation` contient `docker` et `DockerEngine` | Fait |
| 26 langues, `name`/`auth`/`descript` non vides, UTF-8 sans BOM, LF | Fait |
| Icône SVG nommée comme l'identifiant, moins de 50 balises | Fait |
| Image Docker Hub épinglée par empreinte, pas de `latest`, pas de `ghcr.io` | Fait |
| Pas de root, `privileged`, réseau host ni `docker.sock` ; aucun secret dans le Compose | Fait |
| Aucun port système réservé | Fait |
| Dépôt public avec une Release contenant les deux archives | À faire par le propriétaire |
| Identifiant `strix` libre sur le portail développeur | À vérifier par le propriétaire |
| Essai sur un vrai TOS 7 (x86_64 et aarch64) | À faire |

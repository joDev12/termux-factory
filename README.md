# JoIDE Packages

This repository provides the **minimal native runtime packages** and
**bootstrap environment** used by [JoIDE](https://github.com/joDev12/JoIDE)
on Android — natively compiled for the **`com.joide.app`** package identity.

JoIDE is an Android IDE aiming at compiling Android projects directly
on-device (Forge engine + Gradle tooling). This repo is the *terminal
runtime* layer — a minimal Termux-like environment with `bash`, `apt`, and
the essential POSIX utilities, **natively built with `com.joide.app` baked
in**, plus a dedicated APT repository for on-device package installs
(including `openjdk-17`).

> **Pourquoi ce dépôt ?** Le bootstrap publié par
> [`jjoblab/codeide-packages`](https://github.com/jjoblab/codeide-packages)
> est natif `jo.codeide` : 399 des 400 binaires ELF embarquent
> `/data/data/jo.codeide/files/usr` en dur (RUNPATH, `DPKG_ADMINDIR`,
> `Dir::Etc`, shebangs). Sous `com.joide.app`, `apt`/`dpkg` perdent leurs
> chemins et la voie Gradle s'arrête à `pkg update`. Ce dépôt est le canal
> **natif `com.joide.app`** — le seul état où tout fonctionne **sans
> adaptation** : bootstrap, `pkg install openjdk-17`, second stage, tous
> exacts par construction. Fork de codeide-packages (lui-même dérivé de
> termux-packages), avec l'identité, les workflows et les vérifications
> transposés à JoIDE.

---

## Leçons de build — les pièges rencontrés dans codeide-packages

Le bootstrap se compile en **4 à 6 heures** et échouait souvent après des
heures d'attente, forçant à tout recommencer. Les causes racines, toutes
corrigées dans ce dépôt :

### 1. Le build n'était PAS incrémental — un échec = repartir de zéro

Le système termux suit les paquets construits dans
`/data/data/.built-packages/<pkg>`. Un échec au paquet 50/106 laissait 49
paquets construits **sur le runner uniquement** — perdus à la fin du job si
le cache n'est sauvé qu'en cas de succès.

**Correctif** : `actions/cache/restore@v4` **avant** le build +
`actions/cache/save@v4` **`if: always()`** après — le progrès est sauvé
**même en cas d'échec**. Le run suivant restaure l'état partiel et
**reprend au paquet où le précédent s'est arrêté** :

```
Run 1 : paquets 1-50, échec au 51  → cache sauvé (50 paquets)
Run 2 : restaure 50, construit 51-80, échec au 81 → cache sauvé (80)
Run 3 : restaure 80, construit 81-106 → SUCCÈS
```

### 2. Le quota de cache GitHub (10 Go) évinçait... les caches utiles

Deux workflows, chacun mettant en cache `~/.termux-build` + `/data` +
`output` : 14+ Go observés. GitHub évince **les plus vieux d'abord** —
exactement ceux qui contiennent l'état construit dont on a besoin. Cache
évincé = tout retélécharger = échecs SourceForge (voir point 3).

**Correctif** : une étape de purge au début de chaque run garde **1 seul
cache par workflow** (le plus récent), le quota reste sous contrôle. Elle
nécessite `actions: write` sur `GITHUB_TOKEN` (sinon HTTP 403 et les vieux
caches s'accumulent).

### 3. SourceForge renvoie HTTP 403 aux IP des runners GitHub

Les tarballs hébergés SourceForge sont inaccessible en CI (403) — échec
dur après des heures de build, pour un simple téléchargement.

**Correctif** : `scripts/pre-download-sources.sh` pré-télécharge tous les
tarballs SourceForge de la chaîne de dépendances depuis des miroirs fiables
(GitHub releases, MacPorts, Ubuntu archive, Fossies) avec une **stratégie
double User-Agent** (Chrome pour GitHub, Wget pour Fossies), vérifiés
SHA256, **avant** le build. Le build trouve les fichiers en cache et ne
touche plus SourceForge.

### 4. Échec sans timeout explicite

Les jobs de 4-6 h se font tuer prématurément selon le plan du runner.

**Correctif** : `timeout-minutes: 345` explicite sur les jobs de build
(5 h 45 — marge au-dessus des 6 h observées au pire).

### 5. Bits d'exécution perdus (`Permission denied`, exit 126)

Un commit poussé depuis Android/Termux (`core.filemode=false` sur
certaines partitions) trace les `.sh` en mode `100644` :
`./scripts/run-docker.sh: Permission denied`.

**Correctif** : étape défensive `bash fix-permissions.sh --no-commit` en
début de chaque workflow (fonctionne quel que soit `core.filemode`, via
`git update-index --chmod=+x`).

### 6. `pkg` cassé par le shebang, `apt update` par `Dir::Etc` codé en dur

Ce ne sont pas des pièges de CI mais des conséquences de l'identité —
corrigés **à la racine** ici : l'identité native est `com.joide.app`,
chaque chemin codé en dur est exact par construction. Aucun
binary-patching (fragile : alignement des offsets, RUNPATH, checksums
dpkg), aucun workaround runtime.

### Résultat

- Reprise fiable : chaque échec coûte le progrès **depuis le dernier
  paquet**, plus 4-6 h depuis zéro ;
- Sources pré-téléchargées : plus d'échec réseau à mi-chemin ;
- Vérifications CI qui **échouent le build** si l'identité n'est pas
  exacte (zéro `com.termux`, préfixe `com.joide.app`, ELF aarch64).

---

## Quick start on Android (Termux)

Si vous avez reçu l'archive `joide-packages-aarch64.zip` et voulez la
pousser vers votre fork depuis un appareil Android (Termux) :

> ⚠️ **Pourquoi c'est nécessaire** : extraire un `.zip` sur Android ne
> préserve pas le bit d'exécution Unix des `.sh`. `./scripts/run-docker.sh`
> échoue alors avec `Permission denied`. `setup.sh` restaure les bits
> avant commit.

```bash
# 1. Extraire l'archive sur Android (Termux)
unzip /sdcard/Download/joide-packages-aarch64.zip
cd joide-packages

# 2. L'assistant tout-en-un
bash android-push.sh
#   → restaure +x sur tous les .sh
#   → git init, add -A (mode 0755 correct dans l'index), commit
#   → renomme la branche en 'main' si besoin
#   → ajoute le remote

# 3. Pousser vers GitHub
git push -u origin main
```

(Pour le mode manuel, voir `setup.sh` et `fix-permissions.sh` — mêmes
étapes à la main.)

### Ce qu'il faut activer sur GitHub après le push

- **Actions** : Settings → Actions → General → « Allow all actions and
  reusable workflows » ;
- **Pages** (pour le repo APT) : Settings → Pages → Source =
  **GitHub Actions** (le workflow déploie via `peaceiris/actions-gh-pages`).

### Vérifier un bootstrap construit, en local

```bash
./test-bootstrap.sh bootstrap-aarch64.zip
# → taille > 10 Mo, bin/bash + bin/apt + bin/coreutils présents
# → binaires ELF aarch64 uniquement
# → zéro séquence 'com.termux' dans le zip
# → préfixe 'com.joide.app' présent
```

---

## Target architecture

**AArch64 only.** JoIDE ne cible pas `arm`, `x86`, `x86_64`. Une seule
architecture garde le build bootstrap sous ~1 h de CI avec un cache chaud
(vs 4-6 h à froid — d'où l'importance des correctifs de cache ci-dessus).

## Android package

```
com.joide.app
```

All runtime paths use:

```
/data/data/com.joide.app
/data/data/com.joide.app/files
/data/data/com.joide.app/files/usr   (PREFIX)
/data/data/com.joide.app/files/home   (HOME)
```

These are derived from `TERMUX_APP__PACKAGE_NAME="com.joide.app"` in
`scripts/properties.sh`. **No binary-patching, no runtime path rewriting —
every ELF binary is natively built with `com.joide.app` baked in.**

---

## Repository structure

```
.
├── README.md
├── LICENSE.md                 # GPLv3 — inherited from termux-packages
├── CONTRIBUTING.md            # Termux contributing guide (preserved)
├── bootstrap-packages.txt     # Minimal bootstrap package list (read by build-bootstraps.sh)
├── packages.txt               # APT repo installable package list (read by build-packages.yml)
├── repo.json                  # APT repo target config (URL, distribution, component)
├── build-package.sh           # Single-package builder (sourced from properties.sh)
├── build-all.sh               # Full-tree builder (NOT used by CI)
├── clean.sh                   # Cleans ~/.termux-build and built packages
├── setup.sh                   # ★ Restores +x bit on .sh files (run after zip extraction on Android)
├── android-push.sh            # ★ One-shot helper: setup + git init + commit + push for Android
├── test-bootstrap.sh          # Verifies a built bootstrap-aarch64.zip (run on any Linux host)
├── scripts/
│   ├── properties.sh          # Global vars (TERMUX_APP__PACKAGE_NAME=com.joide.app)
│   ├── build-bootstraps.sh    # ★ Bootstrap builder (reads bootstrap-packages.txt)
│   ├── pre-download-sources.sh# ★ Pre-downloads SourceForge tarballs from reliable mirrors
│   ├── run-docker.sh          # Run a command inside ghcr.io/termux/package-builder
│   └── build/                 # 92 termux_*.sh build steps sourced by build-package.sh
├── packages/                  # ~1850 package recipes
├── x11-packages/             # X11 packages (not used)
├── root-packages/             # Root-only packages (not used)
└── disabled-packages/         # Disabled packages
```

---

## What's in the bootstrap

The bootstrap is intentionally **minimal**. See
[`bootstrap-packages.txt`](./bootstrap-packages.txt) for the exact list.

**Direct packages (16):**

| Package | Role |
|---------|------|
| `apt` | Package manager (essential) |
| `bash` | Default login shell |
| `dash` | POSIX `/bin/sh` |
| `coreutils` | `ls`, `cp`, `mv`, `rm`, `cat`, `mkdir`, ... |
| `diffutils` | `diff`, `cmp` |
| `findutils` | `find`, `xargs`, `locate` |
| `grep` | Text search |
| `sed` | Stream editor |
| `tar` | Archive extraction (used by apt) |
| `gzip` | gzip compression |
| `unzip` | zip extraction |
| `libbz2` | bzip2 runtime library (used by tar / apt / unzip) |
| `termux-core` | Core Termux-like runtime |
| `termux-exec` | `execve()` shim for prefix translation |
| `termux-keyring` | GPG keys for apt |
| `termux-tools` | `pkg`, `termux-*` helper scripts |

**Transitive dependencies** (auto-built by `build-package.sh` via
`scripts/buildorder.py`):

`dpkg`, `gpgv`, `libc++`, `libiconv`, `libgnutls`, `libgcrypt`,
`liblzma`, `liblz4`, `zstd`, `xxhash`, `zlib`, `openssl`,
`libandroid-support`, `libandroid-glob`, `libandroid-selinux`,
`libandroid-posix-semaphore`, `pcre2`, `readline`, `ncurses`, `libacl`,
`libcap-ng`, `libsmartcols`, `libgmp`, `libmpfr`, `bzip2`, `xz-utils`,
`curl`, `dialog`, `termux-am`, `termux-am-socket`, `termux-licenses`,
`gawk`, `less`, `procps`, `psmisc`, `util-linux`, ...

---

## GitHub Actions workflows

### `build-bootstrap-aarch64.yml`

Builds `bootstrap-aarch64.zip` from local package sources.

- **Trigger**: `workflow_dispatch` or push of a `bootstrap-*` tag
  (creates a GitHub Release with the SHA256).
- **Architecture**: `aarch64` only.
- **Output**: `bootstrap-aarch64.zip` artifact + Release on tag push.
- **Verifications** (fail the build): zip > 10 MB, `bin/bash` & `bin/apt`
  present, **zero** `com.termux` byte sequence, ELF binaries `aarch64`,
  prefix is `/data/data/com.joide.app/files/usr`.
- **Incremental**: cache restored before / saved `if: always()` after —
  a failed run **resumes** on the next one.

### `build-packages.yml`

Builds .deb for every package in `packages.txt` and publishes the APT
repository on GitHub Pages at
`https://joDev12.github.io/joide-packages/apt/joide-main`.

- **Trigger**: `workflow_dispatch`, `packages-*` tag push, or weekly cron.
- **Architecture**: `aarch64` only.
- **Native build**: no `-I` flag — dependencies built from source to
  ensure 100% `com.joide.app` identity.
- **Packages**: `openjdk-17` (JDK complet — `java` ET `javac`), `git`,
  `python`, `nodejs`, editors, build tools.

---

## Configuring JoIDE to use this repository

Once the bootstrap is installed by JoIDE's `EnvironmentInstaller`, the
APT repository is already configured in
`$PREFIX/etc/apt/sources.list.d/`:

```bash
# Inside a running JoIDE terminal:
apt update
apt install openjdk-17
java -version   # → openjdk version "17.x"
```

For a manual bootstrap install (outside JoIDE), see the latest
[Release](../../releases) for the `bootstrap-aarch64.zip` asset and its
SHA256.

---

## Differences from upstream

| Aspect | termux-packages | codeide-packages | **joide-packages (this repo)** |
|--------|----------------|------------------|--------------------------------|
| Android package name | `com.termux` | `jo.codeide` | **`com.joide.app`** |
| App namespace | `com.termux` | `jo.codeide` | **`com.joide.app`** |
| Data dir | `/data/data/com.termux` | `/data/data/jo.codeide` | **`/data/data/com.joide.app`** |
| Prefix | `/data/data/com.termux/files/usr` | `/data/data/jo.codeide/files/usr` | **`/data/data/com.joide.app/files/usr`** |
| APT repo URL | `packages-cf.termux.dev` | `jjoblab.github.io/codeide-packages/apt/codeide-main` | **`joDev12.github.io/joide-packages/apt/joide-main`** |
| Bootstrap builder | `generate-bootstraps.sh` (downloads .deb) | `build-bootstraps.sh` (native build) | `build-bootstraps.sh` (native build) |
| Default archs | 4 archs | `aarch64` only | `aarch64` only |

The Termux build infrastructure (`build-package.sh`, `buildorder.py`,
Docker image, dependency resolver) is preserved unchanged — only identity,
scope, workflows and CI reliability (caches, timeouts, source mirrors)
have been modified.

---

## Credits & license

This project is based on
[termux/termux-packages](https://github.com/termux/termux-packages) (GPLv3)
via [jjoblab/codeide-packages](https://github.com/jjoblab/codeide-packages).
See [`LICENSE.md`](./LICENSE.md) for the full text. All Termux copyright
notices and contributor credits are preserved — see
[`CONTRIBUTING.md`](./CONTRIBUTING.md) and `git log` for the history.

JoIDE-specific modifications © joDev12 — same license (GPLv3).

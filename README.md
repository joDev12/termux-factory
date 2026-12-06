# termux-factory

**Générateur de bootstrap + dépôt APT natifs pour N'IMPORTE QUEL package name Android.**

Un seul workflow, une seule entrée — `package_name` — et l'usine produit :

- **`bootstrap-aarch64.zip`** : environnement terminal minimal (bash, apt,
  coreutils…), où **chaque binaire ELF embarque nativement
  `/data/data/<package_name>/files/usr`** (RUNPATH, `DPKG_ADMINDIR`,
  `Dir::Etc`, shebangs) — aucun binary-patching, aucun contournement runtime ;
- un **dépôt APT dédié** `<package_name>-<canal>` publié sur GitHub Pages,
  pour installer ensuite `openjdk-17`, `git`, `python`… dans le préfixe de
  l'app.

Fork de [termux/termux-packages](https://github.com/termux/termux-packages)
(via [jjoblab/codeide-packages](https://github.com/jjoblab/codeide-packages)
et [joDev12/joide-packages](https://github.com/joDev12/joide-packages)),
avec l'identité **paramétrable** au lieu d'être codée en dur.

## Usage — générer un bootstrap pour votre app

1. **Forker ce dépôt** (ou l'utiliser depuis votre fork) ;
2. Onglet **Actions** → workflow **Build Bootstrap (aarch64)** →
   **Run workflow** ;
3. Renseigner **`package_name`** : le package name Android de votre app
   (ex. `com.monide.app`) ;
4. Attendre la fin (4-6 h à froid — voir « Fiabilité CI ») : l'artefact
   `bootstrap-aarch64.zip` est publié, et un tag `bootstrap-*` crée une
   Release avec son SHA-256 ;
5. Votre app télécharge l'archive, l'extrait dans
   `<filesDir>/env/usr` (préfixe = `/data/data/<package_name>/files/usr`
   **réel**), et tout fonctionne **sans adaptation** : `apt update`,
   `apt install openjdk-17`, second stage dpkg.

Pour le dépôt APT : workflow **Build APT Repo (aarch64)** → même
`package_name` (+ `repo_name` optionnel, défaut `main`) → le canal
`<package_name>-<canal>` est publié sur
`https://<owner>.github.io/<repo>/apt/<package_name>-<canal>`.

Vérification locale d'un zip produit :

```bash
./test-bootstrap.sh bootstrap-aarch64.zip --package com.monide.app
# → préfixe natif attendu, zéro fuite com.termux, ELF aarch64
```

## Comment la généricité fonctionne

**La seule variable d'identité est `TERMUX_APP__PACKAGE_NAME`**, lue par
`scripts/properties.sh` avec priorité environnement > défaut `com.termux` :

```bash
TERMUX_APP__PACKAGE_NAME="${TERMUX_APP__PACKAGE_NAME:-com.termux}"
```

Tout le reste **en dérive automatiquement** dans properties.sh :

| Variable | Dérivation |
|----------|-----------|
| `TERMUX_APP__DATA_DIR` | `/data/data/$TERMUX_APP__PACKAGE_NAME` |
| `TERMUX__ROOTFS` | `$TERMUX_APP__DATA_DIR/files` |
| `TERMUX__PREFIX` | `$TERMUX__ROOTFS/usr` |
| `TERMUX__HOME` | `$TERMUX__ROOTFS/home` |
| `TERMUX_APP__NAMESPACE` | défaut = package name |
| `TERMUX_REPO_APP__PACKAGE_NAME` | défaut = package name |

Le workflow exporte simplement `TERMUX_APP__PACKAGE_NAME` avant
d'appeler le build dans le conteneur Docker officiel
(`ghcr.io/termux/package-builder`) — properties.sh fait le reste, y compris
la validation (regex de package name Android : segments alphanumériques
séparés par des points, ≤ 128 caractères — `app_package_name`).

Les vérifications post-build sont tout aussi paramétrées : le préfixe
**demandé** doit être présent dans les binaires, et aucune fuite runtime
`/data/data/com.termux` ne doit subsister (sauf si `com.termux` est
précisément l'identité demandée).

### Une identité par canal — ne pas mélanger

Un bootstrap natif `com.app1` ne fonctionne pas sous `com.app2` (les
chemins absolus compilés diffèrent) : c'est le principe même du build
natif. Chaque identité a donc SON bootstrap et SON canal APT — généré par
un run de workflow distinct avec le bon `package_name`.

## Fiabilité CI — leçons intégrées

Le chantier codeide-packages (4-6 h de build, échecs après des heures,
reprises de zéro) a motivé cinq correctifs, tous inclus ici d'origine :

1. **Build incrémental réel** : cache restauré AVANT le build, sauvé
   `if: always()` APRÈS — un échec préserve le progrès, le run suivant
   **reprend au paquet où il s'est arrêté** ;
2. **Quota de cache GitHub (10 Go) maîtrisé** : purge en tête de run
   (1 cache par workflow le plus récent) — sinon GitHub évince les caches
   utiles et tout est à retélécharger ;
3. **SourceForge 403 contourné** : `scripts/pre-download-sources.sh`
   pré-télécharge les tarballs depuis des miroirs fiables (double
   User-Agent, SHA-256 vérifiés) AVANT le build ;
4. **Timeout explicite** : `timeout-minutes: 345` sur les jobs de build
   (5 h 45 — marge sur les 6 h observées au pire) ;
5. **Bits d'exécution défensifs** : `bash fix-permissions.sh --no-commit`
   en tête (commits poussés depuis Termux avec `core.filemode=false`).

Le premier run d'une identité construit tout à froid (4-6 h) ; les
suivants reprennent l'état partiel — un échec coûte le progrès depuis le
dernier paquet, plus la totalité.

### NDK r30 (alignement amont)

L'image Docker officielle embarque le NDK **r30** (upstream est passé de
r29 à r30) : `properties.sh`, `setup-android-sdk.sh`,
`termux_setup_toolchain_30.sh`, son sourçage dans `build-package.sh` et
`ndk-patches/30/` sont tous alignés. C'est la leçon d'une série de 4
échecs CI corrigés en cascade (voir l'historique git du 6 déc. 2026).

## Architecture

```
.
├── bootstrap-packages.txt     # paquets du bootstrap (minimal)
├── packages.txt               # paquets du dépôt APT (dont openjdk-17)
├── build-package.sh           # builder mono-paquet (termux)
├── scripts/
│   ├── properties.sh          # ★ identité paramétrable (env TERMUX_APP__PACKAGE_NAME)
│   ├── build-bootstraps.sh    # builder du bootstrap
│   └── pre-download-sources.sh# ★ miroirs SourceForge
├── .github/workflows/
│   ├── build-bootstrap-aarch64.yml  # ★ input package_name → bootstrap natif
│   └── build-packages.yml           # ★ input package_name → canal APT dédié
└── packages/                  # recettes termux (~1850)
```

## Différences avec amont

| Aspect | termux-packages | codeide-packages | joide-packages | **termux-factory** |
|--------|----------------|------------------|----------------|--------------------|
| Identité | `com.termux` codé | `jo.codeide` codé | `com.joide.app` codé | **paramétrable (input)** |
| Workflow | multi-identités non | non | non | **1 input = 1 identité** |
| Canal APT | termux.dev | codeide-main | joide-main | **<pkg>-<canal> dérivé** |
| Vérifications | — | jo.codeide | com.joide.app | **dynamiques (préfixe demandé)** |
| NDK | r30 | r29→r30* | r30 | **r30** |

\* r30 ajouté pendant le chantier (commits de fiabilisation CI).

## Crédits & licence

Basé sur [termux/termux-packages](https://github.com/termux/termux-packages)
(GPLv3) via
[jjoblab/codeide-packages](https://github.com/jjoblab/codeide-packages) et
[joDev12/joide-packages](https://github.com/joDev12/joide-packages). Voir
[`LICENSE.md`](./LICENSE.md). Les notices de copyright Termux et les crédits
contributeurs sont préservés.

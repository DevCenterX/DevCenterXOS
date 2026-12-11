# Inventario de fuentes upstream

Importación de snapshots de la rama `main` de los repositorios públicos de [Raye-Linux](https://github.com/Raye-Linux), realizada el **10 de diciembre de 2026**.

Todos los directorios se encuentran en `upstream/raye-linux/<repositorio>/`. Se quitaron únicamente las carpetas Git anidadas (`.git/`) para versionar el contenido como un solo árbol en DevCenterXOS. Los hashes identifican exactamente el commit fuente importado.

| Proyecto | Commit upstream | Licencia indicada por el proyecto |
|---|---|---|
| [account](https://github.com/Raye-Linux/account) | `45cdf4ddf1926aeb9cdc14d56144e838a119b123` | GPL-3.0 |
| [apps](https://github.com/Raye-Linux/apps) | `0cf5b2048d01c24ff75e97a3b132f31dbe802b54` | GPL-3.0-or-later |
| [archive](https://github.com/Raye-Linux/archive) | `7b95801b70c2fb189455f085976f80ca073e36b4` | GPL-3.0-or-later; algunos archivos BSD-2-Clause/ISC |
| [bot](https://github.com/Raye-Linux/bot) | `9e0fa2a0c0f290ae1f0c54ef01de941b36ac2bcb` | GPL-3.0 |
| [community](https://github.com/Raye-Linux/community) | `3fc73ae597108d91866c7d48b00dfe5fd51d1cfa` | GPL-3.0 |
| [desktop](https://github.com/Raye-Linux/desktop) | `3654bd68c1da05ca1582295f6c2513bbd5227134` | GPL-2.0 |
| [files](https://github.com/Raye-Linux/files) | `1e694f304b3a4d21d1c86c9c80c31b0ea3e7398d` | GPL-2.0-or-later; licencias adicionales en `LICENSES/` |
| [handbook](https://github.com/Raye-Linux/handbook) | `b30c7967e5cdfece70a30b4fae1d1ea1b0704961` | CC BY-SA 4.0 |
| [installer](https://github.com/Raye-Linux/installer) | `fd2fe7c05d9c6f7469e48590ba41d8c3e8fcc345` | GPL-3.0-or-later; artwork CC BY-SA 4.0 |
| [iso](https://github.com/Raye-Linux/iso) | `be914e3e0ba8f04b4acc64850cdc75a9bc10fdce` | GPL-3.0-or-later |
| [kernel](https://github.com/Raye-Linux/kernel) | `da2139561dffb957375ea41273b10aec784208ad` | GPL-2.0 |
| [settings](https://github.com/Raye-Linux/settings) | `04bf8e2172727ffc1235ced171e8a210870793f6` | GPL-3.0-or-later |
| [store](https://github.com/Raye-Linux/store) | `0bc3939909140a5139703065d62678f3565aa484` | GPL-3.0-or-later |
| [theme](https://github.com/Raye-Linux/theme) | `7bd8a4f260ff58f44d5c7aaaea41c13c2c4b79ce` | GPL-3.0-or-later |
| [update](https://github.com/Raye-Linux/update) | `8a9641d41b4320e4ab21f0ae859bb5dde28177e0` | GPL-3.0-or-later |
| [website](https://github.com/Raye-Linux/website) | `fdd01e0b2165aa1af7ea5eaae15f76e9f8dc6670` | GPL-3.0 |
| [wine](https://github.com/Raye-Linux/wine) | `655789ab47bc48032c307f418f8514ac76006bda` | Código propio GPL-3.0-or-later; parches LGPL-2.1-or-later |

## Elementos oficiales no copiados

- **`Raye-Linux/packages`** es un repositorio APT de paquetes compilados y metadatos (`dists/` y `pool/`), no un repositorio de código fuente. Se omite para no añadir cientos de MB de binarios; los paquetes de Raye se construyen desde las fuentes descritas por el repositorio `iso`.
- **ISO publicada**: la imagen instalable es un artefacto binario de varios GB, no código fuente; no se incluye.
- **Raye Proton**: sus fuentes completas para una versión se publican fuera de GitHub en el directorio oficial [raye-proton](https://dl.rayelinux.com/source/raye-proton/11.14+raye1/). Se deja el enlace en vez de presentar un clon parcial como si fuera completo.
- **`.github` de la organización**: se omite porque no declara una licencia de redistribución y no contiene el código del sistema operativo.

## Dependencias upstream externas

Raye integra o parchea componentes de terceros como Ubuntu, KDE/Plasma, Calamares, Wine y Linux. Los repositorios de Raye contienen las revisiones, parches, configuración y scripts que mantiene Raye; no equivalen a una copia completa de todo el código de esos proyectos externos.

## Avisos legales

Las licencias y avisos se conservan dentro de cada proyecto importado, incluidos `LICENSE`, `COPYING`, `LICENSES/` y `debian/copyright` cuando existen. No se debe asumir que todos los directorios tienen una licencia común. Consulta los avisos de cada componente antes de redistribuir modificaciones.

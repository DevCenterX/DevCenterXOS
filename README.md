# DevCenterXOS

Base de trabajo para desarrollar una distribución Linux propia de DevCenterX, tomando como referencia técnica los proyectos públicos de Raye Linux.

## Fuentes incluidas

Los proyectos publicados por Raye Linux se encuentran bajo [`upstream/raye-linux/`](upstream/raye-linux/). Se importan 17 repositorios de fuentes, herramientas y documentación, cada uno en su propio directorio. Se conservan las licencias, avisos de copyright, documentación y estructura originales.

Consulta [SOURCES.md](SOURCES.md) para ver los repositorios oficiales, los commits exactos importados, las licencias y las exclusiones.

## Construcción de la ISO

El punto de entrada de construcción de Raye está en:

`upstream/raye-linux/iso/build.sh`

El proceso oficial necesita un entorno Debian/Ubuntu, dependencias de desarrollo, permisos y montajes reales. Esta importación solo prepara las fuentes: **no instala ni modifica el sistema operativo del equipo anfitrión**, y todavía no constituye una ISO de DevCenterXOS.

## Atribución y estado

Este repositorio es una recopilación de fuentes upstream para estudio y desarrollo. No es una publicación oficial de Raye Linux ni implica afiliación, patrocinio o aprobación de sus autores. Los créditos, marcas y licencias originales permanecen con sus respectivos titulares.

Raye Linux se basa en Ubuntu. Raye publica sus propios paquetes, parches y herramientas, pero algunos componentes se construyen sobre proyectos externos como Ubuntu, KDE/Plasma, Calamares, Wine y Linux. Esta recopilación no duplica íntegramente todos esos proyectos externos.

No se ha aplicado una licencia global nueva a todos los directorios importados. Revisa las licencias que acompañan a cada componente antes de modificarlo o redistribuirlo.

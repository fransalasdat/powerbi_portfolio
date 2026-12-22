# Guía de lectura y apertura de los proyectos

## Elegir el nivel de revisión

| Objetivo | Material |
| --- | --- |
| Comprender el problema y la solución | README del caso |
| Revisar el aspecto del informe | Capturas y publicación Power BI enlazada |
| Leer una explicación documental | PDF disponible en los tres primeros casos |
| Inspeccionar la implementación | Proyecto PBIP/TMDL en La Liga, rendimiento deportivo y Selección Femenina |

Las publicaciones Power BI son enlaces originales y su disponibilidad depende del servicio. Las capturas permiten revisar el diseño aunque esa publicación no esté disponible.

## Abrir un proyecto PBIP

1. Descargar o clonar el repositorio completo.
2. Entrar en la carpeta del caso y luego en `Proyecto_pbip`.
3. Mantener juntos el archivo `.pbip` y sus carpetas `*.Report` y `*.SemanticModel`.
4. Abrir el `.pbip` con una versión de Power BI Desktop compatible con el formato del proyecto.
5. Antes de actualizar, revisar las consultas, rutas, parámetros y permisos de sus fuentes.

El PBIP actúa como entrada del proyecto; el archivo aislado no contiene todas las definiciones. Las carpetas del modelo conservan TMDL con tablas, relaciones y medidas. Los recursos gráficos de los informes permanecen en sus carpetas originales.

## Datos y portabilidad

Los proyectos representan trabajos existentes y pueden depender de archivos, API o fuentes disponibles en el entorno original. No se afirma que una descarga permita actualizar los datos sin configuración adicional.

Las cachés locales del modelo no se distribuyen en la versión actual. Abrir o actualizar el modelo en otro equipo puede requerir recuperar acceso a las fuentes y volver a cargar datos. Las capturas y PDFs documentan la presentación que sí está incluida.

Las cantidades, fechas y temporadas pertenecen al alcance de cada entrega. No representan un seguimiento automático de la temporada actual.

## Archivos versionados y locales

Se versionan los proyectos PBIP, las definiciones TMDL, los recursos necesarios de los informes, los documentos explicativos y las capturas de presentación.

Se excluyen del seguimiento:

- `.pbi/cache.abf`, `.pbi/localSettings.json` y `.pbi/unappliedChanges.json`.
- Archivos temporales, logs, entornos Python y configuración local de editores.
- Archivos `.env` y material de credenciales.

No se excluye por completo la carpeta `.pbi`: algunos archivos compartibles del proyecto pueden conservarse. El historial Git mantiene las versiones anteriores; esta limpieza afecta el contenido actual sin reescribirlo.

## Cambios de organización

Las seis capturas originales se conservan sin alterar su contenido y ahora se ubican en `docs/images/` con nombres descriptivos. Los modelos, medidas, relaciones y recursos internos de los informes no se modificaron.

Se retiraron nueve cachés/configuraciones locales de Power BI y un archivo de 1 byte con extensión PDF. El caso de Selección Argentina Femenina conserva sus capturas, publicación enlazada y proyecto PBIP.

# [1.1.0-dev.1](https://github.com/Melendo/ClimbIt/compare/v1.0.1...v1.1.0-dev.1) (2026-12-01)


### Bug Fixes

* actualizada firma de la aplicación ([eba6af1](https://github.com/Melendo/ClimbIt/commit/eba6af17865f974e6f632e31eeb06d221a00eceb))
* Actualizar pista y rocódromo pueden dejar campos null ([#173](https://github.com/Melendo/ClimbIt/issues/173)) ([8969111](https://github.com/Melendo/ClimbIt/commit/8969111000e510797f6197549ba87c57bcc46fa8))
* apliado ancho de banda ([dd6448c](https://github.com/Melendo/ClimbIt/commit/dd6448c8a643a2a8fa324698bee3402c8f44eb8b))
* arreglada inyecciónpara jwt ([38ffcbf](https://github.com/Melendo/ClimbIt/commit/38ffcbf3ea363026e2bc1d949e82c832602bfad8))
* arreglada linea vertical en la vista inforuta ([10e703d](https://github.com/Melendo/ClimbIt/commit/10e703da54cc1049b89dfe844909429a0f59038b))
* arreglado bug de mapa dinámico fallando en ios y añadido celeste a color de presas ([1404fdc](https://github.com/Melendo/ClimbIt/commit/1404fdc1bdbbf38dd221cd0e587f60a8e5c272fb))
* arreglado bug del viewheight ([c41d95e](https://github.com/Melendo/ClimbIt/commit/c41d95e49a7eb68c440ad9c16ac4dc820fbbca81))
* arreglado bug que impedía la redirección a las rutas ([#193](https://github.com/Melendo/ClimbIt/issues/193)) ([0658b43](https://github.com/Melendo/ClimbIt/commit/0658b4398d708b96b0629e00f1855db8f4aabb7a))
* Arreglado desbordamiento de vista infoRuta ([9cd0c63](https://github.com/Melendo/ClimbIt/commit/9cd0c63891242d4b1249957761b904d885a7dfca))
* arreglado error formulario crear/modificar Ruta (añadido campo de colorPresa) ([85e2af2](https://github.com/Melendo/ClimbIt/commit/85e2af26406d45ea3cbac2905be56ad9df5ebff8))
* arrelgladas los siguientes bugs: ([#194](https://github.com/Melendo/ClimbIt/issues/194)) ([8d1b6fc](https://github.com/Melendo/ClimbIt/commit/8d1b6fc0a9400eac58e9b7dc785967226df99e3e))
* audit de dependencias ([88b04c5](https://github.com/Melendo/ClimbIt/commit/88b04c558b22c5c9e9f9237d5877020ea8e9642b))
* **backend:** simplificar CMD del Dockerfile y mover espera y migraciones a docker-compose ([7b68596](https://github.com/Melendo/ClimbIt/commit/7b6859672258d507535b9db42e64b15f28cbf090))
* cambiado color primary a naranja y arreglado display de filtros de dificultad por colores ([#196](https://github.com/Melendo/ClimbIt/issues/196)) ([3f1588b](https://github.com/Melendo/ClimbIt/commit/3f1588b41a130638e7dfe693abe85c30ba3d6793))
* eliminada redirección de mapaRocodromo ([e235f53](https://github.com/Melendo/ClimbIt/commit/e235f537dba92bddf68296bd939d35161a082bab))
* eliminadas vistas de crearRocodromo y crearZona y ejecutado npm run format ([a3df2df](https://github.com/Melendo/ClimbIt/commit/a3df2df4bc7b08150b58a7e7bd1dda3bb3610851))
* eliminado contraer y expandir y cerrado corchete que daba error ([f3fd2f7](https://github.com/Melendo/ClimbIt/commit/f3fd2f74e5385c399b73d1eafe923a95024be6fb))
* modificación en contenedores y pipeline para la creación de un volumen persistente /uploads ([b3033d5](https://github.com/Melendo/ClimbIt/commit/b3033d5a10e91416213621a12b55246eefcb55ae))
* prevenir la actualización del dynamic viewport height (dvh) cuando se despliega el teclado del movil para evitar el desplazamiento de la navbar ([#255](https://github.com/Melendo/ClimbIt/issues/255)) ([f866537](https://github.com/Melendo/ClimbIt/commit/f866537f9ea8a1fb9a1da62d7da00550a7b80c8f))
* **UploadImages:** Redefinidos tamaños máximos de subida de archivos ([#179](https://github.com/Melendo/ClimbIt/issues/179)) ([af93ca1](https://github.com/Melendo/ClimbIt/commit/af93ca1e51c82f0bf907903fc4cc2f0b0150cbe9))


### Features

* actualizado changelog ([d4545a8](https://github.com/Melendo/ClimbIt/commit/d4545a873cce3b2da99430166b2c666e6d9ec07e))
* actualizado changelog, cambiado color primary de la app y subido nuevo placeholder de ruta ([42ed1eb](https://github.com/Melendo/ClimbIt/commit/42ed1eb8b166f3de7a940a1be766aca2c2ebb89e))
* **AmpliarImagenRuta:** Añadido botón para ampliar la imagen de una ruta y recolocados botones de edición ([#229](https://github.com/Melendo/ClimbIt/issues/229)) ([43f7903](https://github.com/Melendo/ClimbIt/commit/43f79037257632e462a7d865ca45d0bc88cb7ae4))
* añadido boxshaow a las tarjetas de los rocódromos ([#195](https://github.com/Melendo/ClimbIt/issues/195)) ([8f8910e](https://github.com/Melendo/ClimbIt/commit/8f8910eb5cd0ff2182f70c44b465eb5b6163bdf7))
* implementación de sistema de filtrado de vías y bloques, con guardado en localstorage para la persistentcia de filtros ([#161](https://github.com/Melendo/ClimbIt/issues/161)) ([76e43bb](https://github.com/Melendo/ClimbIt/commit/76e43bb92eb05d1431557173761fda69cdf498a7))
* implementada animación de zoom de rutas ([#197](https://github.com/Melendo/ClimbIt/issues/197)) ([4ce59fa](https://github.com/Melendo/ClimbIt/commit/4ce59fa6d80ac3629c47b0fdc37bd0dc14f3cc16))
* implementado barra de progreso en la vista de la zona del rocódromo basado en los filtros activos e implementado boton de estadísticas sin redirección. ([d10abc8](https://github.com/Melendo/ClimbIt/commit/d10abc89bd08d7fbae38f6983e55486722246314))
* Implementado modo offline para pwa básico. Creado banner para indicar que no hay conexión y error informativo. ([#155](https://github.com/Melendo/ClimbIt/issues/155)) ([1797eeb](https://github.com/Melendo/ClimbIt/commit/1797eeb8fe221677a53a24adcbf6f02d01836fd5))
* implementado sistema de valoración mediante componente en la vista #infoRuta ([e4d9630](https://github.com/Melendo/ClimbIt/commit/e4d96306f2babbb83285dc70e41f5ace400dd5c9)), closes [#infoRuta](https://github.com/Melendo/ClimbIt/issues/infoRuta)
* modificaciones para lanzar ClimbIt en la playStore ([e3eb974](https://github.com/Melendo/ClimbIt/commit/e3eb97447bd4f2595e36152d7db9e647e518d6be))
* Rediseño vista ruta ([5fe817d](https://github.com/Melendo/ClimbIt/commit/5fe817dffa79f5554af21c85c0b8a9fec2333a1d))
* refactor infoRuta ([250a224](https://github.com/Melendo/ClimbIt/commit/250a224ce130602931b4e9be464193018506477e))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-05-02

### Añadido

#### Política de Privacidad
- Se ha añadido una nueva sección de Política de Privacidad para informar a los usuarios accesible desde el menú desplegable de su perfil.

#### Rutas
- Añadido color Azul Celeste a la paleta de colores de selección de color de presas de una ruta.

### Modificado

#### Funcionalidad Social
- **Social**: Mejorada la interfaz del leaderboard social para mostrar mejor las tarjetas de cada amigo y sus estadísticas.

### Arreglado

#### Funcionalidades Escalador
- **Social**: Corregido error que impedía la actualización de la lista de amigos y de solicitudes de amistad.

#### Funcionalidades de Gestor de Rocódromo
- **Mapa dinámico**: Arreglado fallo que impedia desde IOS seleccionar los puntos del mapa sobre donde se quería crear o modificar una ruta.

## [Unreleased]

## [1.0.0] - 2026-04-28

### Añadido

#### Funcionalidades Sociales
- **Gestión de Amigos**: Implementada la posibilidad de buscar, añadir y eliminar amigos para conectar con otros escaladores.
- **Perfiles Públicos**: Visualización detallada de los perfiles de amigos para consultar sus logros y estadísticas.
- **Leaderboard**: Sistema de clasificación social entre amigos basado en el número de rutas completadas y días de actividad mensual.

#### Funcionalidades Usuario
- **Onboarding**: Añadido un tutorial interactivo tras el registro para guiar a los nuevos usuarios en sus primeros pasos.
- **Rutas**: Implementada la funcionalidad de visualizar fotos de ruta a pantalla completa.

### Modificado

#### Funcionalidades Usuario
- **Rutas**: Refactorización integral de la vista de información de las rutas para mejorar la disposición de los datos y el rendimiento visual.

- **Registro**: Mejorado el proceso de registro del escalador con una validación en tiempo real de correo y apodo. Mejorada seguridad de contraseña.

#### Infraestructura
- **Offline First**: Reestructurada la arquitectura de la aplicación para soportar una estrategia *offline first*, garantizando una experiencia fluida incluso sin conexión a internet en el rocódromo.

### Arreglado

#### Funcionalidades Usuario
- **Perfil**: Corregidos errores críticos que afectaban a la actualización y guardado de la imagen de perfil.

## [0.2.2] - 2026-04-23

### Arreglado

#### Funcionalidades Usuario
- **Rutas**:
  - Impedida la creación de rutas activas en coordenadas ya ocupadas dentro de una misma zona.
  - Corregida la navegación tras eliminar una ruta para volver al mapa de su zona.
- **Zonas**:
  - Corregida la carga de imágenes de rutas para evitar fallos visuales durante el cambio de zona.
  - Corregido el cierre del modal de imagen ampliada para evitar bloqueos de navegación en móvil.

### Modificado

#### Funcionalidades Usuario
- **Rutas**:
  - Añadidos controles para seleccionar foto desde Cámara o Galería en crear y modificar ruta.
- **Perfil**:
  - Reordenada la sección de estadísticas para priorizar la actividad mensual y ajustados umbrales del mapa de calor.
- **Interfaz**:
  - Actualizado el color primario de la aplicación.
- **Experiencia móvil**:
  - Optimizada la carga diferida de imágenes de rutas en tarjetas de zona.
  - Mejorada la estrategia de caché PWA para imágenes de rutas y respuestas de la API.

## [0.2.1] - 2026-04-20

### Arreglado

#### Funcionalidades Usuario
- **Rutas**:
  - Arreglado el hitbox de las rutas en los mapas de zona

### Modificado

#### Funcionalidades Usuario
- **Rocódromos**:
  - Modificada la vista de la información de rocódromo
- **Rutas**:
  - Redistribución de los formularios de creación y modificación de ruta
- **Autenticación**:
  - Cambiado el tiempo de sesión a 12h

### Seguridad

- Mejoras de seguridad

## [0.2.0] - 2026-04-16

### Añadido

#### Funcionalidades Usuario

- **Autenticación**:
  - Registro e inicio de sesión mas fluido
- **Perfil**:
  - Edición de apodo.
  - Edición de descripción.
  - Cambio de foto de perfil desde una galería disponible.
  - Visualización ampliada del perfil con estadísticas.
- **Rocódromos**:
  - Actualizadas tarjetas de rocódromos
  - Visualización de información de un rocódromo.
  - Subida y actualización de información del rocódromo.
  - Consulta de zonas y escalas de dificultad.
  - Visualización de estadísticas del escalador por rocódromo.
- **Zonas**:
  - Visualización del mapa dinámico de cada zona.
  - Mejora de la interfaz en las zonas
  - Filtrado de rutas en base a tipo y dificultad
- **Rutas**:
  - Visualización de información de una ruta.
  - Valoración de rutas.
  - Creación de rutas
  - Edición de datos de ruta.
  - Borrado lógico de rutas.
- **Estadísticas**:
  - Resumen global de actividad del escalador.
  - Distribución por tipos de ruta.
  - Actividad mensual.
  - Dificultad máxima por rocódromo.
  - Estadísticas públicas por apodo.
- **Experiencia móvil**:
  - Aplicación instalable como PWA.
  - Soporte visual adaptado a móvil.
  - Modo de lectura sin conexión.

## [0.1.0] - 2026-02-16

### Añadido

#### Funcionalidades Usuario

- **Autenticación**:
  - Inicio de sesión (correo/contraseña)
  - Registro de nuevos usuarios
  - Cierre de sesión
- **Perfil**:
  - Visualización de información básica (nombre y correo).
- **Rocódromos**:
  - Buscador global de rocódromos.
  - Suscripción y desuscripción.
  - Listado de "Mis Rocódromos" para acceso rápido.
  - Navegación por zonas de los rocódromos.
- **Rutas**:
  - Listado de rutas por zona con información visual.
  - Detalle individual de la ruta.
  - Actualización de estado (flash, completado y proyecto).

#### Infraestructura y DevOps

- **Despliegue Continuo (CD)**: Pipeline automatizado con GitHub Actions.
- **Integración Continua (CI)**: Workflow de testing automatizado con Jest y PostgreSQL en Pull Requests (`ClimbIt-CI`).
- **Entornos Aislados**: Configuración Multi-entorno (Desarrollo: `dev.climbit.es` / Producción: `app.climbit.es`).
- **Contenedores**: Orquestación completa con Docker y Docker Compose (PostgreSQL, Node.js Backend, Frontend).
- **Proxy**: Cloudflare Tunnel para gestión de DNS segura y acceso remoto.

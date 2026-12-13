# SERIAL — Plan técnico de expansión

**Estado:** implementación parcial en la rama `codex/serial-expansion-camera-2026-12-13`; todavía no es la versión definitiva ni está integrada en `main`.
**Alcance solicitado:** cinco mundos de diez pisos (nueve pisos normales y un jefe por mundo), con dificultad creciente, enemigos y jefes originales, presentación visual propia y conservación de las mecánicas aprobadas.
**Roles de trabajo:** Claude Sonnet define y valida la arquitectura/diseño; ChatGPT Codex ejecuta, integra y verifica siguiendo esta especificación y las decisiones aprobadas.

## 1. Hallazgos del análisis

### Archivos existentes

| Archivo | Función observada |
|---|---|
| `game/index.html` | Juego completo: interfaz, CSS, canvas de 480×312, arte pixelado generado por código, audio Web Audio, datos, estado, mapa de salas, colisiones, jugador, objetos, enemigos, jefes, dibujo y menús. Está dentro de una IIFE y el juego actualiza con paso fijo de 60 Hz. |
| `main.js` | Crea la ventana Electron, desactiva el menú y carga `game/index.html`. Context isolation está activo y Node integration desactivado. |
| `package.json` | Electron 33 y electron-builder 25; `npm start` y `npm run dist`; empaquetado Windows NSIS/portable, macOS DMG y Linux AppImage. No hay dependencias de juego adicionales ni script de pruebas. |
| `LEEME.md` | Describe instalación y ejecución del juego Electron. |
| `README.md` | Solo contiene el título `Serial`. |

No se encontraron carpetas de assets ni pruebas automatizadas en el árbol inspeccionado. Los gráficos observados se dibujan en canvas con primitivas y sprites generados en código. El proyecto no tiene todavía una separación formal entre datos, lógica y renderizado.

### Sistemas reutilizables observados en el archivo de trabajo local

- Grafo procedural de salas conectado, puertas, layouts y salas de inicio, combate, salida, tesoro, jefe/guardián, tienda, sacrificio, diablo y ángel.
- Funciones de progresión por piso y etapa (`stageAt`, `floorInStage`), presupuesto de amenaza y escalado de vida.
- Selección de enemigos por pools de etapa, creación de enemigos con estadísticas, élites y un actualizador de IA.
- Un controlador de jefe con estado/fase y ataques telegráficos, reutilizado por los jefes actuales.
- Inventario, estadísticas y objetos, sinergias, economía/recursos, guardado de récord y preferencias en `localStorage`.
- Canvas, temporizador fijo, efectos, sonido, menús, pausa, remapeo de controles y gancho de depuración `window.__serial`.

Estos sistemas se deben extender mediante cambios pequeños y comprobables. No reconstruir el juego ni reemplazar el bucle, controles, colisiones, guardado o generación de salas.

### Estado de las ramas y del trabajo

La rama `main` conserva la versión base de cuatro etapas por dos pisos. La rama de expansión remota ya contiene una primera integración con cinco etapas de diez pisos, arte procedural por mundo, zoom de cámara y transiciones de mundo. El árbol local de trabajo mantiene el HTML completo con cambios pendientes de sincronizar a esa rama; no se debe publicar directamente en `main` ni reemplazarlo con la base antigua.

Este plan toma como **objetivo aprobado: 5 × 10 = 50 pisos**. Se conserva la base local y la publicación se hace únicamente en la rama de expansión para revisión. Los cambios visuales/cámara no deben cambiar controles, movimiento ni colisiones. Las tareas restantes de este documento describen el trabajo necesario antes de llamar al juego completo.

## 2. Objetivos y límites

### Objetivos

1. Mantener el código actual ejecutable mientras se incorpora contenido de forma incremental.
2. Tener una definición verificable de cada uno de los 50 pisos, sus encuentros, salas, tema y jefe de etapa.
3. Hacer que los pisos 1–9 de cada mundo progresen en presión, mezcla de amenazas y patrones; el piso 10 es el jefe de mundo.
4. Dar a cada mundo identidad legible y propia. Los nuevos enemigos deben diferenciarse por silueta, animación, telegraph y comportamiento, no solo por color.
5. Hacer que el jefe final sea un combate aprendido, con señales claras, ventanas de respuesta y varias fases; la dificultad no debe depender solo de inflar la vida o el daño.
6. Mantener Windows/Electron, buen rendimiento y compatibilidad con preferencias y récords guardados.

### No cambiar sin aprobación explícita

Controles y movimiento; reglas fundamentales de disparo y daño; colisiones; sistema de corazones/protección; comportamiento de objetos ya existentes; formato/progresión objetivo; pausa y menús; guardado previo; empaquetado Windows. Si el diseño aprobado requiere una excepción, Claude debe describirla en la tarea y esperar aprobación antes de Codex la ejecute.

## 3. Diseño técnico propuesto

### 3.1 Arquitectura incremental

La primera entrega conserva `game/index.html` como punto de entrada y el bucle fijo actual. No hacer una reescritura modular total antes de disponer de cobertura de regresión. Primero introducir límites claros y esquemas de datos; después extraer únicamente los datos puros que convenga probar.

Propuesta de archivos nuevos, sujetos a confirmar el formato con Claude:

```text
game/
  index.html                    # punto de entrada existente; conservar
  data/
    campaign.js                 # definición de cinco etapas y 50 pisos
    enemies.js                  # catálogo de arquetipos y parámetros
    bosses.js                   # configuración de jefes y fases
    items.js                    # solo contenido nuevo aprobado; conservar reglas existentes
  assets/                       # opcional; solo cuando haya arte original terminado
    worlds/<id>/                # spritesheets y recursos de ese mundo
  tests/                        # pruebas automatizadas del modelo puro
```

`campaign.js`, `enemies.js` y `bosses.js` podrían exponerse como scripts clásicos locales que asignan datos validados a un espacio `window.SERIAL_DATA`, y cargarse en orden desde `index.html`. Esto respeta el punto de entrada `file://`, `nodeIntegration:false` y el empaquetado `game/**/*`; no agregar dependencias. Si la investigación confirma que los módulos ES son más convenientes para la versión de Electron, documentar el cambio y verificar el empaquetado antes de adoptarlo. Evitar `fetch()` de JSON local como dependencia de carga sin probarlo en Electron con `file://`.

Mantener, en la primera fase, las funciones actuales como adaptadores: `buildFloor()` consulta el piso de campaña; `enemyForLevel()` elige IDs elegibles; `makeEnemy()` inicializa desde definición; `updateEnemy()` enruta a IA existente o a un nuevo comportamiento; `boss()` ejecuta la definición del jefe correspondiente. Extraer lógica solo cuando las pruebas puedan proteger la equivalencia.

### 3.2 Modelo de campaña y 50 pisos

Definir cinco registros de mundo, cada uno con ID estable, nombre, tema visual, pool de enemigos, mecánicas ambientales, salas especiales permitidas, jefe y pisos 1–10. Cada piso declara como mínimo: número global/local, intensidad objetivo, etiquetas de encuentro, enemigos elegibles y bloqueos, cantidad/presupuesto de amenazas, regla de salas especiales y evento/telegraph distintivo. El piso 10 declara su jefe. No codificar 50 niveles como condicionales dispersos ni depender de nombres de display para lógica.

Validaciones de datos obligatorias: cinco IDs de mundo únicos; diez pisos por mundo; globales 1–50 sin huecos; un jefe final por mundo; IDs referenciados existentes; el boss floor no se genera como piso regular; y las salas obligatorias siguen siendo alcanzables en el grafo. La transición de mundo ocurre tras vencer el piso 10 y usar la salida existente, sin saltarse el resumen/descanso actual que se apruebe.

La dificultad aumenta en varias dimensiones graduales: presupuesto/cantidad de amenazas, composición de roles, frecuencia limitada de élites, vida/resistencia moderada, combinaciones de patrones y presión ambiental. Usar curvas acotadas y medirlas; nunca hacer que la velocidad/proyectiles o el daño escalen sin límite. En cada mundo: pisos 1–2 presentan amenazas y señales; 3–4 añaden una nueva función; 5–6 mezclan funciones con contrajuego; 7–8 prueban combinaciones; 9 es el reto previo al jefe; 10 es encuentro dedicado. Guardianes intermedios existentes deben seguir apareciendo conforme a una tabla explícita y no duplicar al jefe final.

**Curva de prueba:** comparar tiempo de limpieza, daño recibido y muertes en pisos 1, 5, 9 y 10, y verificar monotonicidad de presupuesto, no necesariamente de cada métrica aleatoria individual. El piso 1 debe permitir aprender y el 9 debe exigir reconocer amenazas; no hacer el 1 punitivo ni el 9 una pared injusta.

### 3.3 Enemigos

Representar cada arquetipo con `id`, mundo, rol, piso de desbloqueo, estadísticas base acotadas, `aiId`, ataques, telegraphs, silueta/animación y efectos. Los comportamientos permanecen en lógica, no como código arbitrario en el objeto de datos. Cada ataque tiene aviso visual/sonoro, zona de riesgo, tiempo de reacción y recuperación. Un enemigo por etapa debe tener función distinta y un patrón que enseñe al jugador cómo responder.

Catálogo inicial propuesto para que Claude lo convierta en diseño final (nombres y mecánicas sujetos a su aprobación; no son implementación):

| Mundo | Arquetipos sugeridos (función distinta) |
|---|---|
| SERIAL actual | Saltador que carga tras avisar; ojo que mantiene distancia y dispara; excavador que reaparece con marca visible; guardián lento con disparo de cobertura; enemigo que se divide al morir. Conservar los tipos ya presentes y completar huecos en vez de duplicarlos. |
| Circo | Malabarista que deja proyectiles temporizados; acróbata con salto anunciado; marioneta que cambia de dirección al recibir daño; bestia que embiste carriles; ilusionista que crea señuelos distinguibles. |
| Cielo | Querubín que marca una zona de caída; cantor que fortalece aliados con aura interrumpible; centinela que rota un escudo; peregrino que deja una ruta peligrosa; custodio lento que alterna anillos con huecos seguros. |
| Robots | Dron que anuncia láser; torreta fija que rota antes de disparar; ensamblador que crea unidades con límite; cargador que necesita enfriamiento tras embestir; unidad de soporte que conecta máquinas con un haz visible. |
| Atrio final | Acólito que marca un sello; campanario con onda expansiva telegrafiada; sombra que replica una acción con retraso; guardián que divide el espacio en zonas seguras; heraldo que altera su patrón al perder vida. |

La lista no implica cambiar los controles ni crear un sistema nuevo de estados. Reusar `updateEnemy` con una tabla de despacho por `aiId`; mantener compatibilidad temporal con los IDs ya guardados o expuestos por `window.__serial`. En cada encuentro limitar número total de enemigos, proyectiles y entidades invocadas para evitar crecimiento descontrolado.

### 3.4 Jefes

Configurar un jefe original por mundo, no una etiqueta distinta sobre el mismo ataque. El sistema existente de aparición/arena/vida/banners y actualización es la base; añadir definición de fases, ataques, animación y transiciones, conservando colisiones, daño, invulnerabilidad existente y recompensa. Cada fase debe tener: condición de entrada inequívoca, animación breve sin daño injusto, conjunto de ataques telegráficos, ventanas de castigo, límites de proyectiles y condición de salida.

Direcciones para diseño de Claude: mundo 1, jefe que represente el antagonista/numeración ya aprobado; Circo, maestro de pista que altera ritmo y arena sin ocultar peligros; Cielo, guardián celestial de ataques verticales y barreras con huecos; Robots, máquina modular con componentes/armas cuya secuencia sea legible; final, **Jesús demoníaco** como figura espiritual original, imponente y corrompida. Evitar copiar personajes, sprites, música o ataques protegidos de otros juegos.

El jefe final debe usar varias fases con señales consistentes: presentación; duelo de patrones base; cambio de forma/arena y patrón mixto; fase final de alta presión pero con descansos y ventanas seguras. Separar visualmente ataques letales de decoraciones. No asumir que todas las builds tienen una habilidad específica; comprobar la pelea con builds débiles, promedio y completas. “Extremadamente difícil” significa exigir aprendizaje y precisión, no daño inevitable, invulnerabilidad prolongada ni resistencia excesiva. El plan exacto de ataques/valores se congela con Claude antes de implementarlo.

### 3.5 Salas, objetos y balance

Preservar las salas actuales y su grafo. Definir pesos y restricciones de aparición por etapa/piso como datos; no permitir que una sala sustituya la sala de jefe/salida ni bloquee rutas. Mantener los marcos de salas especiales existentes como capa estética. Las salas Diablo/Ángel y el precio por corazones requieren pruebas específicas de costo mínimo/máximo, corazones protegidos, muerte por compra y persistencia del pacto. No añadir ítems genéricos ni copiar objetos de Isaac; cada nuevo objeto debe especificar efecto, rareza, costo, límite de acumulación, interacción con sinergias y caso límite. Acordar primero un presupuesto de poder para que los primeros pisos no rompan la curva.

### 3.6 Transiciones y arte

La transición entre mundos es presentación, no cambia el flujo de combate: al completar el jefe, iniciar una animación corta con paleta/silueta/partículas del mundo entrante, nombre del mundo y fundido; congelar entradas de gameplay durante la animación y limpiar estados de teclas al terminar. Debe poder finalizar aunque se pierda foco y no bloquear el hilo.

Fase inicial: mejorar el arte procedural existente con siluetas, capas de suelo/pared, sombras, efectos y animaciones por estado. Cuando existan sprites originales aprobados, incorporarlos como atlas local con metadatos y caché. No cargar ni escalar imágenes cada frame; no descargar recursos en ejecución; empaquetar todo bajo `game/**/*`. Mantener resolución lógica 480×312 y escalado pixelado mientras no haya decisión aprobada de cambiarla. Usar animación de jefe, aparición/muerte y efectos visuales sin modificar daño, hitboxes o tiempos de invulnerabilidad.

## 4. Fases de implementación

Cada fase se trabaja en una rama/PR pequeña, con una única tarea activa que declare los archivos/secciones que tocará. Claude revisa y aprueba diseño antes de iniciar cambios con efecto sobre balance o contenido. Codex registra resultado y pruebas. No hacer commits/push sin la autorización operativa correspondiente.

| Fase | Trabajo y archivos previstos | Dependencias y criterio de salida |
|---|---|---|
| 0. Congelar fuente de verdad | Sin cambios de juego. Revisar la diferencia local/remota y acordar 5×10. Registrar copia/commit de los cambios locales existentes. Actualizar documentación del estado real. | Bloquea toda integración. No sobrescribir `game/index.html`; confirmar rama y base con el dueño. |
| 1. Red de seguridad | Crear pruebas de datos/modelo y pruebas de humo; añadir solo el arnés necesario (`package.json`, `game/tests/`). Registrar casos de regresión del juego actual. | Debe poder ejecutar una prueba y empaquetar el juego sin cambiar resultados jugables. Sin dependencias nuevas si Node integrado alcanza. |
| 2. Datos de campaña | Crear esquema y validador, luego `game/data/campaign.js`; adaptar `buildFloor`, `stageAt`, `floorInStage`, `nextFloor` dentro de `game/index.html`. | Validar 50 pisos, grafo conectado, salas/jefe y guardado. Mantener la generación actual como adaptador. |
| 3. Curva y encuentros | Formalizar presupuesto/curvas y composición por piso; ajustar selección/spawn de enemigos y élites en `game/index.html` y `game/data/campaign.js`. | Pruebas comparativas de curva; conservar primer mundo y evitar inflar dificultad sin telegraph. |
| 4. Enemigos por mundo | `game/data/enemies.js`, despacho de IA y dibujo en `game/index.html`; assets opcionales en `game/assets/worlds/<id>/`. Integrar un mundo por PR, empezando por mundo 1. | Cada enemigo debe tener prueba de inicialización, patrón, colisión, muerte y límite de invocación. |
| 5. Jefes | `game/data/bosses.js` y secciones `boss`, `updateEnemy`, `draw` de `game/index.html`; un jefe a la vez. | Validar fases, telegraphs, daño, builds y victoria/recompensa; empezar por los primeros cuatro y dejar jefe final tras congelar diseño. |
| 6. Salas y economía | Datos de pesos por piso; adaptación de `buildFloor`, `spawnRoom` y recogida/compra; integrar salas especiales en `game/index.html`. | No romper conectividad, costes Diablo/Ángel, objetos protegidos ni salas obligatorias. |
| 7. Dirección visual | Render de mundo, sprites originales/atlas, animaciones de entrada de jefe y transiciones; `game/index.html`, `game/assets/` y carga local. | Comparar visualmente los cinco mundos; comprobar hitboxes idénticas y límite de partículas/texturas. |
| 8. Integración y balance final | Pruebas de regresión, ajuste de dificultad, compatibilidad del récord y documentación (`LEEME.md`, `README.md` si se acuerda). | `npm start`, smoke de campaña y `npm run dist` en Windows; revisar instalador y portable. No declarar terminado si hay fase inaccesible o error de consola. |

## 5. Plan de pruebas requerido

Actualmente `package.json` no tiene script `test` y no se encontraron suites. Antes de afirmar que una fase funciona, agregar pruebas automatizadas adecuadas a los cambios. Priorizar `node:test` para datos y funciones puras sin incorporar librerías. Para código de canvas/Electron, usar un checklist reproducible de humo y una ejecución real del juego; no sustituir eso por pruebas de datos.

1. **Datos/campaña:** conteo 5×10; IDs únicos; pisos consecutivos; cada etapa termina en boss; IDs de enemigo/objeto existentes; desbloqueos válidos; curva de presupuesto acotada y creciente por etapa.
2. **Mapa/salas:** grafo conectado; inicio y salida alcanzables; boss no se reemplaza; puertas recíprocas; layouts sin bloquear spawn/entradas; especiales dentro de las reglas de aparición.
3. **Enemigos/jefes:** inicialización válida; AI ID resuelto; muerte limpia disparos/partículas; invocaciones con tope; ataques anuncian zona; cambios de fase en umbrales; victoria entrega una sola recompensa y activa salida.
4. **Regresión jugable:** abrir menú, Play, movimiento WASD, disparo por flechas, pausa/reanudar, sonido, controles reasignados, transición de sala, combate/limpieza, objetos, salas especiales, jefe, muerte y victoria. Repetir controles mientras se pierde foco.
5. **Guardado:** leer récord/preferencias existentes (`serial.record`, `serial.binds`, `serial.volume`), conservarlos al añadir campos/versionado y manejar datos corruptos sin bloquear el arranque.
6. **Rendimiento:** limitar enemigos, proyectiles, partículas y objetos de dibujo; inspeccionar carga/render en salas llenas y jefe final. Verificar que no haya generación aleatoria pesada ni creación constante de canvases/DOM en cada frame.
7. **Windows/Electron:** `npm start`, completar smoke; `npm run dist`, abrir NSIS/portable; confirmar que archivos de datos y sprites se empaquetaron y se cargan por ruta local. Mantener `main.js` sin permisos Node en renderer.

## 6. Criterios de aceptación global

- Campaña jugable de 50 pisos en cinco mundos, con nueve pisos normales y jefe en el décimo de cada mundo.
- Curva de aprendizaje y amenaza verificadas; nivel 1 accesible, nivel 9 exigente y jefes que demandan leer patrones.
- Enemigos con roles/comportamientos realmente diferentes y visuales reconocibles; jefes originales con patrones y fases diferenciados.
- Transición temática entre mundos y presentación consistente sin alterar reglas de combate.
- Todos los controles, movimiento, daño, objetos previos, salas, menús, ajustes, protección, récord y ejecución Windows conservados o con cambios expresamente aprobados.
- Pruebas automatizadas y de humo documentadas; ningún error crítico, bloqueo de progresión, guardado perdido ni fuga descontrolada de entidades.
- El trabajo existente del usuario permanece en el historial y no se reemplaza por una versión reconstruida.

## 7. Instrucción de ejecución para ChatGPT Codex

Antes de cada fase, leer este documento, las instrucciones del repo y la tarea aprobada de Claude. Confirmar la rama/base y el estado de `game/index.html`. Inspeccionar únicamente los sistemas afectados; implementar el cambio más pequeño que cumpla el criterio; revisar el diff para detectar cambios ajenos; ejecutar las pruebas de esa fase y registrar comandos/resultados reales. Si una prueba no puede ejecutarse, reportarlo como pendiente. No afirmar compatibilidad, victoria, empaquetado ni push sin comprobarlo. Ante discrepancia de diseño o riesgo para datos existentes, detener solo esa fase y presentar a Claude y al dueño una alternativa concreta, conservando el estado actual.

# JiTel Capital — Contexto para Claude

## Descripción del negocio

**JiTel Capital** es una app de gestión de cartera de préstamos informales en Colombia. Permite registrar préstamos a clientes, llevar el cobro mensual de intereses, registrar los giros (pagos) a socios inversores, generar imágenes para WhatsApp y hacer backups en Google Drive.

Los préstamos generan interés mensual cobrado al cliente (`int_socio + int_propio`). El socio inversor recibe `int_socio × monto` y el propietario retiene `int_propio × monto` como ganancia neta.

---

## Arquitectura

- **Tres páginas, sin framework ni build system**:
  - `index.html` (~5.200 líneas) — app de administración (solo admin).
  - `socio.html` — portal de solo lectura para cada socio (login con email/contraseña).
  - `dayam.html` — portal público de solo lectura para el cliente DAYAM (sin login).
- **JS embebido** en `<script>` al final de cada HTML; estilo ES5 estricto (sin `const`/`let`, sin arrow functions, sin template literals)
- **Persistencia**: **Firebase** (Auth + Firestore) como fuente principal; `localStorage` (`jitel_v1`) se mantiene como red de seguridad / fallback. Ver sección "Firebase" abajo.
- **Despliegue**: GitHub Pages (rama `main`) del repo `jitelcapital/jitel-capital`. El link del portal de socio que copia la app es `https://jitelcapital.github.io/jitel-capital/socio.html`.
- **Sin librerías externas**: SVG nativo, Canvas nativo, Google Identity Services vía CDN para OAuth2. Únicas excepciones, todas de cdnjs con versión fija y cargadas bajo demanda para el certificado de regalo: `qrcode-generator@1.4.4` (QR), `html2canvas@1.4.1` y `jspdf@2.5.1` (exportar PDF/PNG)

---

## Las 5 pestañas

| Pestaña | Función |
|---------|---------|
| **Cobros** | Vista del mes agrupada por día de cobro (acordeones). Pago rápido/por grupo, toggle "Cobré", botón "🏦 Pagué socio" (abre el modal de giro), sumador temporal, mensaje multi-día. Sección "📦 Pendientes del mes anterior" (cuotas arrastradas) y aviso "Cobrado sin girar hace más de 3 días". Los préstamos que aún no se cobran (`!isCollectable`) se ven en su día como tarjeta atenuada "🆕 Nuevo" (ver `vCobros` en "Traspasos y cierre de préstamos"). |
| **Resumen** | Dashboard ejecutivo: capital activo, ganancia mensual, mora, "📈 Ganancia próximo mes" (estimado, ver "Próximo mes y préstamos nuevos"), KPIs, "💸 Adelantos por recuperar", gráfico histórico SVG (últimos 6 meses), preferencias, backup Google Drive, "Nuevo mes" (cierre mensual). |
| **Préstamos** | Lista completa (activos + cerrados) con búsqueda y filtros. Cada fila abre `showLoanDetail`: historial de pagos, registrar pago (con periodo), Actualizar/Extender (plazo, mes de inicio, socio, tasas) y cerrar préstamo. |
| **Socios** | Botón "+ Nuevo socio" arriba (solo admin, `showNuevoSocio`; ver "Alta de socios" en Firebase) y "🎁 Regalar préstamo" (`showRegalarPrestamo`; ver "Préstamos de regalo"), y "📊 Uso del portal" (`showUsoPortal`; ver "Uso del portal, comentarios y cambio de correo"). En cada tarjeta, "✉️ Cambiar correo" (`showCambiarCorreo`) y, si no tiene préstamos ni giros, "🗑 Eliminar socio" (`showEliminarSocio`). Por socio: capital, interés mensual, préstamos, finalizados, sección **Giros** por mes, historial mensual (`ST.snapshots`), botón "🏦 Registrar giro", imagen paginada para WhatsApp. Aviso "Cobrado sin girar" arriba. Los socios inactivos van al final en una sección plegada (ver "Socios inactivos"). |
| **Clientes** | Por cliente/responsable: préstamos activos, cuota total mensual. Imagen paginada (10 filas/página) con estado de cuenta. |

---

## Funciones clave

### Cálculo de intereses
```js
function IM(l)  // Interés mensual total cobrado al cliente = monto × (int_socio + int_propio)  (moneda nativa)
function IS(l)  // Interés del socio inversor              = monto × int_socio
function IP(l)  // Interés propio (ganancia neta)          = monto × int_propio
// Versiones en COP (convierten USD con la tasa fija del préstamo): IMc, ISc, IPc, montoCOP
```

### Detección de préstamos directos
```js
function isJulianLoan(l)
// true si socio==='JULIAN' && int_socio===0
// Préstamo directo del propietario sin socio externo
// SIEMPRE usar esta función — nunca comparar socio o int_socio por separado
```

### Periodo de pago y estado del mes
```js
function pagoPeriodo(p)            // 'YYYY-MM' de la CUOTA que paga: p.periodo, o el mes de p.fecha (pagos viejos)
function paidMth(l)                // true si l.pagos tiene un pago con periodo === CURR_MK
function hasPagoForPeriodo(l,mk)   // busca en l.pagos Y en ST.archives[mk][l.id]
function isCollectableFor(l,mk)    // false si mes_comienzo >= mk (el primer cobro es el mes siguiente al inicio)
function isCollectable(l)          // isCollectableFor(l, CURR_MK)
function aplicarPagoALoan(c,pago)  // punto ÚNICO para registrar un pago en una copia del préstamo
```

### Persistencia
```js
function saveST()    // localStorage (siempre) + sync Firestore con debounce (solo admin) — llamar tras toda mutación de ST
function renderApp() // Re-renderiza la vista activa completa — COLAPSA acordeones abiertos
                     // Preferir actualizaciones DOM in-place cuando sea posible
```

### WhatsApp (`openWhatsApp(texto, telefono?)`)
Punto ÚNICO para abrir WhatsApp; no usar `window.open`/`_blank` en móvil (ni en `socio.html`/`dayam.html`).
- **iPhone/iPad** (`esIOS()`, incluye iPadOS por `MacIntel` + `maxTouchPoints>1` y la app abierta desde el ícono de inicio): solo `location.href='whatsapp://send?…'`, **sin** respaldo temporizado a wa.me (dejaba una hoja en blanco al volver).
- **Android** (`esAndroid()`): `whatsapp://send?…` + respaldo a `https://wa.me/` en la misma pestaña si a los 1,5 s (`WA_FALLBACK_MS`) la página sigue visible.
- **Computador**: `https://web.whatsapp.com/send?…` en pestaña nueva.

### Mensajes al socio sobre pagos/cuotas
Todo mensaje al socio que hable de un pago o cuota identifica **cada préstamo** con `socioLoanLines(loan, periodo, monto)`, igual que lo ve en `socio.html`:
```
• $ 20.000.000 · Día 5 · Mar 2026 → Mar 2027     ← capital COP (montoCOP) · día · fmtPlazoSocio (= fmtPeriodo de socio.html)
   Interés/mes: $ 600.000 (3%)                   ← ISc y tasaSocioPct (solo int_socio)
   Cuota de noviembre 2026: $ 600.000            ← "Monto: $X" si no hay periodo (giros de capital)
```
- Lo usan `waGiroMsg` (vía `giroLineas`, que ahora devuelve también `loan` y `periodo`), `waSocioMsg(name, dia, amt, fecha, periodo, loans)` (modal "Notificar a socios" y copia rápida de un préstamo) y el mensaje multi-día (`showMensajeMultidia`, debajo de cada "Día X").
- **Nunca** incluir el nombre del cliente, la tasa del cliente (`int_socio + int_propio`) ni `int_propio`. El resto del mensaje (monto, fecha, modalidad, referencia) no cambia.

### Mensajes de préstamo nuevo
Al guardar en +Nuevo (`showNewLoan`) se abre `showNewLoanMessagesModal(loan)`, con el mismo patrón que `showCloseMessagesModal` (WhatsApp / Copiar / Ver mensaje):
- **Al socio** (`waNuevoSocioMsg`): "Hola X 👋, tienes un préstamo nuevo", el bloque de `socioLoanLines` sin la línea de cuota (capital, día, plazo, interés/mes y tasa del socio) y "Primer pago: Mes AAAA" (`primerPagoMk`: mes siguiente a `mes_comienzo`). Sin nombre del cliente ni `int_propio`. Una continuación se anuncia igual, **sin** mencionar traspaso ni continuación. No se ofrece si `isJulianLoan`.
- **Al cliente** (`waNuevoClienteMsg`): capital y cuota mensual (`cobrarCliente`, con `fmtDual` si es USD), día de pago, primer pago y vencimiento (`mes_fin` + `año`). Sin socios ni tasas. **No se ofrece si es continuación** (`continuacion_de`): para el cliente nada cambia.
- Préstamo de JULIAN que además es continuación: no se muestra el modal.

---

## Modelo de datos `ST`

```js
var ST = {
  loans: [/* préstamos */],
  archives:  { "2026-09": { loanId: [pagos...] } },   // pagos archivados por mes al cerrar
  snapshots: { "2026-09": { SOCIO: {capital, count, intS, loanIds} } }  // foto mensual por socio
};
```

### Campos de cada préstamo (`ST.loans[i]`)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | string | Generado con `GID()` |
| `año` | number | Año de vencimiento |
| `dia` | number | Día de cobro mensual (1–31) |
| `mes_fin` | string | Mes de vencimiento en español mayúsculas (e.g. `'JULIO'`) |
| `mes_comienzo` | string\|null | Mes de inicio `'YYYY-MM'`. El primer cobro es el **mes siguiente**. Editable desde Actualizar (no cuenta como extensión; queda en `nota`) |
| `monto` | number | Capital en la moneda nativa |
| `moneda` / `tasa_cambio` | string / number\|null | `'COP'` (default) o `'USD'` con tasa fija COP por USD |
| `socio` | string | Nombre del socio inversor (e.g. `'VICTOR'`, `'JULIAN'`) |
| `socio_email` | string\|null | Email del socio (de la colección `socios`); lo agrega `loanToDoc` al escribir en Firestore. Las reglas filtran por este campo |
| `int_socio` / `int_propio` | number | Tasas mensuales (e.g. `0.035`) |
| `responsable` | string | Nombre del cliente/deudor |
| `status` | string | `'active'` o `'paid'` (cerrado) |
| `pagos` | array | Pagos del ciclo en curso: `[{id, tipo, monto, fecha, periodo, nota, monto_usd?}]` |
| `recibido` | boolean | Conciliación: cliente pagó este mes (toggle "Cobré") |
| `pagado_socio` | boolean | Giro al socio del ciclo en curso. **Solo lo pone un giro** (ver "Giros") |
| `cuotas_pendientes` | array | Cuotas arrastradas de meses cerrados: `[{id, periodo, recibido, pagado_socio}]` |
| `veces_extendido` / `mes_fin_original` | number / string | Extensiones de plazo |
| `cierre_tipo` / `fecha_cierre` | string / string | Al cerrar: `'finalizado'`, `'traspaso'` o `'regalo'` (préstamo existente entregado como regalo, ver "Préstamos de regalo"), y fecha ISO |
| `continuacion_de` | string | id del préstamo original cuando este es su continuación (traspaso o regalo de un préstamo existente) |
| `regalo_entregado` | object\|ausente | Solo en el original de un regalo de préstamo existente (`cierre_tipo='regalo'`): `{beneficiario, tipo, fecha, capital_regresa_a?}`. Sin el nombre del titular nuevo |
| `regalo` | object\|ausente | Solo préstamos de regalo (ver "Préstamos de regalo"): `{tipo, ocasion, ocasion_otro?, ocasion_emoji?, de, beneficiario, dedicatoria, fecha, creado_en, capital_regresa_a?, capital_regresa_fecha?}` |
| `nota` | string | Nota libre; acumula cambios de plazo, inicio, socio y tasas |
| `created_at` | string | ISO timestamp de creación |

### Pagos (`pagos[i]`)
- `tipo`: `'interes'` (el más común), `'abono'` (abono a capital), `'total'` (pago total, cierra el préstamo).
- `periodo`: `'YYYY-MM'` de la cuota que paga (puede ser un mes anterior: pago tardío o cuota arrastrada). Pagos viejos sin `periodo` usan el mes de `fecha`.
- Si el periodo ya está archivado, `aplicarPagoALoan` también lo agrega en `ST.archives[periodo]`.
- "Mes de apertura": al crear un préstamo cuyo día de cobro ya pasó y cuyo inicio es el mes actual, se inserta un pago simbólico con esa nota.

---

## Cierre mensual ("Nuevo mes", `showReset`)

- Se **elige el mes a cerrar** (sugerido: el mes anterior al actual).
- **Protecciones** (`bloqueoCierre(mk)`; si alguna aplica, el paso 2 muestra el motivo y **no** hay botón para confirmar; `doReset` vuelve a comprobarlo):
  1. **Mes ya cerrado**: si `ST.archives[mk]` existe → "Octubre 2026 ya fue cerrado". No existe opción de sobrescribir: cerrarlo otra vez borraría los pagos archivados de los activos y volvería a marcar como "falta girar" cuotas ya giradas.
  2. **Mes que no ha terminado**: `mk >= CURR_MK` → solo se puede cerrar desde el 1 del mes siguiente.
- **Pagos de meses posteriores** (`pagosPosterioresA`): préstamos activos con pagos de periodo > `mk`. **No bloquean**: el paso 2 los muestra como aviso ("📌 N pagos de meses posteriores…"), porque el cierre los deja en el préstamo. Si alguno en realidad era de `mk`, se corrige su periodo antes de cerrar (ver "Corregir el periodo de un pago").
- Antes de confirmar muestra las cuotas sin cobrar o sin girar del mes (`loansPendientesParaCierre`), las **cobradas sin girar hace más de 3 días** por socio, y un **recordatorio para exportar el backup** (botón "💾 Exportar backup ahora").
- **No se puede deshacer** desde la app: la única vuelta atrás es restaurar el backup exportado justo antes.
- Conviene hacerlo desde **un solo dispositivo**. Una sesión abierta con datos viejos ya no reescribe la nube (ver "Control de versión"): su siguiente guardado se rechaza, avisa y recarga.
- Al confirmar (`doReset`), en este orden:
  1. `generarArrastrePendientes(mk)`: cada cuota sin resolver del mes pasa a `loan.cuotas_pendientes` con su `recibido`/`pagado_socio` (`estadoCuotaCierre`: los flags del préstamo; si el préstamo ya tiene pagos de meses posteriores, `recibido = hasPagoForPeriodo(l, mk)` y `pagado_socio = !!giroDeCuota(l.id, mk)`, porque los flags pueden ser de esos meses). `loansPendientesParaCierre` usa el mismo criterio.
  2. `ST.snapshots[mk] = buildSociosSnapshot()`.
  3. `ST.archives[mk]` = pagos de todos los préstamos con periodo **<= `mk`**.
  4. Préstamos activos: se quitan de `pagos` los archivados y **se quedan los de periodo > `mk`**. `recibido` y `pagado_socio` pasan a ser los del ciclo que sigue abierto (`nextMk(mk)`): `recibido` = queda un pago de ese periodo; `pagado_socio` = un giro vigente cubre esa cuota (`giroDeCuota`), así que lo sigue poniendo solo un giro. Los cerrados conservan todos sus pagos.
- Un pago tardío (periodo < `mk` ya archivado) que sigue en `pagos` se archiva también bajo `mk` al cerrarlo, como antes. Las comprobaciones por periodo (`hasPagoForPeriodo`) no se confunden, porque miran `pagoPeriodo`.

### Corregir el periodo de un pago
- En `showLoanDetail` → "Historial de pagos", cada pago muestra "Cuota de MES AÑO" y, **solo para admin** (`isAdmin()`), el botón "✏️ Periodo": mes nuevo + "Guardar periodo" + confirmación (`showConfirm`).
- `corregirPeriodoPago(lid, pagoId, nuevo)` cambia `pago.periodo`, lo saca de `ST.archives[viejo][lid]`, lo agrega a `ST.archives[nuevo][lid]` si ese mes está cerrado (igual que `aplicarPagoALoan`), recalcula `recibido` de las cuotas arrastradas de ambos periodos con `hasPagoForPeriodo`, y el `recibido` del préstamo si alguno es `CURR_MK`.
- **No toca `pagado_socio`**. Si la cuota del periodo viejo ya tiene un giro vigente, se rechaza: primero hay que anular el giro.
- Una cuota arrastrada está resuelta cuando tiene pago para su periodo **y** (`pagado_socio` o `isJulianLoan`). Las sin resolver se ven en Cobros → "Pendientes del mes anterior".

---

## Giros a socios (colección `giros`)

Cada pago a un socio se registra como un **giro**. Arranca en **octubre de 2026** (`GIROS_DESDE`); no se importaron giros anteriores.

- **Sin giro no hay "Pagué socio"**: `pagado_socio` (del mes y de `cuotas_pendientes`) solo se pone en `true` al guardar un giro (`registrarGiro`) y vuelve a `false` solo al anular el giro que la cubría. `toggleConcil`, `conciliBtn` y `conciliBtnCuota` ignoran el campo `pagado_socio`; el botón es `giroBtn(loan, periodo)`.
- **Documento**: `{id, socio, socio_email, fecha, monto (COP), modalidad, modalidad_detalle, referencia, tipo, cuotas:[{loanId, periodo, monto, adelanto?}], nota, creado_en, anula_a?}`.
  - `modalidad`: `'transferencia' | 'efectivo' | 'abono_tarjeta' | 'otro'`.
  - `tipo`: `'intereses' | 'devolucion_capital' | 'aporte_capital'`. En capital, `cuotas` lleva los préstamos asociados con `periodo: null`.
  - `anula_a` solo existe en anulaciones.
- **Obligatorios**: referencia en transferencia y abono a tarjeta; a quién se entregó o nota en efectivo; `modalidad_detalle` en otro.
- **Nunca se editan ni se borran**. Para corregir: "Anular giro" pide motivo y crea un giro nuevo con `anula_a = <id>`. Un giro está anulado si existe otro con `anula_a` igual a su id (`giroVigente`). Las cuotas del anulado vuelven a pendientes de girar (si el mes ya estaba cerrado, se agrega una cuota arrastrada).
- **Estado girado de una cuota** (`cuotaGirada(l, periodo)`): la cuota arrastrada de ese periodo si existe; si el periodo no está archivado, `l.pagado_socio`; si está archivado y sin arrastre, se considera resuelta.
- **Cuotas por girar** (`cuotasPorGirar(socio)`): con pago del cliente registrado y sin girar (mes en curso + arrastradas). El aviso (`alertasSinGirar`) muestra las de más de 3 días.
- **Adelantos al socio** (girar una cuota que el cliente **aún no paga**):
  - En "Registrar giro" (`showGiroModal`), debajo de las cobradas, sección "💸 Adelantar (el cliente aún no paga)" con `cuotasAdelantables(socio)`: cuotas girables (`cuotaGirable`) del mes en curso (préstamo activo) y arrastradas, **sin pago del cliente** y sin girar. Desmarcadas por defecto; al tocar una aparece una confirmación dentro del modal ("Sí, adelantar" / "No") y solo entonces queda marcada.
  - En el giro esas cuotas van como `{loanId, periodo, monto, adelanto:true}`. `registrarGiro` no cambia: la cuota queda `pagado_socio=true` y `recibido=false`. `sanitizeGiro` conserva `adelanto`.
  - "Adelantada" es **derivado**, no se guarda en el préstamo: `giroAdelantoDeCuota(loanId, periodo)` (giro vigente que la cubre con `adelanto:true`) y sin pago del cliente (`hasPagoForPeriodo`). `cuotaEstadoCobros` devuelve `'adelantada'` → etiqueta "💸 Adelantada · falta cobrar" (`cqKind` → `'adel'`, morado `--st-adel`), con el botón de pago y la etiqueta "💸 Adelantado · fecha" del giro. Al registrar el pago del cliente queda "✓ Completo" normal. Sigue contando en mora (`paidMth` no cambia).
  - Resumen: "💸 Adelantos por recuperar" (`adelantosPorRecuperar()`): total y lista socio · cliente · día · cuota · fecha del giro. Desaparece cuando el cliente paga o se anula el giro.
  - Cierre: si sigue sin pago, `generarArrastrePendientes` la arrastra con `recibido:false, pagado_socio:true` ("Sin cobrar · ya girada" en la lista del cierre). Como ya está girada, **nunca vuelve a "por girar"**; en "Pendientes del mes anterior" se ve como adelantada hasta que el cliente pague.
  - `socio.html` la ve como pagada y nunca menciona el adelanto: su `cuotaResuelta` de arrastradas es solo `pagado_socio`. El mensaje de WhatsApp del giro (`waGiroMsg`) es igual que siempre.
- **Escritura**: fuera de `fbPushAll`. `fbCreateGiro` hace `set` con 2 reintentos (antes de reintentar comprueba si el doc ya existe, porque un segundo `set` sería un update y las reglas lo rechazan). Si falla, aviso rojo visible y cola `_pendingGiros`, que `flushPendingGiros` reintenta en cada `fbPushAll`.
- **Carga**: `loadGiros` al iniciar sesión de admin (Firestore + cache local `jitel_giros_v1`). En modo sin Firebase solo la cache local.
- **Vistas**: Socios → sección "Giros" por mes (generado = interés de las cuotas del periodo, girado = cuotas de ese periodo en giros vigentes, diferencia; anulados tachados con motivo). `socio.html` → "Mis giros" con el mismo cálculo. Después de guardar se ofrece el mensaje de WhatsApp (`waGiroMsg`, sin nombres de clientes; cada cuota identifica su préstamo, ver "Mensajes al socio sobre pagos/cuotas").
- **Comprobantes** (ver "Comprobantes de giros"): opcionales, aparte del giro; se conservan si el giro se anula.
- **Backup CSV**: fila especial `__GIROS__` (JSON), como `__ARCHIVES__`. Al importar solo se agregan los que falten; no se suben a la nube.
- El backup CSV (`exportBackupCSV` y `gdriveBuildCSV`) también incluye las fotos mensuales en la fila `__SNAPSHOTS__` (JSON de `ST.snapshots`). Al importar reemplaza `ST.snapshots`; un backup viejo sin esa fila conserva las fotos actuales.
- Compatibilidad: cuotas marcadas antes de los giros siguen marcadas (se ven "✓ Girado" sin giro asociado).

### Comprobantes de giros
- **`comprobantes/{giroId}`** → `{imagen, socio_email, creado_en, reemplazado_en}`. `imagen` es un dataURL JPEG comprimido en el navegador (`comprimirImagen`): lado mayor ≤ 1600 px (`COMP_MAX_LADO`) y dataURL ≤ 300 KB (`COMP_MAX_CHARS`); baja la calidad de 0.85 a 0.45 y, si no alcanza, reduce el tamaño un 15% por ronda. PNG con transparencia → fondo blanco.
- **`comprobantes_idx/{giroId}`** → los mismos campos **sin** `imagen`. Se escribe en el mismo `batch` que el comprobante. Sirve para saber qué giros tienen 📎 sin descargar imágenes: el admin lo carga en `bootData` (`loadComprobantesIdx` → `COMP_IDX`), y `socio.html` con `where socio_email == …`.
- **No van dentro del giro** (los giros son inmutables), **no se cargan al abrir la app** (solo el índice), no van a `localStorage` ni al backup CSV. La imagen se descarga solo al tocar 📎 (`verComprobante` → `showImageViewer(url, {instr, uso})`; cache en memoria `COMP_CACHE`).
- **Adjuntar**: en "Registrar giro" (`comprobantePicker`: botón que en iPhone abre Fotos, o pegar con Cmd/Ctrl+V mientras el modal está abierto); se guarda después de `registrarGiro`. O después desde el detalle del giro (`showGiroDetail` → `showAdjuntarComprobante`). **Reemplazar** pide confirmación (`showConfirm`) y pone `reemplazado_en` (conserva `creado_en`). Nunca se borran; las anulaciones (`anula_a`) no llevan comprobante; anular un giro conserva el suyo.
- Escritura (`guardarComprobante`): solo admin con Firebase; 2 reintentos y aviso rojo si falla (no hay cola: se vuelve a adjuntar desde el historial).
- **Historial (Socios → Giros)**: 📎 en las filas con comprobante (abre el visor) y botón "Sin comprobante" que filtra (`GIROS_SOLO_SIN_COMP`, todas las secciones).
- **`socio.html` → "Mis giros"**: "📎 Ver comprobante" solo en sus giros con comprobante (`COMP_IDX_S`), descargado al tocarlo (`verComprobanteSocio`, visor propio).
- **Carga de `socio.html` (`loadLoans`)**: `prestamos`, `giros` y `comprobantes_idx` se piden **en paralelo**. El portal se pinta en cuanto llegan préstamos y giros; el índice **no lo bloquea**: si llega después, `refrescarMisGiros` redibuja solo la tarjeta "Mis giros" (`MIS_GIROS`). Si falla, el portal queda sin 📎. A los 8 s sin respuesta el texto de carga avisa que la conexión está lenta. No volver a encadenar consultas en serie aquí.
- Métricas: `comprobante_adjuntar`, `comprobante_reemplazar`, `comprobante_ver`, `giro_compartir_comprobante`.
- **Compartir con el mensaje** (`showGiroMsgModal(g,next,nextLbl,compUrl)`): si el giro tiene comprobante (`tieneComprobante` o `compUrl` = el recién adjuntado, aún subiendo), al **abrir** el modal se prepara el archivo (`cargarComprobanteUrl` → `comprobanteJpegFile`, re-codifica a JPEG si no lo es) para que el toque llame `navigator.share({files:[jpg], text})` **sin esperas** (iOS exige el gesto). `compartirComprobanteWa` copia antes el texto (`copiarTexto`) y avisa "Mensaje copiado: si WhatsApp no lo pega, mantén presionado y pega" (WhatsApp en iOS suele soltar el texto que va con imagen). `NotAllowedError` → toast "📤 Compartir" (toque nuevo); `AbortError` se ignora; otro error → `openWhatsApp`. Sin share de archivos (`puedeCompartirArchivo` falso, p. ej. computador) o sin comprobante: igual que antes (`openWhatsApp`). Mientras carga, el botón dice "Preparando el comprobante…".

### Medios de pago del socio (`medios_pago/{code}`)
- **Documento** (id = id de `socios/{code}`; `codeDeSocio(nombre)` usa `SOCIOS_CODE`, que llena `loadSociosMap`): `{socio_email, medios:[{id, tipo:'breb'|'nequi'|'daviplata'|'cuenta'|'tarjeta'|'otro', valor, banco, titular, nota}], preferido (id), nota_proximos, actualizado_por:'admin'|'socio', actualizado_en (ms), confirmado}`. Máx. 10 medios (`MEDIOS_MAX`), `limpiarMedio` recorta y descarta los vacíos.
- **Admin**: `loadMediosPago` (onSnapshot, se engancha en `loadSociosMap`) → `MEDIOS_PAGO` (code → doc); al cambiar llama `pintarCampana` y, si no hay modal, redibuja Socios. Guardar (`guardarMediosPago`, `agregarMedioSocio`) escribe el doc completo con `actualizado_por:'admin'` y `confirmado:true`. "Confirmar" (`confirmarMediosPago`) hace solo `update({confirmado:true})`.
- **Tarjeta del socio** (Socios, admin con Firebase, no JULIAN): botón "💳 Medios de pago" (`data-medios-socio`; "· ⚠️ sin confirmar" o "(n)" o "· agregar") → `showMediosPagoModal(nombre)`: ver, agregar, editar, quitar (con confirmación), "⭐ Preferido", "📋 Copiar" (el valor) y "✓ Confirmar" si el socio lo cambió. En el encabezado de la tarjeta, etiqueta "💳 ⚠️ sin confirmar".
- **Campo opcional** plegable "💳 Medio de pago (opcional)" (`medioOpcionalEl` / `medioOpcionalLeer`): en "+ Nuevo socio" (no en el titular provisional del regalo) y en + Nuevo / paso 2 del regalo **solo si el socio escrito no tiene medios** (ni es JULIAN). + Nuevo lo guarda al guardar el préstamo; el regalo lo recibe en `onNext(l, medio)` → `wz.medio` y lo guarda al "Guardar regalo" (tras crear el titular nuevo).
- **Giro** (`giroMediosEl`, arriba del modal): medios del socio, preferido primero, cada uno con "📋 Copiar" y "Usar" → `st.medioId`, modalidad según `MEDIO_MODALIDAD` (breb/nequi/daviplata/cuenta → transferencia, tarjeta → abono_tarjeta, otro → otro, con el detalle) y referencia `medioRefTxt` ("Nequi 3001234567"). Muestra `nota_proximos`. Si `confirmado===false && actualizado_por==='socio'` (`medioSinConfirmar`): etiqueta "⚠️ sin confirmar" + "Confirmar". El giro no guarda el medio.
- **Campana**: `pintarCampana` suma las alertas de cobro con acción (ver "Campana y pendientes de cobro") + `mediosCambiados()` + `solicitudesCorreoPendientes()`. `showAlertsModal` lista arriba "💳 <socio> cambió su medio de pago" → abre `showMediosPagoModal`.
- **`socio.html`** (`mediosPagoCard(SOCIO_CODE)`, plegada, antes del buzón; `SOCIO_CODE` = id del doc de `socios` encontrado por correo): "💳 Cómo quiero recibir mis pagos": agregar, editar, quitar, preferido y "Nota para los próximos pagos" (≤300). Cada cambio hace `set` del doc completo con `socio_email` (correo de la sesión en minúsculas), `actualizado_por:'socio'` y `confirmado:false`; muestra "⏳ Julián revisará tu cambio…" o "✅ Confirmado por Julián.". Acciones de uso `medios_pago` y `ver_medios_pago`.
- Métricas admin: `medios_pago_ver`, `medios_pago_admin`, `medios_pago_confirmar`.

---

## Traspasos y cierre de préstamos

- "✓ Cerrar préstamo" (`showCloseLoanModal`) pone `status='paid'`, `cierre_tipo` (`'finalizado'` o `'traspaso'`) y `fecha_cierre`, y ofrece los mensajes de cierre (cliente y/o socio).
- Un préstamo nuevo puede marcarse como **continuación** de otro (`continuacion_de`) para traspasos de cartera entre socios.
- **Cuota del mes de cierre de un traspaso o regalo** (`rangoCuotasCierre`, `cuotaCierrePendienteEn(l, mk)`, `cuotaCierreLbl`): cerrar a mitad de mes no le quita al dueño original la cuota de ese mes (la continuación cobra desde el mes siguiente a su `mes_comienzo`). Rango: desde el mes de `fecha_cierre` hasta ese mismo mes (traspaso) o hasta su `mes_fin` (regalo de préstamo existente: `mes_fin` = mes de inicio del regalo, que puede ser posterior). Una cuota `mk` del rango sigue siendo del cerrado si es cobrable (`isCollectableFor`), no pasa de `loanEndMk` y **ninguna continuación** (`continuacion_de` = su id) es cobrable en `mk` (así nunca se cobra dos veces). Derivado, sin campos nuevos:
  - **Cobros** (`vCobros`): entra en `active` en su día, con "🔚 Última cuota · antes del regalo/traspaso" ("Cuota · …" si no es la última), "✓ Pagar" y "Cobré" normales; cuenta en Total mes, Cobrado, Mi cuenta, pendientes acumulados y mora del día. Una vez pagada sigue como cualquier cerrado con pago del mes (`paidMth`), con "🏦 Girar a socio" si aplica.
  - **Resumen** (`vDashboard`): cuenta en "Ganancia mes" (aparte, `totPcc`: no entra en el margen ponderado), Mi cobrado/Mi pendiente y "En mora"; no en capital ni préstamos activos.
  - **Cierre de mes**: `loansPendientesParaCierre` (y por tanto `generarArrastrePendientes`) la incluye, así que sin pago o sin girar se arrastra a `cuotas_pendientes` del cerrado. `doReset` pasa `recibido`/`pagado_socio` del cerrado al ciclo siguiente si todavía le queda cuota en ese ciclo.
  - **Giros**: con el pago del cliente, `cuotasPorGirar` la ofrece al socio original (no a JULIAN: `cuotaGirable`); también `cuotasAdelantables` y `cuotaExisteEn` (resumen mensual de giros).
  - **Cierres anteriores a este arreglo** (`repararCuotasCierre`): al cargar (cuando ya hay préstamos **y** giros: `bootData`; también `bootLegacyLocal`), a cada cerrado así cuyo mes del rango ya está archivado (desde `GIROS_DESDE`), sin pago del cliente y sin cuota arrastrada de ese mes, le agrega la cuota arrastrada que faltó (`recibido:false`, `pagado_socio` = hay giro vigente). Idempotente; `saveST` solo si agregó algo. Las del mes en curso no necesitan reparación (son derivadas).
  - `socio.html` no cambia.
- En `buildClienteImage` una continuación se ve como fila normal, sin etiquetas. En `dayam.html` sí hereda el estado del original.
- En la pestaña Socios (admin) los finalizados muestran "✅ Finalizado" o "✅ Liquidado en su totalidad" (traspaso), sin nombrar al cliente ni al socio entrante. El admin sigue viendo el traspaso con todo su detalle.
- **`socio.html` nunca muestra traspasos**: ningún texto visible con "traspaso", "continuación", "renovación" ni "liquidado", y todos los cerrados se ven como "✅ Finalizado". Única excepción: `cierre_tipo='regalo'` se ve como "🎁 Entregado como regalo a <beneficiario>" (ver "Préstamos de regalo").
- `socio.html` → **meses cobrados** (`mesesCobrados`): el mes de `mes_comienzo` no se cobra, se cobra desde el mes siguiente (un préstamo que empezó este mes suma 0). Se usa en "Rendimiento acumulado", "Generado hasta hoy", "Intereses recibidos"/"meses activos" de los finalizados y en `planProgress` (barra de progreso, meses del plan y "Si llega hasta el final"): un préstamo que empezó este mes muestra 0% con todo el plan por delante.
- `index.html` cuenta **igual que `socio.html`**:
  - `mesesCobrados(mesComienzo, uptoMk)` (misma fórmula) es la base de `loanMesesActivo`/`loanTotalInteresSocio`: pestaña Socios → "Préstamos finalizados" (meses activos e intereses recibidos) y mensajes de WhatsApp de cierre al socio ("CAPITAL FINALIZADO" / "LIQUIDADO EN SU TOTALIDAD"). Un préstamo de marzo a julio suma 4 meses.
  - Resumen (`vDashboard`): "Ganancia mes", "Mi cobrado"/"Mi pendiente" y "En mora" excluyen los préstamos que aún no se cobran (`!isCollectable`). "Capital activo" y "Préstamos activos" sí los incluyen.
  - Cobros (`vCobros`): los préstamos activos con `!isCollectable` van en `nuevos` → `g.nuevos` de su día (nunca en `g.loans`). Se dibujan al final del día con `nuevoCardCobros(ln)`: tarjeta atenuada `.cq-nuevo` con "🆕 Nuevo · primer cobro: <Mes AAAA>" (`nextMk(mes_comienzo)`), socio, cliente y capital, **sin** Pagar/Cobré/Girar ni checkbox del sumador; tocarla abre `showLoanDetail` (para corregir el inicio con Extender). **No cuentan** en Total mes/Cobrado/Mi cuenta, pendientes acumulados, banner de HOY, total del día, "N préstamos · cobrados · girados", "N avisados sin registrar", por girar ni mora (aunque tengan `recibido`). En el encabezado del día van aparte como chip "🆕 N nuevo(s)". Un día con **solo** nuevos (`soloNuevos`) se muestra neutro: sin MORA, sin "✓ Listo", sin total ("🆕 Nuevo") y "🆕 N nuevo(s) · sin cobro este mes". El mensaje multi-día recibe solo los días con `g.loans`.
  - Gráfica de evolución (`vEvolucion`), mismo criterio por vista en la barra, "vs mes anterior" y "Mejor mes":
    - **Ganancia**: solo lo que se cobra. Mes actual: activos con `isCollectable`; meses cerrados: préstamos con un interés archivado que no sea el pago simbólico "Mes de apertura" (`esPagoApertura`).
    - **Capital y Préstamos**: **todos** los activos, igual que el encabezado ("N activos · $X"). Mes actual: `status==='active'` (incluye los que empezaron este mes). Meses cerrados: la foto mensual `ST.snapshots[mk]` (suma de `capital`/`count` de los socios: activos al cerrar ese mes); si el mes no tiene foto, se reconstruye con `activoAlCierreDe(l, mk)` (`mes_comienzo <= mk` y activo, o cerrado después de `mk`).
- `socio.html` → lista "Tus préstamos": un préstamo que aún no se cobra (`!isCollectable`: empezó este mes) muestra "🆕 Nuevo" en azul (no "⏳ Pendiente") y debajo "Primer pago: Noviembre 2026" (mes siguiente a `mes_comienzo`). Igual para continuaciones, sin distinguirlas. No cuenta como pendiente en "Estado del mes", "Pendiente de girarte (meses anteriores)" ni "Mis giros".
- `socio.html` → tarjeta **"Movimiento del mes"** (`movimientoMesCard`, debajo de "Tu cartera"), con selector "Este mes" / "Mes anterior":
  - **Nuevos**: todo préstamo con `mes_comienzo` igual al mes, incluidas las continuaciones (`continuacion_de`), sea el original de otro socio o del mismo.
  - **Cerrados**: todo préstamo `status === 'paid'` cuyo mes de cierre es el mes, sea cual sea `cierre_tipo`. Mes de cierre = mes de `fecha_cierre`, o su mes de fin (`loanEndMk`) si no la tiene, igual que "Préstamos finalizados".
  - **Capital neto** = capital de nuevos − capital de cerrados (COP): "entró" o "salió". Si el préstamo sigue con el mismo socio, la continuación (nueva) y el original (cerrado) se compensan solos.
  - Al tocar cada número se ve la lista (día, periodo o fecha de cierre y capital), sin nombres de clientes.

---

## Campana y pendientes de cobro (misma fuente que Cobros)
- **`cobrosPendientes()`** es la fuente única de "lo pendiente": activos cobrables (`isCollectable`; los nuevos del mes, incluidas continuaciones de regalo/traspaso, NO) + cerrados con `cuotaCierrePendienteEn(l, CURR_MK)`, sin `paidMth`; más cuotas arrastradas (`cuotasSinResolver` sin `hasPagoForPeriodo`). Cada item: `{loan, periodo, arrastre, monto (IMc), adelantada}`. Un adelanto al socio (`cuotaEstadoCobros === 'adelantada'`) sigue pendiente del cliente.
- **`getAlerts()`** = `cobrosPendientes()` con urgencia: arrastre → "PENDIENTE de <mes>", `dia < hoy` → VENCIDO, HOY, MAÑANA, en 2–3 días, y `futuro` (resto del mes). Etiquetas "💸 adelantada al socio" y `cuotaCierreLbl`. Orden vencido → hoy → mañana → pronto → futuro, luego periodo y día.
- **`a.accion`** (requiere acción): vencido, hoy, cuota arrastrada o cuota de cierre de traspaso/regalo (`loan.status==='paid'`), aunque su día sea futuro. El resto (días futuros del mes) es "próximo": gris (⚪) y al final. `alertasAccion()` filtra las de acción.
- **Número de la campana** = alertas con `accion` + `mediosCambiados()` + `solicitudesCorreoPendientes()`. Los próximos NO suman. Acción + próximos = conteo del banner "⚠️ Pendientes acumulados" de Cobros (misma fuente).
- **Modal**: encabezado "N requieren atención · $X" (N = número de la campana; $X = cobros con acción) y debajo "Próximos este mes: M · $Y"; luego solicitudes de correo, medios de pago, cobros con acción y la sección "Próximos" en gris. Sin nada con acción: "✅ Nada requiere atención".
- **Clientes**: `clientSemaforo` y el mini-resumen cobrado/pendiente ignoran los préstamos `!isCollectable` (un cliente solo con nuevos sale "🆕 Sin cobros este mes", en verde). Resumen (`vDashboard`: mora, Mi cobrado/pendiente) ya usaba este criterio.
- No volver a calcular "pendiente" o "vencido" recorriendo `status==='active'` + `paidMth` sin `isCollectable`: usar `cobrosPendientes()`.

## Próximo mes y préstamos nuevos

- **Nuevo del mes** (`esNuevoDelMes(l)` = activo y `!isCollectable`; `primerCobroMk`, `primerCobroLbl` → "🆕 Nuevo · primer cobro Enero 2027").
- **Cuotas de un mes** (`cobraEnMes(l, mk)`): activo cobrable en `mk` (para meses futuros, además que no haya vencido antes de `mk`; en el mes actual un vencido sin cerrar se sigue cobrando, como en Cobros) o cuota de cierre de traspaso/regalo (`cuotaCierrePendienteEn`).
- **Resumen → "📈 Ganancia próximo mes"** (reemplaza la tarjeta "Exportar · Lista visual & socios", que pasó a 🗄️ como botón "📊 Exportar lista visual & socios" → `showExportModal('general')`): `proyeccionProximoMes()` compara `cobraEnMes(l, CURR_MK)` con `cobraEnMes(l, nextMk(CURR_MK))`. Mes actual (= "Ganancia mes") + los que **empiezan a cobrar** (nuevos de este mes, y cuotas de cierre del mes siguiente) − los que **dejan de cobrar** (vencen este mes, ya vencieron sin cerrar, o se cerraron por traspaso/regalo) = estimado, para la ganancia (`IPc`) y el costo socios (`ISc`). La tarjeta muestra el estimado de ganancia y el de socios; al tocarla, `showProyeccionModal` muestra la tabla y las dos listas (socio · cliente · día · capital · motivo; cada fila abre el préstamo). No anticipa préstamos que se creen o cierren después.
- **Préstamos** (`vLoans`): chip "🆕 Nuevo · primer cobro <Mes AAAA>" bajo el cliente y filtro **"🆕 Nuevos este mes"** (se combina con Activos/Pagados/Todos, Regalos, socio y cliente).
- **Socios** (tarjeta, no JULIAN): en el encabezado "🏦 A girar este mes: $X · girado $Y" (`aGirarSocioMes(name)`: `ISc` de sus cuotas con `cobraEnMes(l, CURR_MK)` y `cuotaGeneraInteresSocio`, sin nuevos ni arrastradas de meses anteriores; girado = las que tienen giro vigente). "📥 Por cobrar antes de pagar" ya no cuenta los nuevos. Al abrirla, los nuevos van al final bajo "🆕 Nuevos · aún no se cobran (N)" con su chip; abajo "🏦 A girar este mes" (antes "Total a pagarte", que sumaba también los nuevos) con cuántas cuotas, cuánto falta y el total con los nuevos. JULIAN: "Ganancia mensual directa" solo de los que ya se cobran. El "−$X/mes" del encabezado sigue siendo el total de todos los activos.

## Préstamos de regalo

Un regalo es un préstamo normal (`socio` = **titular**, cobros, giros y cierre de siempre) con el campo extra `regalo`. Puede ser un préstamo **nuevo** o uno **que ya existe** (el original se cierra y sigue como continuación a nombre del titular).

- **Asistente** (`showRegalarPrestamo`, Socios → "🎁 Regalar préstamo"; admin, o modo local sin Firebase):
  1. **Titular**: socio existente (lista de `SOCIOS_MAP` + `SOCIOS_PENDIENTES` + socios de préstamos, sin JULIAN; marca "✓ con portal") o **titular nuevo provisional** con `showNuevoSocio({provisional:true, inicial, onAtras, onProvisional})`: **no crea nada**. "Continuar →" valida en el paso 1 (`validarSocioNuevo(..., {titular:true})`: nombre vacío, JULIAN, nombre o código repetido en `SOCIOS_MAP`/`SOCIOS_PENDIENTES`, correo inválido o ya usado por otro socio; luego `verificarCodigoSocioLibre(code)`, solo lectura, por si `socios/{code}` existe) y guarda `{nombre,email,code,sinCorreo}` en `wz.nuevo`. El paso 1 lo muestra arriba como "🆕 nuevo · se crea al guardar" (y el botón pasa a "✏️ Editar titular nuevo"); elegir un socio existente lo descarta. Pasos 2 y 3 dicen "(🆕 se crea al guardar)"; la vista previa usa `sinCorreo` del provisional (`showRegaloCertModal(..., {sinCorreo})` → `buildRegaloCertEl` bopts.sinCorreo; sin él, `titularSinCorreo`).
  - **Guardar con titular provisional**, en orden: revalida (`validarSocioNuevo`), `crearSocioFB(wz.nuevo)` (Auth + correo de contraseña si tiene correo, luego `socios/{code}`) y **solo si salió bien** guarda el préstamo/regalo (`guardarPrestamo`). Si falla, no guarda nada del préstamo y muestra "No se creó el socio, así que el regalo NO se guardó. <motivo>" en el paso 3 (reintentable con los datos intactos). Mientras crea, ✕/Atrás/Vista previa no hacen nada. Cerrar o cancelar en cualquier paso antes de Guardar no deja nada creado. Ojo: si Auth se crea pero falla escribir `socios/{code}`, el usuario Auth queda (no se puede borrar desde el cliente); el reintento lo reutiliza (`email-already-in-use` sigue). El certificado guardado muestra la caja "Bienvenida a <NOMBRE> (socio nuevo · correo …)" con `waBienvenidaSocio` (`bienvenidaBox`), o "creado con portal pendiente" si no tiene correo.
  2. **Préstamo** (`paso2`): elegir **"Nuevo préstamo"** o **"Un préstamo que ya existe"** (`wz.modo`).
     - **Nuevo** (`paso2Nuevo`): `showNewLoan({regalo:true, socio, borrador, onNext})` — mismo formulario de +Nuevo con el socio fijo, sin continuación, botón "Siguiente →" que **no guarda**; `borrador` (`wz.borradorNuevo`) recupera lo escrito al volver con "← Atrás". No cuenta métricas `nuevo*`.
     - **Existente** (`paso2Existente` → `paso2Config`): lista de préstamos **activos de cualquier socio, JULIAN incluido** (`existentesLista`; sin los del titular ni los que ya son regalo), con búsqueda por socio, cliente, día o monto. Luego: **mes de inicio del regalo** (default `CURR_MK`; hasta ese mes las cuotas son del socio original, el titular cobra desde el siguiente; no antes del inicio del original, antes de su fin y sin pagos del original de meses posteriores) y **tasas**: si el original `isJulianLoan`, se reparte la tasa del cliente entre `int_socio` (titular, > 0) e `int_propio` (al escribir la del titular se propone el resto) y deben **sumar la tasa original** (`Math.round(x·1e6)`): la cuota del cliente no cambia. Si no es directo, se mantienen sus tasas. "Siguiente" arma la continuación **sin guardar**: mismos `responsable, monto, moneda, tasa_cambio, dia, mes_fin, año`, `socio` = titular, `continuacion_de` = original, nota "🎁 Regalo (préstamo existente)" y la misma regla de "Mes de apertura" que +Nuevo.
  3. **Regalo**: `tipo` `'completo'` (default; intereses + capital) o `'intereses'` (solo intereses; el capital regresa a `de`), `ocasion` (`REGALO_OCASIONES`: boda 💍, baby_shower 🍼, bautizo 🕊️, cumpleanos 🎂, grado 🎓, otro → `ocasion_otro` + `ocasion_emoji`), `de` (default `JULIAN`, o el **socio del préstamo existente**; editable, mayúsculas), `beneficiario` (quien lo disfruta, puede no ser el titular), `dedicatoria` (≤ 400, `REGALO_DEDIC_MAX`), `fecha`. Resumen en vivo con `regaloNumeros`. Exige `ISc > 0`.
  - **"👁 Vista previa del certificado"** (`vistaPrevia` en el paso 3): arma el certificado con lo escrito sobre una **copia** del préstamo y llama `showRegaloCertModal(copia, {preview:true, onBack})`. No toca `ST`, no guarda préstamo ni socio, no cuenta métricas. Lleva marca de agua "VISTA PREVIA" (`.rg-wm`, también al imprimir) y solo Imprimir / Guardar PDF / Imagen + "← Volver al regalo" (el ✕ también vuelve al paso 3 con los datos intactos). Faltantes se rellenan con marcadores ("(nombre)").
  - Al guardar: `ST.loans.unshift`, `saveST`, métrica **`regalo_creado`** y abre el certificado (con el mensaje de préstamo nuevo al cliente aparte; **no** si es continuación: para el cliente nada cambia).
  - **Préstamo existente**, además y en el mismo `saveST`: el original pasa a `status='paid'`, **`cierre_tipo='regalo'`**, `fecha_cierre` = hoy, `regalo_entregado = {beneficiario, tipo, fecha, capital_regresa_a?}` (`capital_regresa_a` = `de` si es de solo intereses) y su `mes_fin`/`año` = mes de inicio del regalo (su última cuota; así "Intereses recibidos" y meses activos no cuentan los meses del titular). La nota guarda el titular y el vencimiento anterior. Métrica extra **`regalo_existente`**. El certificado ofrece el mensaje a quien regala (`waRegaloEntregadoSocioMsg`) si el original no es de JULIAN.
  - **Quien regala** (`esRegaloEntregado(l)` = `cierre_tipo==='regalo'`; `regaloEntregadoTxt`): **sin devolución de capital** (el original ya está cerrado, no aparece en Devolución de capital). Mensaje `waRegaloEntregadoSocioMsg` ("🎁 PRÉSTAMO ENTREGADO COMO REGALO", intereses recibidos y "El capital hace parte del regalo, así que no se devuelve", o a quién regresa si es de solo intereses); **nunca** habla de traspaso. `showCloseMessagesModal` lo usa si recibe un préstamo con `cierre_tipo='regalo'`. Admin: Socios → finalizados con "🎁 Entregado como regalo" + "a <beneficiario> · sin devolución de capital"; `showLoanDetail` muestra la caja con con quién sigue y "🎁 Ver certificado" de la continuación. En `socio.html` (Préstamos finalizados) se ve "🎁 Entregado como regalo a <beneficiario>" en lugar de "✅ Finalizado", con la línea del capital; en "Movimiento del mes" cuenta como **cerrado** (su capital sale) y en la lista lleva "🎁 Entregado como regalo a …". Si el socio ya no tiene activos, el portal pasa a solo historial y no muestra Movimiento del mes (regla de "Socios inactivos").
  - **DAYAM / `portal_clientes`**: nada cambia; la continuación se publica como cualquier traspaso (sin `regalo` ni `regalo_entregado`).
- **Cifras** (`regaloNumeros(l, tipo?)`): capital `montoCOP`, interés mensual `ISc`, cuotas `mesesCobrados(mes_comienzo, loanEndMk)`, total = cuotas × interés (+ capital si es completo), primer pago `primerPagoMk`.
- **Certificado** (`showRegaloCertificado(lid)` → `showRegaloCertModal(l, opts)`; también desde `showLoanDetail` → "🎁 Ver certificado"): `buildRegaloCertEl` arma una tarjeta de **media carta** (528 × 816 px = 5.5 × 8.5 in, clases `.rg-*`), en pantalla escalada al ancho. "Un regalo para <beneficiario>", ocasión, dedicatoria, de parte de, capital ("Capital de referencia" si es de intereses), interés mensual, nº de cuotas, total, primer pago, QR al portal (`PORTAL_SOCIO_URL`) y pasos para entrar. Todo texto del usuario va con `textContent`.
  - **Detalle del certificado** (`regalo.detalle`: `'sencillo'` | `'completo'`; `regaloDetalle(r)`): selector "Detalle del certificado" en el paso 3 (`data-rg-detalle`), **Sencillo por defecto** en regalos nuevos. Sencillo: solo las tarjetas Capital e Interés mensual, centradas en una fila (`.rg-grid.rg-s`), sin cuotas, total ni la línea "Recibes… · Primer pago… · día X" (la nota "El capital regresa a…" de un regalo de intereses se mantiene). Completo: todo. Aplica igual a la vista previa, al certificado guardado y a `waRegaloMsg` (sencillo omite la línea de cuotas/primer pago y la de total). Regalos guardados **sin el campo** se ven `'completo'`. El resumen del paso 3 siempre muestra todo (es para el admin).
  - **QR**: `qrcode-generator@1.4.4` de cdnjs (`QR_LIB_URL`), cargado solo al abrir un certificado (`cargarQrLib`); `qrSvg` dibuja el SVG con `isDark`. Sin red queda el link en texto.
  - **Botones** "🖨️ Imprimir", "📄 Guardar PDF" y "🖼 Imagen" (`exportarRegaloCert(l, cert, preview, tipo, btn, btns)`). Mientras genera, el botón tocado dice "⏳ Generando…" y los tres quedan desactivados.
    - `regaloCertCanvas`: carga `html2canvas@1.4.1` (`RG_H2C_URL`, `cargarLibUrl`), clona la tarjeta fuera de pantalla (sin escala ni sombra; sin `.rg-wm` salvo en vista previa) y la renderiza a **2x** (1056 × 1632). El QR del clon se redibuja en un `<canvas>` con `qrcode.isDark` (`cert._rgQrUrl`), porque el SVG puede salir en blanco en Safari.
    - **PDF**: `jspdf@2.5.1` (`RG_JSPDF_URL`), media carta 5.5 × 8.5 in, la imagen JPEG a página completa. **PNG**: `canvas.toBlob`.
    - Nombre: `regaloArchivoBase` → `Regalo-<beneficiario>-<ocasion>` sin tildes ni símbolos (+ `-Vista-previa` en la vista previa), `.pdf` / `.png`.
    - Entrega: si `navigator.canShare({files})` → `navigator.share` (iPhone: Guardar en Archivos / Imprimir / WhatsApp / Fotos). Si iOS rechaza el share porque el toque ya no es reciente (`NotAllowedError`), un toast "📤 Compartir" lo reintenta con un toque nuevo; `AbortError` (cerró la hoja) se ignora. Sin share: el PDF se descarga (`descargarBlob`) y la imagen abre `showImageViewer`.
    - **Imprimir**: en iPhone/iPad con la app abierta desde el ícono de inicio (`esIOSStandalone`: `esIOS()` + `navigator.standalone` o `display-mode: standalone`) `window.print()` no hace nada, así que genera el PDF y lo abre con la hoja de compartir (desde ahí se imprime). En computador o Safari normal sigue `imprimirRegaloCert`: clona la tarjeta en `#rg-print-root`, pone `body.rg-printing` y llama `window.print()`; `@media print` oculta todo lo demás y usa `@page{size:5.5in 8.5in;margin:0}`. Se limpia en `afterprint`.
    - Métricas (no en vista previa): `regalo_pdf`, `regalo_imprimir` (PDF en iPhone), `regalo_imagen`.
  - **WhatsApp** (`waRegaloMsg`): mensaje de regalo al titular con ocasión, dedicatoria, cifras (según `regalo.detalle`) y link del portal.
- **Cierre** (`showCloseLoanModal`): muestra un aviso según el tipo. `'completo'` = flujo normal. `'intereses'` = no se gira capital al titular: se guarda `regalo.capital_regresa_a = regalo.de` y `capital_regresa_fecha`, y el mensaje al titular es `waRegaloInteresesCierreMsg` (total de intereses recibidos). En "Registrar giro" → Devolución de capital, estos préstamos no se pueden asociar.
- **Admin**: 🎁 junto al socio en Préstamos (`vLoans`) y en las filas de Socios (activos y finalizados; los de intereses dicen "el capital regresó a …"); filtro **"🎁 Regalos"** en Préstamos (se combina con Activos/Pagados/Todos); caja del regalo en `showLoanDetail`.
- **`socio.html` → capital**: los regalos de **solo intereses** no suman al "Capital" de "Tu cartera" (`totalCapital`), ni a la distribución de capital ni a la rentabilidad anual (que usa `projPropio`, sin ellos); se muestran aparte como "🎁 Capital de referencia (regalo): $X · no suma a tu capital". En modo historial no cuentan en "Invertiste $X en N préstamos" y van en una línea aparte "🎁 Capital de referencia (regalo)". Sus intereses **sí** cuentan (Interés/mes, Rendimiento acumulado, Proyección 3m, "Intereses recibidos"). En "Movimiento del mes" (`movimientoDelMes`) se listan y cuentan como nuevos/cerrados, pero su capital no suma a los montos ni al capital neto; en la lista salen con su monto sin +/− y "🎁 capital de referencia", y la tarjeta avisa que los incluye.
- **`socio.html`**: en "Tus préstamos" y "Préstamos finalizados", `regaloEl` muestra "🎁 Regalo de <de> · <ocasión>", "Para <beneficiario>" y la dedicatoria; si es de intereses, "Capital de referencia" y "El capital regresa a <de> al finalizar" (o "regresó" si está cerrado).
- **Nunca** el nombre del cliente ni `int_propio` en certificado, portal ni mensajes de regalo. `portal_clientes/dayam` no lleva `regalo`.
- **Backup CSV**: columnas `regalo` y `regalo_entregado` (JSON), `cierre_tipo`, `fecha_cierre` y `continuacion_de` en `exportBackupCSV` y `gdriveBuildCSV` (después de `regalo`); `importBackupCSV` lee por nombre de encabezado y solo pone cada campo si la columna existe y no está vacía, así que un CSV viejo sin esas columnas importa igual (los préstamos quedan sin esos campos).
- **`socio.html` → "🎁 ¿Sabías que puedes regalar tu préstamo?"** (`regalarCard`, debajo de "Tus préstamos", solo con préstamos activos): botón "📲 Escríbeme por WhatsApp" → `usoAccion('click_regalar')` y `openWhatsApp('Hola Julian, quiero regalar un préstamo 🎁', WA_JULIAN)`. `socio.html` tiene su propio `openWhatsApp` con el mismo criterio que `index.html` (iPhone solo `whatsapp://`, Android con respaldo `wa.me`, computador `web.whatsapp.com`). `WA_JULIAN` = `'573209403776'` (mismo valor que en `index.html`).

---

## Socios inactivos

- **Definición** (`socioInactivo(name, st2, conAdelanto)` en `index.html`): sin préstamos activos (`st2.count === 0`), sin cuotas por girar (`cuotasPorGirar(name)` vacío, incluye las de préstamos ya cerrados) y sin adelantos por recuperar (`conAdelanto`, armado con `adelantosPorRecuperar()`). Si queda algo por girar o un adelanto pendiente, el socio sigue en la lista de activos.
- **`index.html` → Socios (`vSocios`)**: primero los activos (por capital); los inactivos van al final, ordenados por nombre, en la sección plegada "Socios inactivos (N)" (cerrada por defecto; `SOCIOS_INACTIVOS_OPEN` recuerda si se abrió entre `renderApp()`). Socios registrados (`SOCIOS_MAP` o `SOCIOS_PENDIENTES`) **sin ningún préstamo** también tienen tarjeta aquí ("Sin préstamos todavía"). Su tarjeta (`renderSocioCard(..., inactivo=true)`) dice "Sin préstamos activos · N finalizados" y "historial"; al abrirla muestra solo Préstamos finalizados, Giros (con comprobantes), Historial mensual y "Copiar link portal". Sin "Registrar giro", lista de activos, "Total a pagarte", imagen resumen ni botones de WhatsApp. No cuentan en totales ni alertas.
- **`socio.html` (`renderPortal`)**: si el socio no tiene préstamos activos (`soloHistorial`), arriba sale "No tienes préstamos activos actualmente. Aquí está tu historial." y debajo una línea "Invertiste $X en N préstamos · Intereses recibidos: $Y" (capital COP de los finalizados; intereses con la fórmula de "Rendimiento acumulado": `mesesCobrados(mes_comienzo, loanEndMk)` × `int_socio` × `montoCOP`). Se ocultan Tu cartera, Movimiento del mes, Estado del mes, Tu cartera con JiTel, el banner de vencimientos y Tus préstamos. Quedan Mis giros (con 📎 comprobantes) y Préstamos finalizados. El acceso no se restringe: el socio sigue entrando con su cuenta.

---

## Convención Julián

Cuando `socio === 'JULIAN'` e `int_socio === 0`, el préstamo es **directo del propietario** sin socio externo. En estos casos:
- `IS(l) === 0` — no hay pago a socio ni giros
- `IP(l) === IM(l)` — toda la ganancia es propia
- El botón "🏦 Pagué socio" se oculta y la cuota se considera girada (`cuotaGirada`)
- La lógica de notificación WhatsApp lo excluye de los mensajes a socios

**Regla**: siempre usar `isJulianLoan(l)` para esta detección. Nunca comparar `l.socio` o `l.int_socio` directamente en otro lugar.

---

## Funcionalidades implementadas

| Funcionalidad | Descripción técnica |
|---------------|---------------------|
| **Pago unificado** | Registrar pago auto-setea `recibido=true` cuando el periodo es el mes actual |
| **Conciliación in-place** | `conciliBtn()` (solo `recibido`) actualiza DOM y `ST.loans` sin `renderApp()` |
| **Giros** | Ver sección "Giros a socios" |
| **Sumador temporal** | Checkboxes en Cobros acumulan selección; barra flotante muestra total; multi-pago en un click |
| **Paginado imágenes** | `buildSocioImage()` y `buildClienteImage()` generan array de dataUrls (10 filas/página) |
| **Google Drive backup** | OAuth2 via GIS; renovación automática de token cuando quedan <30 min; reintento silencioso × 3; `setInterval` cada 45 min |
| **Mensaje multi-día** | `showMensajeMultidia()` en Cobros |
| **Gráfico histórico SVG** | `vEvolucion()` en Resumen |
| **Actualizar/Extender** | Plazo, mes de inicio (con "Primer cobro" en vivo), socio y tasas; los cambios quedan en `nota` |
| **Primer cobro** | En +Nuevo, texto en vivo "Primer cobro: día D de MES AÑO" (mes siguiente al inicio) |

---

## Firebase

**SDK**: v12.16.0 vía CDN, **capa compat** (`firebase-app-compat/auth-compat/firestore-compat.js`). La capa compat mantiene la API namespaced de v8 (`firebase.initializeApp/auth()/firestore()`, `.collection()`, `.doc()`). Config en `FIREBASE_CONFIG` (proyecto `jitel-capital`).

**Objeto global `FB`**: `{ready, app, auth, db, user, perfil}`. `isAdmin()` = `FB.perfil.rol==='admin'`.

**Arranque (boot)**: IIFE al final del script de `index.html`.
- Si el SDK no carga → `bootLegacyLocal()` (localStorage + cache local de giros, sin login — la app nunca queda inutilizable).
- Si carga → `fbInit()`, gatea con `onAuthStateChanged`: sin sesión → `showLoginScreen()`; admin → `bootData()` (`loadSociosMap` + `loadGiros` + `loadSTAsync` → `startApp`); socio/sin perfil → `showSocioPlaceholder()` (los socios usan `socio.html`).

**Lectura**: `loadSTAsync(cb)` → Firestore primero (`loadFromFirestore`), si vacío/falla usa `loadST()` (localStorage), si nada usa `mkInit()`.

**Escritura**: `saveST()` = `saveLocalOnly()` (siempre) + `fbSyncDebounced()` (solo admin, 1.5s → `fbPushAll()`: **solo los `prestamos/{id}` que cambiaron** + `config/global`, en una transacción con control de versión; luego `pushPortalClientes()`). Nunca bloquea ni lanza.

**Control de versión** (`config/global.version`):
- Al cargar desde la nube, `fbAdoptarNube(data)` guarda la versión leída en `FB_VERSION` (0 si el doc aún no tiene `version`). También guarda en `_fbBase` la huella de cada préstamo (`loanHuella`: JSON con claves ordenadas, sin `socio_email`, más el email que le toca), y en `_fbBaseCfg` la de `currMk/archives/snapshots`.
- `fbPushAll` arma los cambios: préstamos nuevos o con huella distinta, préstamos borrados en este dispositivo, o config distinta. Si no hay ninguno, **no escribe ni sube la versión**. Si hay, hace `runTransaction`: lee `config/global` y:
  - si la versión remota es **mayor** que `FB_VERSION`, o este dispositivo no cargó de la nube (`FB_VERSION === null`) y el doc existe → **no escribe nada**. `fbConflictoVersion()` muestra "⚠️ Hay cambios desde otro dispositivo, recarga…" y recarga los datos de la nube; el cambio local que no se guardó se pierde;
  - si coincide → escribe los préstamos cambiados (hasta 450 en la transacción) y `config/global` con `version + 1`. Actualiza `FB_VERSION` y la base. Si hay más de 450 cambios (p.ej. al importar un backup), el resto va en lotes después de la transacción.
- Un guardado a la vez por dispositivo (`_fbPushing` / `_fbPushAgain`), para que dos guardados seguidos del mismo dispositivo no choquen entre sí.
- Los borrados siguen yendo aparte por `fbDeleteDoc`, pero cuentan como cambio, así que suben la versión.
- La regla de `config/{docId}` exige que cada escritura de `config/global` suba `version` en exactamente 1. Así una pestaña con el código viejo, que escribe sin `version`, queda rechazada. Los borrados de préstamos van aparte con `fbDeleteDoc` (reintento + cola `_pendingDeletes`); los giros con `fbCreateGiro` (ver "Giros").

**Estructura Firestore**:
- `usuarios/{uid}` → `{ perfil: { nombre, rol:'admin'|'socio'|'cliente', socioNombre } }`
- `socios/{code}` → `{ email, nombre, createdAt }` — se crea desde Socios → "+ Nuevo socio" (`showNuevoSocio`) o con `jitelSocioAdd(code, email, NOMBRE)` en consola; alimenta `SOCIOS_MAP` (nombre → email). Un socio con **portal pendiente** tiene `email: null` y `portal_pendiente: true` y va a `SOCIOS_PENDIENTES` (nombre → code), no a `SOCIOS_MAP` (ver "Socio sin correo (portal pendiente)")
- `prestamos/{loanId}` → todos los campos de un loan + `socio_email`
- `giros/{giroId}` → giros a socios (solo creación)
- `config/global` → `{ currMk, archives, snapshots, updatedAt, version }`. `version` sube en 1 en cada guardado (ver "Control de versión")
- `comprobantes/{giroId}` / `comprobantes_idx/{giroId}` → comprobantes de giros (ver "Comprobantes de giros")
- `uso/{YYYY-MM}` → métricas de uso del admin: un campo numérico por acción (ver "Métricas de uso")
- `uso_socios/{uid}` → uso del portal por socio (lo escribe `socio.html`; ver "Uso del portal, comentarios y cambio de correo")
- `comentarios/{id}` → buzón "¿Qué mejorarías?" del portal
- `medios_pago/{code}` → medios de pago del socio (ver "Medios de pago del socio")
- `solicitudes_correo/{code}` → solicitud del socio para cambiar su correo (ver "Correo propio del socio")
- `portal_clientes/dayam` → **copia pública** para `dayam.html`, construida por `buildPortalClienteDoc('DAYAM')` en cada sync. Solo campos no sensibles: `id, dia, capital (COP), pago_mensual (COP), mes_fin, año, mes_comienzo, status, continuacion_de, recibido, pagos:[{periodo, fecha}], cuotas_pendientes:[{periodo, recibido}]`. **Nunca** incluir socio, socio_email, tasas, moneda, tasa_cambio, nota ni cierre_tipo.
- `pagos/{loanId}/pagos/{pagoId}` → copia normalizada creada solo por la migración inicial (no se sincroniza en vivo)

**Reglas de Firestore vigentes** — copia en [`firestore.rules`](firestore.rules).

> Las reglas vigentes se publican a mano en Firebase Console. firestore.rules es una copia de referencia: cualquier cambio debe publicarse en la consola y actualizarse aquí en el mismo commit.

- **Admin** (`isAdmin()`): usuario con sesión cuyo `usuarios/{uid}.perfil.rol == 'admin'`.
- **Mi email** (`esMiEmail(x)`): usuario con sesión cuyo correo del token, **en minúsculas**, es igual a `x`. Por eso `socio_email` y `socios.email` deben guardarse en minúsculas (`SOCIOS_MAP` ya los pasa a minúsculas).

| Ruta | Lectura | Escritura |
|------|---------|-----------|
| `usuarios/{uid}` | el propio usuario (`auth.uid == uid`) o admin | solo admin (nadie puede escribir su propio perfil, para que no pueda darse `rol: 'admin'`) |
| `pagos/{loanId}/pagos/{pagoId}` | admin | admin |
| `config/{docId}` | admin | admin; en `config/global`, crear o actualizar solo con `version` = versión actual + 1 (0 si no tiene) |
| `socios/{code}` | admin, o el socio cuyo `email` es su correo | admin |
| `prestamos/{loanId}` | admin, o el socio cuyo `socio_email` es su correo | admin (crear, editar y borrar) |
| `giros/{giroId}` | admin, o el socio cuyo `socio_email` es su correo | crear, admin; `update` **solo** admin y solo el campo `socio_email` (`affectedKeys().hasOnly(['socio_email'])`, para el cambio de correo); `delete` prohibido |
| `comprobantes/{giroId}` | admin, o el socio cuyo `socio_email` es su correo | crear y actualizar, admin (`imagen` string ≤ 307200 caracteres); `delete` prohibido |
| `comprobantes_idx/{giroId}` | admin, o el socio cuyo `socio_email` es su correo | crear y actualizar, admin; `delete` prohibido |
| `uso/{mes}` | admin | admin |
| `uso_socios/{uid}` | admin | crear/actualizar, el propio socio: `uid == request.auth.uid`, `email` = su correo, campos solo `email, nombre, ultimo_acceso, visitas_total, visitas, dias, acciones`; `delete` prohibido |
| `comentarios/{id}` | admin | crear, el socio con su propio `socio_email`, `texto` 1–1000, `leido == false`, campos solo `socio_email, nombre, texto, creado_en, leido`; `update` admin solo `leido`; `delete` prohibido |
| `medios_pago/{code}` | admin, o el socio cuyo `socios/{code}.email` es su correo (`esSocioDelCodigo`) | admin todo; el socio crear/actualizar solo el suyo: `socio_email` = su correo, campos solo `socio_email, medios, preferido, nota_proximos, actualizado_por, actualizado_en, confirmado`, `medios` lista ≤ 10, `nota_proximos` ≤ 300, `actualizado_por == 'socio'`, `actualizado_en` int y `confirmado == false`; `delete` solo admin |
| `solicitudes_correo/{code}` | admin, o el socio de `socios/{code}` (`esSocioDelCodigo`) | admin todo; el socio crear/actualizar solo la suya: `socio_email` = su correo, campos solo `socio_email, nombre, email_nuevo, creado_en, estado`, `email_nuevo` con formato de correo (≤ 100) y distinto del actual, `creado_en` int, `estado == 'pendiente'`; `delete` el socio solo si está pendiente |
| `portal_clientes/{clienteId}` | **cualquiera, sin sesión** | admin |

Cualquier cambio de código que lea o escriba Firestore debe respetar estas reglas. En particular: desde `socio.html` las consultas a `prestamos`, `giros`, `comprobantes_idx` y `socios` deben filtrar por el correo del socio (`where socio_email == …` / `where email == …`), porque una consulta que pueda devolver documentos ajenos se rechaza completa; en `giros` nunca `delete` y `update` solo de `socio_email` (cambio de correo); y todo lo que se escriba en `portal_clientes` es público.

**Funciones de consola** (expuestas en `window`): `migrarAFirebase()`, `jitelBootstrapAdmin('Julián')`, `jitelSocioAdd(code, email, NOMBRE)`, `showNuevoSocio()`, `showRegalarPrestamo()`, `showRegaloCertificado(lid)`, `showUsoPortal()`, `showCambiarCorreo(NOMBRE)` (también activa el portal de un socio pendiente), `jitelLogout()`.
- `jitelBootstrapAdmin` **ya no funciona con las reglas vigentes**: escribía el propio `usuarios/{uid}` desde un usuario que aún no era admin, y eso ya no está permitido. El admin ya existe; un perfil nuevo se crea desde Firebase Console o con una sesión admin.
- `migrarAFirebase` escribe `config/global` sin `version`, así que la regla vigente la rechaza. Es una herramienta de la migración inicial, que ya se hizo.
- `jitelSocioAdd` guarda el email con `trim()` y `toLowerCase()`, porque las reglas comparan contra el correo de la sesión en minúsculas.

### Alta de socios (`showNuevoSocio`, Socios → "+ Nuevo socio", solo admin)
- Piezas reutilizables (también las usa el titular nuevo del regalo): `validarSocioNuevo(nombre, email, sinCorreo, {titular?})` (local, devuelve `{nombre,email,code,sinCorreo}` o `{err}`), `verificarCodigoSocioLibre(code)` (solo lectura) y `crearSocioFB(v, onPaso)` (Auth + correo, `socios/{code}`, `loadSociosMap`, vincula préstamos, métricas; resuelve `{nombre,email,code,n,resetFallo,sinContinuar}`, rechaza `{jitel}`). `bienvenidaBox(nombre, titulo?)` arma el mensaje de bienvenida con WhatsApp/Copiar.
- Pide **nombre** y **correo**. Valida: nombre no vacío, correo con formato válido, nombre no repetido en `SOCIOS_MAP`, correo no usado por otro socio, y que `socios/{code}` no exista. `code = socioCodeDe(nombre)` (minúsculas, sin tildes ni espacios: "JUAN PABLO" → `juanpablo`).
- **Auth**: crea el usuario con una **segunda app** de Firebase (`authSecundaria()`, `initializeApp(FIREBASE_CONFIG,'altaSocio')`, persistencia `NONE`) para **no cerrar la sesión del admin**; contraseña aleatoria (`passAleatoria`) y luego `sendPasswordResetEmail(email, {url: PORTAL_SOCIO_URL})` con `languageCode='es'` para que el socio defina la suya (correo en español y botón "Continuar" hacia `socio.html` tras crearla). Requiere `jitelcapital.github.io` en Authentication → Configuración → Dominios autorizados; si no está (`auth/unauthorized-continue-uri`), reenvía sin `url` y la pantalla final lo avisa; al final `signOut` de la app secundaria. Si el correo ya existe en Auth (`auth/email-already-in-use`) sigue sin error y igual envía el correo. No crea `usuarios/{uid}`: `socio.html` solo necesita la sesión y `socios.email`.
- **Firestore**: `socios/{code} = {email (minúsculas), nombre (MAYÚSCULAS), createdAt}` (igual que `jitelSocioAdd`) y espera `loadSociosMap()` (devuelve una promesa).
- **Préstamos existentes**: a los de ese socio sin `socio_email` les pone el correo y marca su `_fbBase[id]` con una huella imposible, para que `fbPushAll` los suba aunque su huella no haya cambiado; luego `saveST()`.
- Al terminar muestra el mensaje de bienvenida (`waBienvenidaSocio`: pasos 1) correo de `noreply@jitel-capital.firebaseapp.com`, revisar spam; 2) crear la contraseña, el enlace vence en 1 hora; 3) entrar con correo y contraseña a `PORTAL_SOCIO_URL`) con 📲 WhatsApp / 📋 Copiar. **Sin datos de clientes ni tasas.** Métrica `socio_nuevo`.
- `jitelSocioAdd` se mantiene para la consola (no toca Auth ni préstamos).

### Eliminar socio ("🗑 Eliminar socio", tarjeta de Socios, solo admin)
- Aparece solo si `socioEliminable(nombre)`: está registrado (`SOCIOS_MAP` o `SOCIOS_PENDIENTES`), **ningún préstamo** con ese socio (ni activo ni cerrado) y **ningún giro** en `GIROS` (anulados incluidos). Botón `data-eliminar-socio`.
- `showEliminarSocio(nombre)`: confirmación ("No se puede deshacer"); vuelve a comprobar, consulta `giros where socio == nombre limit 1` en Firestore (si hay, no borra), busca `socios where nombre == nombre` (+ el code de `SOCIOS_PENDIENTES`) y borra esos documentos; recarga `SOCIOS_MAP`. Métrica `socio_eliminado`.
- **Usuario Auth**: no se puede borrar desde el cliente. Si tenía correo, la pantalla final explica: Firebase Console → Authentication → Usuarios → buscar el correo → ⋮ → "Eliminar cuenta", con enlace a la consola (`FIREBASE_CONFIG.projectId`). Sin correo (portal pendiente) no hay nada más que borrar. `uso_socios` no se toca.

### Socio sin correo (portal pendiente)
- **Alta**: en "+ Nuevo socio" (y en "+ Titular nuevo" del paso 1 del regalo, que usa el mismo `showNuevoSocio` en modo provisional y lo crea al guardar el regalo) la casilla **"No tengo su correo todavía"** (`st.sinCorreo`, fila tocable `data-sin-correo`) desactiva el correo; `crearSocioFB` con `sinCorreo` valida que `socios/{code}` no exista y escribe `socios/{code} = {email:null, nombre, createdAt, portal_pendiente:true}`. **Sin usuario Auth ni correo de contraseña**, sin mensaje de bienvenida. Métricas `socio_nuevo` + `socio_sin_correo`.
- **Mapa**: `loadSociosMap` pone los socios sin email en `SOCIOS_PENDIENTES` (nombre → code); `portalPendiente(nombre)`. No entran en `SOCIOS_MAP`, así que `socioEmail()` y `loanToDoc` dan `socio_email: null`: préstamos, giros y comprobantes funcionan normal con `null` (como un socio sin documento). Las reglas ya lo permiten (`esMiEmail(null)` es falso: nadie lo lee salvo el admin) y no cambiaron.
- **Paso 1 del regalo**: la lista incluye `SOCIOS_PENDIENTES` con la marca "⏳ portal pendiente". Un nombre pendiente no se puede volver a crear: el error remite a "✉️ Activar portal".
- **Certificado** (`buildRegaloCertEl`): si `titularSinCorreo(l.socio)` (pendiente, o con Firebase sin correo en `SOCIOS_MAP`; en modo local sin Firebase se asume con portal), el QR va a `waActivarUrl()` = `https://wa.me/<WA_JULIAN>?text=` + "Hola Julian 🎁, quiero activar mi regalo. Mi correo es: " (`WA_ACTIVAR_TXT`), con el título **"Escanea para activar tu portal"** y pasos (escanear → escribir el correo y enviarlo → correo para crear contraseña). El respaldo sin QR muestra `wa.me/<número>`. `waRegaloMsg` cambia el link del portal por ese enlace.
- **`WA_JULIAN`** = `'573209403776'` en `index.html` (certificado) y en `socio.html` (tarjeta para regalar). Mismo valor en los dos.
- **Socios** (tarjeta): "⏳ Portal pendiente: aún no tiene correo" + botón **"✉️ Activar portal"** (`data-activar-portal`) → `showCambiarCorreo(nombre)` en modo `activar` (sin correo viejo): busca `socios/{code}` por código, crea Auth y envía el correo de contraseña (igual que el cambio), pone `socio_email` en **sus giros por nombre** (`where('socio','==',nombre)`, solo los que no tienen correo; **nunca** `where socio_email == null`, que traería giros de otros socios) y en `comprobantes`/`comprobantes_idx` de esos giros que tengan 📎 (`tieneComprobante`), y al final `socios/{code}.update({email, portal_pendiente:false, email_activado_en})`. Local: `SOCIOS_MAP`, quita de `SOCIOS_PENDIENTES`, `GIROS` del socio sin correo y sus préstamos (`_fbBase='__forzar__'`). Muestra `waBienvenidaSocio`. Métrica `socio_portal_activado`. Reintentable como el cambio de correo.
- **Uso del portal**: lista **"Portal pendiente (sin correo)"** con "✉️ Activar portal" por socio.
- **`socio.html` → "¿Olvidaste tu contraseña?"** (enlace bajo el login): usa el correo escrito en el campo (si está vacío o mal escrito, pide escribirlo) y llama `sendPasswordResetEmail(email, {url: PORTAL_URL})` con `languageCode='es'`, con el mismo reintento sin `url` si el dominio no está autorizado. Siempre muestra "Si el correo está registrado, te llegará un enlace… (revisa spam)", exista o no la cuenta y aunque falle (no revela qué correos tienen cuenta).

### Uso del portal, comentarios y cambio de correo
- **`socio.html` → uso** (`usoVisita`, `usoAccion`): tras cargar préstamos y giros, `set(..., {merge:true})` en `uso_socios/{uid}` con `email` (minúsculas), `nombre`, `ultimo_acceso` (serverTimestamp), `visitas_total`, `visitas.{YYYY-MM}` y `dias.{YYYY-MM-DD}` (increment; `dias` sirve para "visitas 30 días"). Acciones por mes en `acciones.{YYYY-MM}.{accion}`: `ver_comprobante` (`verComprobanteSocio`), `cambiar_mes` (pestañas de "Movimiento del mes"), `click_regalar` (tarjeta "🎁 ¿Sabías que puedes regalar tu préstamo?") y `ver_finalizados` (una vez por carga, cuando la tarjeta entra en pantalla, `IntersectionObserver`). Todo en `try/catch` y sin esperar: nunca bloquea. Pie: "Registramos tus visitas para mejorar la plataforma."
- **`socio.html` → buzón** (`buzonCard`, plegado, antes del pie): "💬 ¿Qué mejorarías?" → `comentarios.add({socio_email, nombre, texto (≤1000, COMENT_MAX), creado_en, leido:false})` y confirmación "¡Gracias! Recibimos tu comentario." con "Enviar otro".
- **Admin → "📊 Uso del portal"** (`showUsoPortal`, solo admin con Firebase): lee `uso_socios` y `comentarios` (orden `creado_en` desc, 300). Por socio de `SOCIOS_MAP` (cruce por email): último acceso, visitas 30 días (`visitas30`) y días sin entrar. Listas "Nunca han entrado" y "Más de 30 días sin entrar" con WhatsApp/Copiar de `waRecordatorioPortal` (link, pasos, "¿Olvidaste tu contraseña?"). "💬 Comentarios": no leídos primero, "✓ Marcar leído" (`update({leido:true})`), "Ver también los leídos". Registro desde `USO_PORTAL_DESDE` (2026-12-08): quien entró antes sale como "nunca" hasta su próxima visita. Si las reglas no están publicadas, avisa (`permission-denied`).
- **"✉️ Cambiar correo"** (`showCambiarCorreo(nombre)`, en la tarjeta del socio con correo en `SOCIOS_MAP`): valida formato, que no sea el mismo ni de otro socio y pide confirmación. Orden (reintentable, todo idempotente): busca `socios` por el correo viejo → crea el usuario Auth con el nuevo (`authSecundaria`; `email-already-in-use` sigue) y envía el correo de contraseña en español (mismo reintento sin `url`) → `giros` con `socio_email` viejo → `update({socio_email})` en lotes (`batchEnLotes`) → por cada `comprobantes_idx` del correo viejo, `comprobantes/{id}` y `comprobantes_idx/{id}` → `socios/{code}.update({email, email_anterior, email_cambiado_en})` → local: `SOCIOS_MAP`, `GIROS` (+ `saveGirosLocal`) y préstamos del socio con `_fbBase[id]='__forzar__'` + `saveST()` (fbPushAll sube `socio_email` nuevo). Muestra `waCambioCorreoMsg` y cómo deshabilitar el usuario viejo. `uso_socios` va por uid (el usuario nuevo empieza de cero) y `comentarios` conserva el correo viejo.
- **Usuario Auth viejo**: no se puede deshabilitar desde el navegador. Firebase Console → Authentication → Usuarios → buscar el correo viejo → ⋮ → **Inhabilitar cuenta** (o Borrar). Aunque no se haga, ese correo ya no ve nada: `socio.html` busca `socios` por el correo de la sesión.

### Correo propio del socio (solicitudes y correos compartidos)
- **Por qué**: el portal filtra por `socio_email`. Si dos socios tienen el mismo correo (o uno usa el del admin), cada uno ve en su portal los préstamos y giros del otro. `correoGenerico(nombre)` → `{compartidoCon, esAdmin, txt}` o null (compara `SOCIOS_MAP` y `correoAdmin()` = `FB.user.email`).
- **Avisos (admin)**: banner "✉️ N socios sin correo propio" arriba en Socios (`correoGenericoBanner`, `data-correo-generico-banner`); en la tarjeta, etiqueta "✉️ correo compartido" / "✉️ correo de la app" (`data-correo-generico`) y, al abrirla, el texto del problema + "✉️ Cambiar correo" resaltado. `validarSocioNuevo` y `showCambiarCorreo` rechazan el correo del admin.
- **`showCambiarCorreo(nombre, opts)`** con correo compartido (`compartido`) se acota a ESE socio: `socios/{code}` por `SOCIOS_CODE` (o por correo + nombre), giros `where('socio','==',nombre)` con `socio_email` viejo, comprobantes de esos giros (`tieneComprobante`) y `GIROS` locales solo de ese nombre. Antes movía también los giros/comprobantes del otro socio. Siempre actualiza `medios_pago/{code}.socio_email` si existe. `opts.email` prellena; `opts.solicitud` marca la solicitud `aprobada` al terminar.
- **Solicitud desde el portal** (`socio.html`, pie "✉️ Cambiar mi correo" → `showCambiarCorreoSocio`): correo nuevo + confirmación → `solicitudes_correo/{SOCIO_CODE}.set({socio_email (actual), nombre, email_nuevo, creado_en (ms), estado:'pendiente'})`. Si hay una pendiente la muestra con "Cancelar solicitud" (`delete`); si fue rechazada lo avisa y deja enviar otra. Acción de uso `solicitar_correo`. El socio **no** cambia su correo: solo lo pide.
- **Admin**: `loadSolicitudesCorreo` (onSnapshot, en `loadSociosMap`) → `SOLICITUDES_CORREO`. Campana (`pintarCampana`, `showAlertsModal`): "✉️ <socio> pidió cambiar su correo" → `showSolicitudCorreo(nombre)`: actual → nuevo, aviso si el correo es compartido o si el nuevo ya es de otro socio (no deja aprobar). "Rechazar" → `resolverSolicitudCorreo(code,'rechazada')`; "Aprobar y cambiar" → `showCambiarCorreo(nombre,{email, solicitud})`. En la tarjeta: etiqueta "✉️ pide cambio de correo" y botón "✉️ Revisar solicitud de correo" en lugar de "Cambiar correo". Métrica `solicitud_correo_ver`.

### Métricas de uso (`registrarUso(clave)`)
- Suma 1 al campo `clave` de `uso/{YYYY-MM}` (mes de la fecha del dispositivo, `usoMkHoy`) con `set({clave: FieldValue.increment(1)}, {merge:true})`. Solo si `FB.ready` e `isAdmin()`; claves `[a-z0-9_]`.
- Va **directo a Firestore, sin esperar**: no pasa por `saveST`, no toca `config/global` ni su `version`, y todo va en `try/catch` + `.catch` → nunca rompe ni bloquea la UI. Sin Firebase (`bootLegacyLocal`) no hace nada.
- Claves y dónde se registran: `tab_<id>` (navbar), `nuevo` (abrir +Nuevo), `nuevo_guardado` / `nuevo_guardado_continuacion`, `nuevo_cancelado` (el modal de +Nuevo se cerró o reemplazó sin guardar, vía `_alCerrarModal`), `simulador` (`showCalculadora`), `nuevo_mes` (abrir `showReset`) y `nuevo_mes_confirmado` (`doReset`), `backup_csv` (`exportBackupCSV`), `backup_drive` (`gdriveManualBackup`; el automático no cuenta), `backup_importar`, `whatsapp` (`openWhatsApp`), `imagen` (`showImageViewer`), `giro` / `giro_anulado` (`registrarGiro`), `cerrar_prestamo` y `traspaso` (cierre con `cierre_tipo='traspaso'`), `extender` (guardar Actualizar/Extender), `corregir_periodo` (`corregirPeriodoPago` exitoso), `socio_nuevo` (alta exitosa en `showNuevoSocio`), `socio_sin_correo` (alta con portal pendiente), `socio_portal_activado` ("✉️ Activar portal" exitoso), `socio_eliminado` ("🗑 Eliminar socio" exitoso), `regalo_creado` (asistente "🎁 Regalar préstamo") y `regalo_existente` (además, cuando el regalo es un préstamo que ya existía), `socio_cambio_correo` (`showCambiarCorreo` exitoso).
- `_alCerrarModal`: callback de un solo uso que `closeModal` ejecuta (también cuando `showModal` reemplaza el modal abierto).
- Vista: 🗄️ Backup (`showBackupModal`) → tabla "📈 Uso de la app" (`usoTablaEl`) con los conteos del mes actual y del anterior; etiquetas en `USO_LBL` (las claves sin etiqueta se muestran tal cual).
- Para agregar una métrica nueva: llamar `registrarUso('clave')` y agregar su etiqueta en `USO_LBL`.

**App Check**: desactivado intencionalmente. La seguridad se gestiona con las reglas de Firestore por rol (`firestore.rules`).

---

## Reglas permanentes

1. **No romper la paginación de imágenes** — `buildSocioImage` y `buildClienteImage` ya funcionan correctamente con `MAX_ROWS=10` y el patrón `onDone(dataUrls[])`. No cambiar su firma ni lógica interna salvo indicación explícita.

2. **No tocar la lógica de pagos** — las funciones `IM`, `IS`, `IP`, `aplicarPagoALoan`, `toggleConcil`, `showPaymentConfirm`, el flujo de registro de pagos en Cobros — solo modificar si se indica explícitamente.

3. **`pagado_socio` solo lo pone un giro** — no agregar ningún otro camino que lo marque o desmarque. Los giros nunca se editan ni se borran: se anulan con `anula_a`.

4. **Mantener `isJulianLoan` consistente** — cualquier feature que filtre o trate diferente los préstamos sin socio externo debe usar esta función, no comparaciones directas.

5. **Evitar `renderApp()` en handlers** — llama a re-render completo y colapsa acordeones. Preferir actualización DOM in-place (ver patrón de `conciliBtn`).

6. **ES5 estricto** — sin `const`/`let`, sin arrow functions `=>`, sin template literals `` ` ``, sin spread `...`, sin destructuring. Todo con `var` y funciones nombradas o anónimas clásicas. No declarar `function` dentro de bloques `for`/`if` (usar `var f=function(){}`).

7. **Sin nombres de clientes** en nada que vea un socio (`socio.html`, imágenes y mensajes de socio), ni datos sensibles en `portal_clientes/dayam`.

8. **Un solo commit al final** — nunca commits intermedios durante una sesión de cambios múltiples. Mensaje de commit descriptivo en español o inglés técnico.

9. **`git push` al finalizar cada tarea** — confirmar push exitoso antes de reportar la tarea como completada.

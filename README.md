# Sistema de Inventario TI — Agencias (Equipos, Impresoras y Periféricos)

Sistema web de gestión y analítica ejecutiva para el inventario tecnológico de agencias, construido íntegramente sobre **Google Apps Script (`.gs`)**, **HTML5 / CSS3 / JavaScript** (`Dashboard.html`) y **Chart.js**, utilizando un libro de **Google Sheets** como base de datos en vivo.

---

## Tabla de Contenidos

1. [Arquitectura y Stack](#arquitectura-y-stack)
2. [Estructura del Proyecto](#estructura-del-proyecto)
3. [Estructura del Libro de Google Sheets](#estructura-del-libro-de-google-sheets)
4. [Reglas de Negocio y Conteo](#reglas-de-negocio-y-conteo)
5. [Backend en Google Apps Script (`Code.gs`)](#backend-en-google-apps-script-codegs)
6. [Frontend (`Dashboard.html`)](#frontend-dashboardhtml)
7. [Instalación y Despliegue en Google Apps Script](#instalación-y-despliegue-en-google-apps-script)

---

## Arquitectura y Stack

- **Base de Datos:** Google Sheets (`SPREADSHEET_ID: '1pTHgSDm-h25oQ9WjvFANxqR_WAMNV5eeJDWSMUFj0rE'`).
- **Backend:** Google Apps Script (`.gs`) usando `SpreadsheetApp`, `HtmlService`, `LockService`, `Utilities` y `Session`.
- **Frontend:** HTML5, CSS3 (variables CSS para tema oscuro/claro) y JavaScript puro (`google.script.run`) en un único archivo `Dashboard.html`.
- **Visualización de Datos:** Chart.js `4.4.1` (cargado vía CDN) con plugin personalizado para totales centrales en gráficas de dona.
- **Modos de ejecución:**
  - Modal embebido dentro de Google Sheets (`abrirDashboard()` — `1340 x 780 px`).
  - Aplicación Web independiente (`doGet()` con `XFrameOptionsMode.ALLOWALL`).

---

## Estructura del Proyecto

Dentro del proyecto de Google Apps Script (Extensiones > Apps Script):

```text
Proyecto Apps Script/
├── Code.gs            # Lógica de lectura, parseo, sincronización de hojas, CRUD y API para el frontend
└── Dashboard.html     # Interfaz ejecutiva (HTML + CSS + JS + Chart.js)
```

---

## Estructura del Libro de Google Sheets

### Hojas fuente (por analista)
El sistema consolida automáticamente los datos desde tres hojas de trabajo:
- `Paola Rondon`
- `Andri Carrero`
- `Richard Moncada`

### Hojas sincronizadas automáticamente
- `Resumen ejecutivo`: Contiene dos tablas enlazadas mediante fórmulas dinámicas (`COUNTIF`, `SUMIF`, `COUNTA`, `COUNTIFS`, `IFERROR`):
  1. **Resumen por Analista** (filas `4` a `6` + fila `TOTAL GENERAL`).
  2. **Detalle por Agencia** (registros, PCs registradas, ESET/WSUS al día, sin confirmar y porcentajes de cobertura).
- `Buscador`: Consolida todas las filas de los 3 analistas a partir de la fila `7` usando fórmulas de referencia cruzada hacia `A:N` y una columna de coincidencia contra la celda `$B$3`.

### Formato esperado en cada hoja de analista (Columnas `A:N`)

Cada bloque de agencia comienza a partir de la fila 3 con:
1. **Banner de agencia:** Texto que inicia con `Agencia ...` (o cuya fila siguiente tiene `# AG.` en la columna `A`). Al sincronizar, se actualiza con el formato `Agencia XX - Nombre  (N registros)`.
2. **Fila de encabezados:** `# AG.` en la columna `A`.
3. **Filas de registros** (o fila `Sin registros` / `Sin equipos...` si la agencia aún no posee equipos).

| Columna | Campo en Hoja | Índice en `values` | Descripción |
| :--- | :--- | :--- | :--- |
| `A` | `# AG.` | `1` | Número de agencia (`values[0]` almacena el nombre del banner de agencia) |
| `B` | `BS` | `2` | Código BS |
| `C` | `CARGO` | `3` | Cargo del puesto |
| `D` | `EMPLEADO` | `4` | Nombre del colaborador |
| `E` | `NOMBRE PC` | `5` | Hostname del equipo |
| `F` | `SERIAL PC` | `6` | Serial de la PC (validado como único en todo el libro) |
| `G` | `ESTATUS ESET` | `7` | Estado ESET (`Activo`, `Actualizado`, `Pendiente`, `Inactivo`, `N/A`) |
| `H` | `ESTATUS WSUS` | `8` | Estado WSUS (`Activo`, `Actualizado`, `Pendiente`, `Inactivo`, `N/A`) |
| `I` | `IP ZC300` | `9` | Dirección IP de impresora Zebra ZC300 |
| `J` | `IMP. LÁSER` | `10` | Impresora láser compartida (Canon / Ricoh) |
| `K` | `OLIVETTI` | `11` | Modelo de impresora Olivetti |
| `L` | `SERIAL OLIVETTI` | `12` | Serial de impresora Olivetti |
| `M` | `TCASH` | `13` | Dispositivo TCASH |
| `N` | `EVOLIS` | `14` | Impresora Evolis |

---

## Reglas de Negocio y Conteo

1. **Valores activos (`esValorActivo_`):** Se excluyen valores vacíos y textos negativos como `no`, `n/a`, `-`, `0`, `x`, `xx`, `no posee`, `ninguno`, `ninguna` (insensible a acentos y mayúsculas).
2. **Conteo de PCs:** Una fila suma `1` PC si `NOMBRE PC` o `SERIAL PC` tiene valor activo.
3. **Conteo de Impresoras y Periféricos (`analizarActivosFila_`):**
   - **Individuales (`Olivetti`, `ZC300`, `Evolis`, `TCASH`):** Se cuentan por cada fila donde estén activos. Para `Evolis`, si el valor tiene formato IPv4 (`^\d{1,3}(\.\d{1,3}){3}$`) no se contabiliza como impresora Evolis salvo que la cabecera/valor indique explícitamente `evolis` o `si`.
   - **Impresora Láser compartida:** Se contabiliza **máximo 1 unidad por agencia**, sin importar en cuántas filas de esa misma agencia aparezca registrada.
4. **Cobertura ESET / WSUS (`esEstadoOk_`):** Se consideran al día los valores `Activo` o `Actualizado`.
5. **Auditoría automática:** El backend detecta `PC sin Serial`, `Puesto sin PC asignada` y `Serial PC Duplicado` entre las 3 hojas.
6. **Categorización de Cargos:** Agrupa los puestos en `Gerencia`, `Contador`, `Ejecutivo`, `Caja / Taquilla`, `Especialista / VP` y `Otros`.

---

## Backend en Google Apps Script (`Code.gs`)

### Triggers y Menú
- `onOpen()`: Agrega el menú **🖥️ Inventario TI** en la barra superior de Google Sheets con las opciones:
  - `📊 Abrir Dashboard Ejecutivo` (`abrirDashboard`)
  - `🔄 Sincronizar Resumen y Buscador` (`sincronizarTodo`)
- `onEdit(e)`: Al editar manualmente las columnas `G` (7, ESET) o `H` (8, WSUS) desde la fila `5` en adelante en cualquiera de las hojas de analistas, aplica automáticamente fondo verde (`#C6EFCE`) si el estado es `Activo`/`Actualizado` o restaura el color zebra (`#F3F7FA` / `#FFFFFF`).

### Funciones API expuestas a `Dashboard.html`
- `apiObtenerEstadoCompleto()`: Parsea las hojas de analistas y devuelve KPIs, resumen por agencia, conteo por cargo, alertas y lista completa de registros.
- `apiGuardarRegistro(form)`:
  - Utiliza `LockService.getScriptLock()` (`waitLock(10000)`) para evitar colisiones concurrentes.
  - Verifica que el `Serial PC` no esté duplicado en otra fila u hoja.
  - Si la agencia ya existe, escribe automáticamente en la hoja del analista propietario; si se edita y cambia de analista, elimina la fila anterior y reubica el registro.
  - Reutiliza filas marcadas como `Sin registros`/`Sin equipos` (descombinando celdas) o filas vacías preexistentes; si no hay espacio, inserta una nueva fila después de `lastDataRow`. Si la agencia es nueva, crea su bloque completo (banner `#34517C` + encabezados `#E8F4FA` + fila).
  - Aplica formato zebra y resaltado `#C6EFCE` en ESET/WSUS, ejecuta `sincronizarTodo()` y retorna el estado actualizado.
- `apiEliminarRegistro(analista, rowNumber)`: Valida la hoja y fila (`>= 5`), elimina la fila con `sh.deleteRow(r)`, ejecuta `sincronizarTodo()` y retorna el estado actualizado.
- `apiSincronizarHojas()`: Ejecuta `sincronizarTodo()` y retorna el estado actualizado.

---

## Frontend (`Dashboard.html`)

- **Temas Oscuro / Claro:** Basado en atributo `data-theme="dark" | "light"` con variables CSS y actualización reactiva de las gráficas de Chart.js.
- **Vistas principales:**
  - `Panel Principal`: 4 KPIs clicables, gráfica lineal *PCs vs Impresoras por Agencia* con filtro por analista (`Todas`, `Paola`, `Andri`, `Richard`), listado *Top Agencias por Equipos*, dona *Puestos por Cargo* y dona *Desglose de Impresoras y Periféricos*.
  - `Por Agencia`: Tabla consolidada por agencia con acceso al detalle de cada sucursal.
  - `Todos los Equipos`: Tabla general sin scroll horizontal, columna opcional `Ver ESET / WSUS`, copiado en 1 clic sobre `BS` y `Nombre PC` (con respaldo `execCommand('copy')` para entornos iframe) y botones de edición/eliminación.
- **Modales interactivos:**
  - `modalDetalle`: Desglose dinámico para todos los equipos, solo PCs, impresoras por tipo (`Láser`, `Olivetti`, `ZC300`, `Evolis`), `TCASH`, directorio de agencias, ficha de agencia y ficha individual de registro, con buscador interno.
  - `modalForm`: Creación y edición de registros con `<datalist>` de agencias, sincronización automática de analista según la agencia seleccionada y precarga de `# Agencia` y `BS` al agregar desde una agencia existente.
- **Exportación:** Botón `⬇ Exportar CSV` que genera un archivo `Inventario_TI_YYYY-MM-DD.csv` con codificación UTF-8 BOM.

---

## Instalación y Despliegue en Google Apps Script

1. Abre el libro de Google Sheets correspondiente (`1pTHgSDm-h25oQ9WjvFANxqR_WAMNV5eeJDWSMUFj0rE`).
2. Ve a **Extensiones > Apps Script**.
3. Asegúrate de tener dos archivos en el proyecto:
   - `Code.gs` con el código del backend.
   - `Dashboard.html` (Archivo HTML) con el código de la interfaz.
4. Verifica que en `APP_CONFIG.ANALYST_SHEETS` coincidan exactamente los nombres de las pestañas de los analistas (`Paola Rondon`, `Andri Carrero`, `Richard Moncada`), así como `Buscador` y `Resumen ejecutivo`.
5. Guarda los cambios (`Ctrl + S`).
6. Para usar el dashboard dentro del libro, recarga la hoja de cálculo y abre **🖥️ Inventario TI > 📊 Abrir Dashboard Ejecutivo** (la primera vez Google solicitará autorizar los permisos del script sobre la hoja de cálculo).
7. Para publicar como aplicación web independiente:
   - Haz clic en **Implementar > Nueva implementación**.
   - Selecciona tipo **Aplicación web**.
   - Configura quién ejecuta la aplicación y quién tiene acceso según las políticas de tu organización, y haz clic en **Implementar**.

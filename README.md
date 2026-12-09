# Planilla de Seguimiento — LENGUAS OTRAS: INGLÉS — 1° AÑO

Aplicación web estática (HTML5, CSS3 y JavaScript ES Modules, sin frameworks ni pasos de compilación) pensada para reemplazar planillas rígidas de Excel/Google Sheets por una interfaz ágil con chips de colores, selector múltiple de contenidos conceptuales, vista resumen automática y sincronización segura con Google Drive.

---

## Cómo ejecutar la aplicación

Al usar módulos de JavaScript (`type="module"`), debe abrirse desde un servidor HTTP estático (no con doble clic directo sobre `index.html`):

- **Con VS Code:** instalá la extensión **Live Server** y hacé clic en **Go Live** sobre `index.html`.
- **Con Node.js (`npx serve`):**
  ```bash
  cd planilla-ingles-app
  npx serve .
  ```
- **Con Python:**
  ```bash
  cd planilla-ingles-app
  python -m http.server 8080
  ```
- **En producción gratuita:** subí la carpeta directamente a **GitHub Pages**, **Vercel** o **Netlify** sin ninguna configuración de build.

---

## Estructura del proyecto

```text
planilla-ingles-app/
├── index.html       # Estructura principal y modales
├── styles.css       # Estilos, grilla fija, chips de colores y diseño responsive
├── js/
│   ├── data.js      # Catálogos, 15 contenidos conceptuales, colores y datos iniciales
│   ├── store.js     # Estado, localStorage, exportar/importar JSON y CSV
│   ├── driveSync.js # Integración Google Identity Services + Drive API v3 (drive.file)
│   ├── ui.js        # Renderizado de grilla, popovers, contenidos y vista resumen
│   └── app.js       # Controlador principal y eventos
└── README.md        # Esta guía
```

---

## Cómo crear tu Client ID en Google Cloud y conectar Google Drive

La app utiliza el scope mínimo seguro **`https://www.googleapis.com/auth/drive.file`**, lo que significa que **solo puede leer y modificar el archivo único `planilla_seguimiento_ingles_1ro.json` creado por la propia app** (nunca accede al resto de tu Google Drive).

### Paso 1: Crear un proyecto en Google Cloud
1. Ingresá a [Google Cloud Console](https://console.cloud.google.com/).
2. Arriba a la izquierda, hacé clic en el selector de proyectos y elegí **Proyecto nuevo** (por ejemplo: `Planilla Ingles`).

### Paso 2: Habilitar Google Drive API
1. En el menú lateral, andá a **API y servicios → Biblioteca**.
2. Buscá **Google Drive API** y hacé clic en **Habilitar**.

### Paso 3: Configurar la pantalla de consentimiento OAuth
1. Andá a **Google Auth Platform → Público** (o **API y servicios → Pantalla de consentimiento de OAuth**).
2. Elegí tipo de usuario **Externo** y completá:
   - **Nombre de la app:** `Planilla de Seguimiento Inglés 1° Año`
   - **Correo de asistencia** y **Correo del desarrollador:** tu cuenta de Gmail.
3. En la sección **Usuarios de prueba**, agregá tu propia dirección de Gmail (mientras la app esté en modo *Pruebas*, solo los correos agregados aquí podrán iniciar sesión sin verificación pública).
4. En **Permisos (Scopes)**, podés agregar `.../auth/drive.file` (opcional; la app también lo solicita al iniciar sesión).

### Paso 4: Crear el ID de cliente OAuth (Client ID)
1. Andá a **API y servicios → Credenciales → + Crear credenciales → ID de cliente de OAuth**.
2. Seleccioná tipo de aplicación: **Aplicación web**.
3. En **Orígenes de JavaScript autorizados**, agregá la URL exacta desde donde abrís la app, por ejemplo:
   - `http://localhost:5500` (Live Server)
   - `http://localhost:3000` (`npx serve`)
   - `http://localhost:8080` (`python -m http.server`)
   - `https://tu-usuario.github.io` o `https://tu-proyecto.vercel.app` (cuando la publiques)
   > **Importante:** no incluyas barra final `/` ni ruta de subcarpeta en el origen (solo protocolo + dominio + puerto).
4. Hacé clic en **Crear** y copiá el **ID de cliente** (termina en `.apps.googleusercontent.com`).

### Paso 5: Pegar el Client ID en la aplicación
Tenés dos opciones:
- **Desde la interfaz (recomendado):** hacé clic en el botón **⚙️** junto a **Conectar Google Drive**, pegá el Client ID y guardá. Luego presioná **Conectar Google Drive**.
- **Fijo en el código:** abrí `js/driveSync.js` y pegá tu Client ID dentro de `DEFAULT_GOOGLE_CLIENT_ID = 'TU_CLIENT_ID_AQUI'`.

---

## Respaldo triple de seguridad

1. **Automático local (`localStorage`):** cada clic se guarda al instante en tu navegador.
2. **Google Drive:** autoguardado automático 3 segundos después de cada cambio cuando la sesión está conectada, con detección básica de conflictos si el archivo en Drive es más reciente.
3. **Respaldo offline (`.json` y `.csv`):** desde el botón **Respaldo / CSV** podés descargar una copia completa en `.json` (para guardar o importar en otra computadora) o exportar el curso actual a `.csv` compatible con Excel y Google Sheets.

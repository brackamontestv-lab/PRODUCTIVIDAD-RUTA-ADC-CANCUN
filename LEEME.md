# Liquidaciones de ruta

App web (PWA) para controlar los movimientos diarios de equipo en comodato por ruta en 7 CEDIS: Cancún, Playa del Carmen, Cozumel, Carrillo Puerto, Tizimín, Valladolid y Chetumal.

- **Frontend:** `index.html` en GitHub Pages, instalable en el celular (Agregar a pantalla de inicio).
- **Backend:** Google Apps Script con Google Sheets como base de datos y Google Drive para las fotos.
- **Acceso:** cada CEDIS tiene una clave de capturista (todas las estaciones de su CEDIS) y una de operador (solo Liquidación). El administrador entra con su PIN y ve los 7 CEDIS y los catálogos.

## Archivos de este repositorio

| Archivo | Para qué |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Permite instalarla y abrirla sin señal. Cambia `VERSION` cada vez que actualices `index.html` |
| `manifest.json`, `icon-192.png`, `icon-512.png` | Instalación como app |
| `logo.png` | Logo de la pantalla de acceso (opcional) |

`Code.gs` **no** va en este repositorio: es público y el backend se pega solo en Apps Script. Las claves y el PIN tampoco se publican.

## Instalación (una sola vez)

1. **Hoja de Google:** crea una hoja nueva en Drive, por ejemplo "Liquidaciones de ruta".
2. **Apps Script:** en la hoja, Extensiones → Apps Script. Borra lo que trae, pega `Code.gs` y guarda.
3. **PIN de administrador:** ⚙️ Configuración del proyecto → Propiedades del script → Agregar → `ADMIN_PIN` con tu PIN.
4. **Inicializar:** en el editor elige la función `inicializar` → Ejecutar → acepta los permisos (Hojas y Drive). Crea las pestañas Rutas, OMEs, Folios, Claves y Catalogo, y la carpeta de fotos en Drive.
5. **Publicar:** Implementar → Nueva implementación → tipo Aplicación web → Ejecutar como: Yo → Quién tiene acceso: Cualquier usuario → Implementar. Copia la URL que termina en `/exec`.
6. **Conectar:** en `index.html`, pega esa URL en `CONFIG.API_URL` (entre las comillas) y sube el archivo a GitHub.
7. **GitHub Pages:** Settings → Pages → Branch `main` / root → Save.
8. **Claves:** abre la pestaña **Claves** de la hoja. Ahí está la clave de capturista y de operador de cada CEDIS (se generan solas). Puedes cambiarlas, pero las dos de un CEDIS deben ser distintas.
9. **Catálogos:** entra a la app como Administrador → Catálogos → captura unidades (`No. unidad | Placas`) e instaladores de cada CEDIS.

Cada vez que cambies `Code.gs`: Implementar → Gestionar implementaciones → ✏️ Editar → Versión: Nueva versión → Implementar. La URL no cambia.

## Modo prueba

Si `CONFIG.API_URL` está vacía, la app funciona sin servidor y guarda todo solo en ese navegador. Claves de prueba: capturista `1111`, operador `2222`, administrador `0000`.

## Dónde quedan los datos

- **Rutas:** una fila por unidad por día con la ruta completa (OMEs, vales, liquidación). Es la base de la app: no la edites a mano.
- **OMEs:** una fila por OME con estado, horas, GPS, fotos y folios. Se rehace sola en cada guardado. Es la que conviene filtrar o descargar.
- **Folios:** último consecutivo de VS, VE y LQ por CEDIS.
- **Fotos:** Drive → "Liquidaciones de ruta - Fotos" → fecha → CEDIS. Cada foto queda con liga de solo lectura para que la app muestre la miniatura.

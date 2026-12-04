# Punto Exacto – APK de pruebas

Proyecto listo para generar el APK de pruebas de **Punto Exacto** (Ficción & Fantasía Studios) con GitHub Actions. No necesitas instalar nada en tu computadora.

## Qué contiene
- `www/index.html` → el juego completo (un solo archivo, funciona sin internet).
- `capacitor.config.json` y `package.json` → configuración de la app (nombre "Punto Exacto", id `com.ficcionyfantasia.puntoexacto`).
- `assets/` → ícono y pantalla de inicio (se convierten solos a todos los tamaños de Android).
- `.github/workflows/build-apk.yml` → la receta que compila el APK en los servidores de GitHub.

## Paso 1: subirlo a GitHub
1. Entra a https://github.com/new, ponle un nombre (por ejemplo `punto-exacto`) y crea el repositorio (puede ser privado).
2. Descomprime este .zip. En el repositorio nuevo toca **uploading an existing file** y arrastra **todo el contenido** de la carpeta (`www`, `assets`, `.github`, `package.json`, `capacitor.config.json`, `.gitignore`, `README.md`). Toca **Commit changes**.
3. Revisa que exista la ruta `.github/workflows/build-apk.yml`. Si tu sistema no dejó subir la carpeta oculta `.github`, créala a mano: **Add file → Create new file**, escribe `.github/workflows/build-apk.yml` como nombre y pega el contenido del archivo `build-apk.yml` que va aparte.

## Paso 2: generar el APK
1. Ve a la pestaña **Actions**. Se ejecuta solo al subir los archivos; si no, toca **Generar APK de pruebas - Punto Exacto → Run workflow**.
2. Espera unos 6 a 10 minutos (círculo amarillo = trabajando, palomita verde = listo).

## Paso 3: instalarlo en el teléfono
1. Abre la ejecución terminada, baja a **Artifacts** y descarga `punto-exacto-apk-pruebas` (viene en .zip).
2. Descomprímelo y pasa `app-debug.apk` al teléfono Android.
3. Ábrelo y permite instalar desde "orígenes desconocidos" cuando el teléfono lo pida.

## Cómo actualizar el juego después
Reemplaza `www/index.html` en GitHub (Add file → Upload files) y haz commit. El APK se genera de nuevo solo.

## Notas
- El APK es de **depuración**: sirve para pruebas, no para Google Play. Para publicar se necesita un paquete firmado (AAB); cuando llegues a ese punto se agrega al mismo flujo.
- La app queda **solo en vertical** y con **permiso de vibración**.
- Si el flujo falla, entra a la ejecución fallida, abre el paso en rojo y copia el mensaje de error; con eso se corrige.

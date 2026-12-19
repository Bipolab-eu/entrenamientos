# Entrenamientos

Una app para ver tus entrenamientos de Garmin en tu ordenador. Importa tus archivos `.fit` y verás cada actividad con su distancia, ritmo, frecuencia cardiaca, el tiempo en cada zona, gráficas y el mapa del recorrido.

Tus datos se quedan en tu ordenador: la app no los envía a ningún sitio.

## Descargar

Descarga la última versión en **[Releases](https://github.com/Bipolab-eu/entrenamientos/releases/latest)**:

| Sistema | Archivo |
|---|---|
| Mac (Intel y Apple Silicon) | `Entrenamientos-x.y.z-mac.dmg` |
| Windows 10 y 11 (64 bits) | `Entrenamientos-x.y.z-windows.exe` |

## Instalar en Mac

1. Abre el archivo `.dmg` descargado y arrastra **Entrenamientos** a la carpeta **Aplicaciones**.
2. Abre la app desde Aplicaciones. La primera vez, macOS dirá que no puede comprobar que la app esté libre de software malicioso, porque la app no está firmada por Apple. Pulsa **Aceptar** (o **Hecho**).
3. Ve a **Ajustes del Sistema → Privacidad y seguridad**. Baja hasta el final: verás un mensaje sobre «Entrenamientos». Pulsa **Abrir igualmente** y confirma con tu contraseña.
4. Vuelve a abrir la app y pulsa **Abrir**.

Solo hay que hacerlo la primera vez.

> Si al abrirla aparece «Entrenamientos está dañado y no puede abrirse», abre la app **Terminal** y ejecuta:
> ```
> xattr -cr /Applications/Entrenamientos.app
> ```
> y vuelve a abrirla.

## Instalar en Windows

1. Ejecuta el archivo `.exe` descargado.
2. Windows mostrará «Windows protegió su PC», porque la app no tiene firma digital. Pulsa **Más información** y después **Ejecutar de todas formas**.
3. Sigue el asistente de instalación.

## Cómo se usa

1. Descarga tus actividades de **Garmin Connect** (web): abre una actividad → icono ⚙️ → **Exportar archivo original**. Se descarga un `.zip`; descomprímelo para obtener el archivo `.fit`.
2. Importa el `.fit` en la app de cualquiera de estas formas:
   - arrástralo a la ventana;
   - pulsa **Importar actividad**;
   - o cópialo en la carpeta **Documentos/Entrenamientos FIT**: lo que pongas ahí se importa solo.
3. Para afinar las zonas de frecuencia cardiaca, escribe tu FC máxima en la casilla que hay debajo de la cinta de zonas.

Los archivos repetidos no se duplican.

## Preguntas frecuentes

**¿Dónde se guardan mis datos?**
En Mac, en `~/Library/Application Support/Entrenamientos/`. En Windows, en `%APPDATA%\Entrenamientos\`. Desde el menú **Archivo → Mostrar la base de datos** puedes abrir esa carpeta.

**¿Necesito internet?**
No, salvo para el fondo del mapa (las calles), que viene de OpenStreetMap, y para comprobar si hay versiones nuevas.

**¿Cómo actualizo la app?**
Desde la versión 1.1, la app te avisa con una barra en la parte de arriba cuando hay una versión nueva. Pulsa **Descargar** e instálala igual que la primera vez; tus entrenamientos se conservan. También puedes comprobarlo a mano en el menú **Entrenamientos → Buscar actualizaciones…** (Mac) o **Ayuda → Buscar actualizaciones…** (Windows). Para comprobarlo, la app solo consulta GitHub; no envía ningún dato tuyo.

**¿Cómo desinstalo la app?**
Al desinstalar se borran la app **y todos tus datos** (entrenamientos importados y ajustes). No se puede deshacer.

- **Mac:** usa el menú **Entrenamientos → Desinstalar Entrenamientos…**. La app se mueve a la Papelera y se borran tus datos. Si marcas la casilla, se borran también los archivos `.fit` de la carpeta vigilada; si no, se conservan.
  > Importante: si en lugar de eso arrastras la app a la Papelera, macOS no avisa a la app y **tus datos se quedan** en `~/Library/Application Support/Entrenamientos/`. Para borrarlos, borra esa carpeta a mano (en el Finder: **Ir → Ir a la carpeta…** y pega la ruta).
- **Windows:** desde **Configuración → Aplicaciones → Entrenamientos → Desinstalar**, o desde el menú **Ayuda → Desinstalar Entrenamientos…** de la app.

En los dos casos, los archivos `.fit` de la carpeta vigilada se conservan (en Mac, salvo que marques la casilla), y la carpeta *Documentos/Entrenamientos FIT* se borra solo si está vacía.

Al **actualizar** a una versión nueva no se borra nada.

## Licencia

© 2026 Bentagai Umpiérrez. Todos los derechos reservados. Puedes usar la app gratis para uso personal; no está permitido copiarla, modificarla ni redistribuirla. Consulta el archivo de licencia incluido en la app.

# Kairo

Grabador de clips para juegos en Windows. Graba en segundo plano y, al pulsar una tecla (F8), guarda los últimos segundos de tu partida. Trae una biblioteca, un editor rápido, "Copiar para Discord", sesiones completas, el audio de cada app en su pista y "Pulsar para hablar".

## Instalar

1. Entra en la [última versión](https://github.com/Dolath/kairo-releases/releases/latest) y descarga `Kairo_X.Y.Z_x64-setup.exe`. Los otros archivos (`.sig` y `latest.json`) son para las actualizaciones; no hace falta bajarlos.
2. Ábrelo. Puede que Windows diga **"Windows protegió su PC"**: el instalador no está firmado con un certificado de pago. Pulsa **"Más información"** y luego **"Ejecutar de todas formas"**.
3. Kairo se instala solo para tu usuario, sin pedir permisos de administrador, y arranca con Windows en la bandeja.

**Actualizaciones:** Kairo busca versiones nuevas al abrirse, como mucho una vez al día. Cuando hay una, te avisa y la instalas con **"Actualizar"**, desde la bandeja o desde Ajustes → Apariencia → Kairo. Cada versión va firmada, y Kairo no instala nada cuya firma no sea la suya.

**Requisitos:** Windows 10 (versión 2004 o posterior) u 11, de 64 bits.

**Si tienes la protección contra ransomware de Windows encendida**, Kairo no puede guardar en Vídeos. Guarda tus clips en `C:\Users\<tú>\Kairo` y te lo avisa. Puedes cambiar la carpeta en Ajustes.

## Licencias

Kairo: © 2026 Dolath. Todos los derechos reservados.

Kairo incluye código y programas de terceros, con sus licencias (textos completos en [`licencias/`](licencias/)):

- **Motor de grabación y partes de la interfaz**, de [iKoch](https://github.com/its-lemon/iKoch), de its-lemon. Licencia MIT ([`licencias/iKoch-MIT.txt`](licencias/iKoch-MIT.txt)).
- **FFmpeg 9.1**, compilación "essentials" de [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), que va dentro del instalador como programa aparte (`ffmpeg.exe` y `ffprobe.exe`). Licencia GPL v3 ([`licencias/FFmpeg-GPL-3.0.txt`](licencias/FFmpeg-GPL-3.0.txt)). Su código fuente está en [ffmpeg.org](https://ffmpeg.org/download.html) (versión 9.1); el de las bibliotecas de esta compilación, en la página de gyan.dev.

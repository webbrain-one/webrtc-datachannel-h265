# Canal de datos WebRTC H265

Este proyecto es un ejemplo de cómo utilizar canales de datos WebRTC para transmitir video en formato H.265 (HEVC) entre navegadores web. Incluye un servidor de señalización básico y clientes que demuestran la creación y gestión de canales de datos para el intercambio de datos de video.

## Características

- Implementación de canales de datos WebRTC para la transmisión de video en formato H.265.
- Servidor de señalización simple para la negociación de pares.
- Cliente navegador que crea y gestiona canales de datos para la transmisión de video.
- Uso de la API de MediaStream y RTCPeerConnection de WebRTC.

## Requisitos

- Nodo.js
- npm
- Navegador web compatible con WebRTC (Chrome, Firefox, Edge, Safari)

## Instalación

1. Clona este repositorio:
   ```
   git clone https://github.com/tuusuario/webrtc-datachannel-h265.git
   ```

2. Navega al directorio del proyecto:
   ```
   cd webrtc-datachannel-h265
   ```

3. Instala las dependencias:
   ```
   npm install
   ```

## Uso

1. Inicia el servidor de señalización:
   ```
   node server.js
   ```

2. Abre la página web en dos ventanas de navegador diferentes:
   ```
   http://localhost:3000
   ```

3. Selecciona la resolución y el formato de video deseados, y haz clic en "Crear conexión".

4. Copia el ID de conexión y pégalo en la segunda ventana del navegador.

5. Establece la conexión y comienza a transmitir video en formato H.265.

## Notas

- Esta es una implementación básica y puede requerir ajustes para su uso en producción.
- El servidor de señalización es minimalista y no está diseñado para ser escalable.
- Asegúrate de que ambos navegadores sean compatibles con WebRTC y canales de datos.

## Contribuciones

Siéntete libre de contribuir a este proyecto. Por favor, sigue las buenas prácticas de GitHub y crea un fork del repositorio, realiza tus cambios y envía un pull request.

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo LICENSE para obtener más detalles.

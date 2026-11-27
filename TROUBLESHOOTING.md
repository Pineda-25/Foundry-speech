# Guía de Solución de Problemas de Audio

### 1. El micrófono no es detectado en Windows
Verifica los dispositivos DirectShow disponibles en tu sistema ejecutando:
```bash
ffmpeg -list_devices true -f dshow -i dummy
```
Copia el nombre exacto de tu micrófono de la lista y actualiza `MIC_DEVICE` en el archivo `.env`.

### 2. Permisos de Micrófono en Windows
Asegúrate de que las aplicaciones de escritorio y la terminal tengan acceso al micrófono:
`Configuración de Windows > Privacidad y seguridad > Micrófono > Permitir que las aplicaciones de escritorio accedan al micrófono`.

### 3. Frecuencia de muestreo requerida por Azure
Azure Cognitive Services Speech SDK requiere audio PCM mono a 16 kHz (16 bits). Los comandos de FFmpeg ya incluyen `-ar 16000 -ac 1 -f s16le` para realizar esta conversión automáticamente.

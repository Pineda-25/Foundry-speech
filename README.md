# Foundry-speech 🎙️

Proyecto interactivo para procesamiento de voz utilizando **Azure Cognitive Services Speech SDK** y **FFmpeg** en Node.js.

## 🚀 Características

- **Síntesis de voz (Text to Speech - TTS)**: Genera archivos de audio WAV a partir de texto (`genera-wav.js`).
- **Transcripción de archivos de audio (Speech to Text - STT)**: Lee archivos WAV y transcribe el audio a texto continuo (`leer-wav.js`).
- **Reconocimiento en tiempo real**: Captura audio del micrófono usando FFmpeg (DirectShow) y transcribe el habla en directo (`deteccion.js`).
- **Evaluación de pronunciación en inglés**: Evalúa precisión, fluidez, completitud y fonemas de palabras en inglés (`pronunciacion.js`).

## 📋 Requisitos

- [Node.js](https://nodejs.org/) v18 o superior.
- [FFmpeg](https://ffmpeg.org/) instalado y disponible en el PATH del sistema.
- Micrófono configurado (por ejemplo, `Varios micrófonos (Realtek(R) Audio)`).
- Cuenta y recurso activo de Azure Cognitive Services / Azure Foundry Speech.

## ⚙️ Instalación y Configuración

1. **Instalar dependencias**:
   ```bash
   npm install
   ```

2. **Configurar variables de entorno**:
   Copia el archivo `.env.example` como `.env` y completa tus credenciales:
   ```env
   SPEECH_KEY=tu_azure_speech_key
   SPEECH_ENDPOINT=https://tu-recurso.cognitiveservices.azure.com/
   SPEECH_VOICE=es-VE-PaolaNeural
   SPEECH_LANGUAGE=es-ES
   MIC_DEVICE="Varios micrófonos (Realtek(R) Audio)"
   PA_LANGUAGE=en-US
   ```

## 💻 Uso de Scripts

| Comando | Script | Descripción |
|---|---|---|
| `npm run generate` | `genera-wav.js` | Genera `salida.wav` a partir de texto |
| `npm run transcribe` | `leer-wav.js` | Transcribe `salida.wav` a texto |
| `npm run detect` | `deteccion.js` | Detección de voz en vivo por micrófono |
| `npm run assess` | `pronunciacion.js` | Evaluación interactiva de pronunciación |

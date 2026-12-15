# Preludio

Entrenador de piano en el navegador: notas que caen al estilo Synthesia, la canción te espera, correcciones en vivo, entrenador de acordes y carga de archivos MIDI.

Funciona con un controlador MIDI (Chrome o Edge en computadora) o con el teclado de la computadora.

**Tocar con la canción original:** subes una canción tuya, se separan voz, batería, bajo y lo demás, se detectan pulso, acordes, melodía de la voz y bajo, y eliges qué parte tocas encima. Todo se procesa en tu computadora; el audio no se sube a ningún lado.

Ábrelo en: https://soycris1.github.io/preludio/

**Cuadrar partituras:** si tienes el MIDI o la partitura (MusicXML o .mxl) de la canción, la app la lee, detecta si está en otro tono, la cuadra pulso a pulso con la grabación, la compara con lo detectado y guarda una copia alineada que puedes tocar o descargar como MIDI con el tempo de la grabación.

## Créditos

- Separación de instrumentos: modelo HTDemucs de Meta (licencia MIT), exportado para el navegador por [demucs-web](https://github.com/timcsy/demucs-web) (MIT). El modelo se descarga de Hugging Face la primera vez.
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT).

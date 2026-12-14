# voz-carro

Modelos de voz sin Internet para **Car iOS Launcher** (SentraLabs). La radio los baja solo si el dueño lo pide en
«Tu carro › Sentra › Voz sin Internet»; no van dentro de la app.

## Qué hay

| Release | Archivo | Bytes | SHA-256 |
|---|---|---|---|
| [`v1`](https://github.com/Angelsistemas7/voz-carro/releases/tag/v1) | `vosk-model-small-es-0.42.zip` | 39.817.833 | `09b239888f633ef2f0b4e09736e3d9936acfd810bc65d53fad45261762c6511f` |

El zip va como archivo adjunto de la Release, no en el árbol del repositorio. Es una copia exacta, sin cambios, del
publicado por Alpha Cephei; la app comprueba el tamaño y el SHA-256 antes de instalarlo.

Dirección directa:
`https://github.com/Angelsistemas7/voz-carro/releases/download/v1/vosk-model-small-es-0.42.zip`

Comprobarlo a mano:

```sh
curl -L -O https://github.com/Angelsistemas7/voz-carro/releases/download/v1/vosk-model-small-es-0.42.zip
sha256sum vosk-model-small-es-0.42.zip
```

## Atribución y licencia

- Modelo: **vosk-model-small-es-0.42**, modelo pequeño de español para [Vosk](https://alphacephei.com/vosk/),
  © 2022 AC Technologies LLC (Alpha Cephei). Original en <https://alphacephei.com/vosk/models>.
- Licencia del modelo: **Apache License 2.0** (texto completo en [`LICENSE`](LICENSE)). Se redistribuye sin
  modificaciones, conforme a esa licencia.
- Alpha Cephei no participa en este repositorio ni lo respalda; es solo un espejo para que la radio no dependa de un
  servidor ajeno.

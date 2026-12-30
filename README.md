# Reproductor Multimedia Pro: descargas

Versiones de Reproductor Multimedia Pro para Windows: el instalador, un `.zip` portátil, sus SHA-256 y el archivo que lee la búsqueda de versión nueva (`update.json`). Este repositorio no contiene el código fuente.

## Instalación

1. Instala [VLC](https://www.videolan.org/vlc/) de **64 bits**, versión 3.0.24 o posterior de la serie 3.0. No viene incluido.
2. Descarga el instalador (`ReproductorMultimediaPro-<versión>-setup.exe`) de la [última versión](https://github.com/ackermanl77/media-player-pro-releases/releases/latest) y ábrelo. No pide permisos de administrador.

Si prefieres no instalar, descomprime `ReproductorMultimediaPro-<versión>-windows-x64.zip` y abre `ReproductorMultimediaPro.exe`.

## Comprobar la descarga

Compara el resultado con la línea del archivo en `SHA256SUMS.txt`:

```powershell
Get-FileHash .\ReproductorMultimediaPro-<versión>-setup.exe -Algorithm SHA256
```

Los archivos no están firmados con un certificado, así que Windows SmartScreen puede mostrar un aviso la primera vez.

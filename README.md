# Void

Terminal de bloques simple para el día a día, para macOS y Windows, inspirada en Warp y otras terminales. Mantiene el historial, recupera las pestañas al reabrir y agrupa pestañas en workspaces, sin grandes configuraciones.

Antes se llamaba **Promsole**.

Este repositorio publica las **descargas** y recibe los **reportes de problemas**. El código fuente es privado.

## Instalar

### macOS (Homebrew)

```sh
brew install --cask roydev-dw/tap/void-rift
```

Para actualizar: `brew update && brew upgrade --cask void-rift`, o desde la campanita de la app.

### Windows (Scoop)

```powershell
scoop bucket add roydev-dw https://github.com/roydev-dw/scoop-bucket
scoop install roydev-dw/void-rift
```

Para actualizar: `scoop update void-rift`.

### A mano

Descarga el zip de tu sistema desde [Releases](https://github.com/roydev-dw/void-rift-releases/releases).
En Windows, si aparece SmartScreen, elige **Más información → Ejecutar de todas formas**.

## Si tenías Promsole

- **Homebrew:** `brew update && brew upgrade` instala Void en lugar de Promsole. Si Homebrew avisa que el tap no es de confianza, ejecuta antes `brew trust roydev-dw/tap`.
- **Scoop:** `scoop update promsole` ya instala Void. Cuando quieras, pásate al nombre nuevo con `scoop uninstall promsole` y `scoop install roydev-dw/void-rift`.
- Tu configuración, historial y pestañas se pasan solos la primera vez que abres Void.
- macOS vuelve a pedirte permiso para las notificaciones, porque cambió el identificador de la app.

## Problemas y sugerencias

Abre un [issue](https://github.com/roydev-dw/void-rift-releases/issues).

Las novedades de cada versión están en [CHANGELOG.md](CHANGELOG.md).

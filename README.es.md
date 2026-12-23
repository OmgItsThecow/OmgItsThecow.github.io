[English](README.md) | [Español](README.es.md)

# Cow Music Suite — Página principal

Página principal y centro de descargas directas de **Cow Music Suite**, alojada en GitHub Pages en [omgitsthecow.github.io](https://omgitsthecow.github.io).

## Resumen

Un sitio estático de un solo archivo (`index.html`) sin proceso de compilación ni dependencias externas. Ofrece pestañas por plataforma (**Android**, **Windows**, **Linux**, **macOS**, **iOS**), selecciona automáticamente la pestaña del sistema operativo del visitante al cargar y resuelve dinámicamente los enlaces de descarga más recientes de GitHub Releases con URLs estáticas de respaldo.

## Aplicaciones destacadas

| Plataforma | Aplicaciones |
| --- | --- |
| **Android** | CowbletonLive69 (`.apk` + `CowbletonBridge.exe`), CowDrums (`.apk`), CowFunkGuitar (`.apk`), CowRack (`.apk`), CowSynthBass (`.apk`), ReaperNote (`.apk` + `.ReaperOSC`), Spellchord (`.apk`) |
| **Windows** | CowDrums (`.msi` + VST3 `.zip`), CowRack (`.exe` + `.msi` + VST3 `.zip`), Cowssitura (`x64-setup.exe`), Spellchord (`Setup-x64.exe`) |
| **Linux** | CowDrums (`.deb` + VST3 `.zip`), Cowssitura (`amd64.deb` + `amd64.AppImage`), Spellchord (`Linux-x64.tar.gz`) |
| **macOS** | Cowssitura (`.dmg`) |
| **iOS** | CowDrums (`.ipa`), Spellchord (`unsigned.ipa`) |

Las tarjetas de aplicaciones están ordenadas alfabéticamente dentro de cada pestaña de plataforma.

## Vista previa local

Abre [index.html](index.html) directamente en un navegador o sirve la carpeta de forma local:

```bash
python3 -m http.server 8000
```

## Actualización de enlaces

Cada botón de descarga en `index.html` utiliza los atributos `data-repo` y `data-match` para buscar el archivo correspondiente más reciente en la API de GitHub Releases, usando su URL en `href` como respaldo si la API no está disponible o alcanza el límite de peticiones.

## Enlaces

- Sitio en vivo: [https://omgitsthecow.github.io](https://omgitsthecow.github.io)
- Organización / perfil de GitHub: [https://github.com/OmgItsThecow](https://github.com/OmgItsThecow)
- YouTube: [https://youtube.com/@basstardstar8114](https://youtube.com/@basstardstar8114)

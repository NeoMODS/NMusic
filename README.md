<div align="center">

# ♫ NMusic

**Un reproductor de música para iPhone con diseño _Liquid Glass_ morado.**
Catálogo, streaming, descargas y bloqueo de anuncios, todo dentro de la app. Sin servidor.

![iOS](https://img.shields.io/badge/iOS-17%2B-7c3aed?style=for-the-badge&logo=apple&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-7-4f46e5?style=for-the-badge&logo=capacitor&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-7-ff5d01?style=for-the-badge&logo=astro&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-nativo-f05138?style=for-the-badge&logo=swift&logoColor=white)
![CarPlay](https://img.shields.io/badge/CarPlay-incluido-22c55e?style=for-the-badge&logo=apple&logoColor=white)

[**Descargar .ipa**](../../releases/latest) · [Instalar con Sideloadly](#-instalación-con-sideloadly) · [Funciones](#-funciones) · [Tecnología](#-tecnología)

</div>

---

## 📸 Capturas

<div align="center">
<img src="docs/screens/inicio.jpg" width="190" alt="Inicio">
<img src="docs/screens/playlists.jpg" width="190" alt="Playlists">
<img src="docs/screens/podcast.jpg" width="190" alt="Podcast">
<img src="docs/screens/offline.jpg" width="190" alt="Sin conexión">
</div>

## ✨ Funciones

| | |
|---|---|
| 🔎 **Búsqueda** | Canciones, álbumes, artistas, playlists y videos desde YouTube Music |
| 🏠 **Inicio** | Recomendaciones y radio infinita a partir de la canción que suena |
| 🎙️ **Podcasts** | Pestaña propia y sección «Seguir viendo» |
| ⬇️ **Sin conexión** | Descarga canciones al teléfono y escúchalas sin datos |
| 📚 **Playlists** | Crea, edita y sincroniza playlists con tu cuenta; portada, privacidad y orden |
| 🎧 **Shazam** | Reconoce la canción que está sonando con un toque |
| 🚗 **CarPlay** | Buscar, reproducir, radio y cola desde la pantalla del coche |
| 🔒 **Segundo plano** | El audio sigue al cerrar la app, con controles de bloqueo y Bluetooth |
| 🚫 **Sin anuncios** | Filtro integrado en el motor de catálogo |

## 🧱 Tecnología

| Capa | Herramientas |
|---|---|
| Interfaz | [Astro](https://astro.build) · JavaScript · CSS (liquid glass, safe-area para el notch) |
| Contenedor | [Capacitor 7](https://capacitorjs.com) con `CapacitorHttp` nativo (sin CORS) |
| Audio nativo | Swift · `AVAudioEngine` · `AVPlayer` · `MPRemoteCommandCenter` |
| Catálogo | API interna de YouTube Music (InnerTube) con cliente `VISIONOS` |
| Reconocimiento | [`shazamio-core`](https://www.npmjs.com/package/shazamio-core) (WebAssembly) |
| Coche | `CarPlaySceneDelegate` con plantillas nativas |
| Pruebas | Node + jsdom: motor, reproducción, offline, UI, playlists, podcasts |

## 📲 Instalación con Sideloadly

1. Descarga `NMusic-sideloadly.ipa` desde [**Releases**](../../releases/latest).
2. Instala [Sideloadly](https://sideloadly.io) en tu Mac o PC y conecta el iPhone por cable.
3. Arrastra el `.ipa` a Sideloadly, escribe tu Apple ID y pulsa **Start**.
4. En el iPhone: **Ajustes › General › VPN y gestión de dispositivos** › tu Apple ID › **Confiar**.

> [!NOTE]
> Con un Apple ID gratuito la app **caduca a los 7 días** y hay que volver a instalarla.
> Requiere **iOS 17 o superior**. El `.ipa` va sin firmar: Sideloadly lo firma con tu cuenta.
> Una cuenta gratuita no puede firmar el permiso de CarPlay, así que ese módulo queda desactivado.

## 🗂️ Cómo está hecha

```
src/scripts/ytmusic.js   motor InnerTube + streaming
src/scripts/adblock.js   bloqueador de anuncios
src/scripts/app.js       interfaz, cola y reproductor
src/styles/global.css    diseño liquid glass
ios/App/App/             proyecto nativo (Swift): PlayerCore, CarPlay, descargas, Shazam
scripts/                 compilación del .ipa y suite de pruebas
docs/                    notas técnicas (CarPlay)
```

## ⚠️ Aviso

Proyecto personal con fines educativos. No está afiliado a Google, YouTube ni Apple. Respeta los derechos de autor y las condiciones de servicio de las plataformas que uses.

<div align="center">

Hecho con 💜 por [NeoMODS](https://github.com/NeoMODS)

</div>

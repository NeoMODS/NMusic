# CarPlay en NMusic

## Cómo funciona

La app incluye **dos motores** que comparten el mismo catálogo:

| Contexto | Motor | Fichero |
|---|---|---|
| App en el iPhone | WebView (Astro) + `CapacitorHttp` | `src/scripts/ytmusic.js` |
| CarPlay y 2º plano | Nativo Swift + `AVPlayer` | `ios/App/App/YTMEngine.swift` |

La UI web usa el reproductor nativo cuando corre dentro del IPA (`NativePlayer` plugin), así el audio continúa al cerrar la app o al pasar a CarPlay.

## Funciones en CarPlay

- **Buscar canciones** por texto (desde 2 caracteres)
- **Reproducir** cualquier resultado; la cola continúa con radio automática
- **Radio infinita** desde la canción actual
- **Cola actual** con salto a cualquier pista
- Controles nativos: play/pausa, anterior/siguiente, carátula, barra de progreso
- Siri y los controles del coche funcionan vía `MPRemoteCommandCenter`

## Ficheros añadidos

```
ios/App/App/
├── YTMEngine.swift           # catálogo + streaming (VISIONOS)
├── PlayerCore.swift          # AVPlayer, cola, Now Playing, comandos remotos
├── CarPlaySceneDelegate.swift# plantillas de CarPlay
├── NativeBridge.swift        # plugin Capacitor "NativePlayer"
├── App.entitlements          # com.apple.developer.carplay-audio
└── Info.plist                # escena CPTemplateApplicationScene
```

## IMPORTANTE: entitlement de Apple

CarPlay **no funciona** sin la aprobación de Apple:

1. Entra en [developer.apple.com/contact/carplay](https://developer.apple.com/contact/carplay/)
2. Solicita acceso al **CarPlay Audio App** para tu cuenta de desarrollador
3. Apple revisa la solicitud (puede tardar días o semanas)
4. Cuando la aprueben, el entitlement `com.apple.developer.carplay-audio` se podrá firmar en tu perfil de provisioning

Sin esa aprobación:
- La app compila e instala, y funciona normal en el iPhone.
- La escena de CarPlay **no se activa** (iOS la ignora).
- Al firmar puede aparecer un error de provisioning con el entitlement.

## Si NO tienes la aprobación (probar en simulador)

El simulador de CarPlay de Xcode **no valida el entitlement** en la mayoría de casos:

1. Xcode → **Open Developer Tool → Simulator**
2. Menú **I/O → External Displays → CarPlay**
3. Ejecuta la app con el simulador de iPhone conectado
4. Verás la interfaz de CarPlay

## Si el entitlement falla al firmar

Ejecuta `npm run carplay:off` para quitar el entitlement temporalmente y
poder compilar. La escena del `Info.plist` se deja intacta a propósito.
Para volver a activarlo, `npm run carplay:on`. Estado: `npm run carplay:status`.

## Verificado

- Motor nativo replica la lógica ya probada en JS (WEB_REMIX + VISIONOS)
- Estructura del proyecto Xcode consistente (IDs, fases, grupo)
- `packageClassList` se parchea automáticamente tras `cap sync`

**No verificado:** compilación real de Swift (no hay Xcode fuera de macOS). Si Xcode da errores, son de tipos/API de CarPlay; envíamelos y los corrijo.

## Instalar con TrollStore (CarPlay sin aprobación de Apple)

TrollStore deja incrustar entitlements arbitrarios, así que la app puede llevar
`com.apple.developer.carplay-audio` sin perfil de Apple. Solo funciona si tu iPhone
tiene una versión de iOS compatible con TrollStore.

1. `brew install ldid` (una vez)
2. `npm run ipa:trollstore`
3. Pasa `build/trollstore/NMusic.tipa` al iPhone (AirDrop) y ábrelo con TrollStore → Instalar.

Este flujo NO toca `App.entitlements`: sigue desactivado para que las compilaciones
normales con Xcode / sideload sigan firmando bien. El entitlement va en
`scripts/trollstore.entitlements` y se incrusta solo en el .tipa.

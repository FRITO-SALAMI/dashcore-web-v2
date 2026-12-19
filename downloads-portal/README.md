# DashCore — portal de descargas

Portal de https://dashapk.vercel.app, proyecto Vercel `dashrd`. La landing de la raíz pertenece a otro proyecto.

Las rutas `/d/core` y `/d/core64` descargan DashCore 1.0.1 para ARM32 y ARM64 desde GitHub Releases. `/d/link` y `/d/link64` descargan DashLink 1.0.1. Los enlaces de DashMix y DashPrime conservan sus publicaciones independientes. `release.json` registra los archivos, tamaños y destinos de DashCore y DashLink.

Desplegar desde esta carpeta con `vercel deploy --prod --project dashrd`. La carpeta `.vercel` es local y no se versiona. No incluir APK ni archivos locales de configuración.
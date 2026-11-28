# DashCore — portal de descargas

Código del portal existente en https://dashapk.vercel.app . Proyecto Vercel `dashrd` (`prj_B46geiCw5MZBmdbGgyY2A8amtxUA`), separado de la landing `dashcore-web-v2` en la raíz de este repositorio.

La revisión 9 de DashCore actualiza su versión visible y las rutas `/d/core` y `/d/core64`. Los enlaces existentes de DashMix y DashPrime se conservan. El dominio de producción y ambas arquitecturas se verifican tras publicar los archivos firmados en GitHub Releases.

Desplegar desde esta carpeta con `vercel deploy --prod --project dashrd`. La carpeta `.vercel` es local y no se versiona. No incluir APK, credenciales ni archivos de otro proyecto en el portal.

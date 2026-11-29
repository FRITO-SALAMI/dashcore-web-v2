# DashCore — portal de descargas

Código del portal existente en https://dashapk.vercel.app . Proyecto Vercel `dashrd` (`prj_B46geiCw5MZBmdbGgyY2A8amtxUA`), separado de la landing `dashcore-web-v2` en la raíz de este repositorio.

La revisión 9 de DashCore actualiza su versión visible y las rutas `/d/core` y `/d/core64`. Los enlaces existentes de DashMix y DashPrime se conservan. El dominio de producción y ambas arquitecturas se verifican tras publicar los archivos firmados en GitHub Releases.

Desplegar desde esta carpeta con `vercel deploy --prod --project dashrd`. La carpeta `.vercel` es local y no se versiona. No incluir APK, credenciales ni archivos de otro proyecto en el portal.

El portal es compartido por varias apps. Al actualizar una descarga, partir del portal de producción vigente y conservar los enlaces/versiones de las otras apps. La revisión anterior del portal fue sustituida por otro despliegue que conservaba DashCore 2.0.0. Este directorio ahora contiene también los enlaces existentes de DashPrime 0.3.0. Las redirecciones temporales observadas en producción responden con `Cache-Control: public, max-age=0, must-revalidate`; verificar siempre el destino real, además de la versión de la página.

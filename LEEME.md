# Static Plus 🎥
App de video HD con estabilizador automático y filtros. Colores: azul rey y negro. Mascota: Stabi.

## Obtener el APK (gratis, con GitHub)
1. Crea un repositorio nuevo en GitHub y sube TODO el contenido de esta carpeta.
2. Entra a la pestaña **Actions** → "Compilar APK Static Plus" se ejecuta solo (o pulsa *Run workflow*).
3. En ~6 minutos, abre la ejecución terminada y descarga **StaticPlus-APK** → `StaticPlus.apk`.
4. Pásalo al celular Android, ábrelo y permite "instalar apps desconocidas".

## Compilar en tu PC (opcional)
Requiere Node 22 y Android Studio.
```
npm install
npx cap sync android
npx cap open android   # Build > Build APK(s)
```

## iOS (iPhone)
Necesita un Mac con Xcode: `npm install && npx cap sync ios && npx cap open ios`, firma con tu Apple ID y ejecuta.
Sin Mac: sube la carpeta `www` a tu hosting (HTTPS) y en Safari usa "Compartir → Agregar a inicio".

## Cómo funciona
- `www/index.html` es toda la app: cámara HD/4K, estabilizador digital (seguimiento de movimiento por bloques + suavizado de trayectoria + recorte), filtros WebGL y grabación a MP4/WebM.
- Niveles del estabilizador: Off / Suave / Estable / Pro (más recorte = más firmeza).
- Los videos se guardan en Documentos/StaticPlus y se abre el menú para compartir/guardar.

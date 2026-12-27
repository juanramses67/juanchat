# Firechat starter (Vite + TypeScript + Firebase)

Starter funcional para autenticación, chat directo, archivos de imagen/audio/GIF, stickers, notificaciones push de mensajes y llamadas WebRTC. La configuración de Firebase no contiene secretos de servidor; rellena los valores de entorno antes de iniciar.

## 1. Configurar Firebase

1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/) y, en **Configuración del proyecto → General → Tus aplicaciones**, registra una aplicación web.
2. En **Authentication → Sign-in method**, activa **Correo electrónico/contraseña** y **Google**. Añade los dominios que usarás en **Settings → Authorized domains** (incluye `localhost` para desarrollo).
3. Para Apple, activa **Apple** en ese mismo panel. Configura también el Service ID, Team ID, Key ID y la clave privada de Apple Developer que solicita Firebase. El botón ya está preparado, pero no funcionará hasta completar esa configuración externa.
4. En **Firestore Database**, crea una base de datos en modo producción. En **Reglas**, pega el contenido de [`firestore.rules`](./firestore.rules) y publícalo. La consulta de llamadas entrantes necesita el índice de [`firestore.indexes.json`](./firestore.indexes.json); puedes crearlo al aparecer el enlace de error de Firestore o desplegar rules e índices con Firebase CLI.
5. En **Storage**, crea un bucket. Si Firebase Console requiere el plan Blaze, habilítalo y configura alertas de presupuesto. Pega y publica [`storage.rules`](./storage.rules).
6. En **Configuración del proyecto → General → Tus aplicaciones → Configuración del SDK**, copia `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId` y `appId`.
7. En **Cloud Messaging → Configuración**, genera un par de claves de certificados Web Push y copia la clave pública para `VITE_FIREBASE_VAPID_KEY`. Asegúrate de que Firebase Cloud Messaging API esté habilitada en Google Cloud.

`apiKey` en una app web de Firebase identifica el proyecto y no es una contraseña de servidor. La protección real depende de Authentication, las reglas, restricciones de API y, antes de producción, App Check. Nunca pongas claves privadas de Apple, credenciales de Twilio ni cuentas de servicio en variables `VITE_`.

## 2. Variables y ejecución local

Desde esta carpeta (la que contiene este README), en PowerShell:

```powershell
Copy-Item .env.example .env.local
npm install
npm run dev
```

Abre `.env.local` y reemplaza los valores `VITE_FIREBASE_*` por la configuración de la aplicación web. Configura también la clave pública VAPID. `.env.local` está excluido de Git; el archivo de ejemplo sí se puede subir. Para probar chat, crea dos cuentas y escribe el UID de la otra cuenta o su correo (la otra cuenta debe haber iniciado sesión al menos una vez para crear su perfil); después pulsa **Abrir conversación**. Para llamadas, ambos usuarios deben tener la página abierta y aceptar permisos de cámara/micrófono.

Para activar notificaciones web, despliega la API de `server/` en Render y configura `VITE_PUSH_API_URL` con su URL base HTTPS (por ejemplo, `https://tu-servicio.onrender.com`). La cuenta de servicio de Firebase debe poder verificar tokens y enviar mensajes de Firebase Cloud Messaging. Después de reconstruir y desplegar el frontend, cada usuario puede pulsar **Activar notificaciones** y aceptar el permiso del navegador. Las notificaciones push requieren HTTPS (salvo `localhost`) y funcionan en navegadores compatibles. Se envía un aviso al recibir mensajes/GIF/stickers y al iniciar llamadas; la otra persona debe haber activado las notificaciones en ese navegador.

En el chat, **Stickers** abre una selección de stickers emoji; para GIF, selecciona un archivo `.gif` desde **Foto, GIF o audio**. Los GIF conservan su animación y comparten el límite de 25 MiB de los demás archivos.

El navegador solo usa STUN de Google al principio. STUN no garantiza conexión en todas las redes; configura el endpoint TURN opcional descrito abajo para producción. Cámara/micrófono requieren HTTPS, salvo `localhost`.

## 3. Reglas y límites

- Los usuarios autenticados guardan sus propios contactos en `users/{uid}/contacts`. Al iniciar sesión se crea o actualiza un perfil mínimo con correo y nombre para que otro usuario pueda localizar el UID por correo Gmail y abrir la conversación.
- Los contactos pueden guardar solo nombre, correo y UID resuelto. Si el correo aún no tiene una cuenta registrada, el contacto se guarda pero el botón **Abrir** permanece deshabilitado hasta que la cuenta cree su perfil al iniciar sesión.

- Firestore solo permite leer chats a sus dos miembros; el `get` de una sala inexistente solo se permite para que un usuario autenticado pueda crear su conversación directa. Cada mensaje debe pertenecer al usuario autenticado.
- Storage limita la subida a 25 MiB por archivo y solo acepta tipos MIME `image/*` y `audio/*`.
- Las reglas no reemplazan moderación, límites de uso, detección de abuso, borrado/retención ni App Check. Revisa las reglas con el emulador de Firebase antes de publicar.
- No guardes tokens de sesión largos ni enlaces de descarga en logs públicos. Firebase Storage genera URLs de descarga con token; trata esos enlaces como privados.
- Para publicar las reglas e índice desde Firebase CLI, ejecuta `firebase deploy --only firestore:rules,firestore:indexes,storage` desde esta carpeta después de iniciar sesión y seleccionar el proyecto.

## 4. TURN temporal opcional en Render

`server/` proporciona notificaciones push de Firebase y, opcionalmente, credenciales TURN temporales de Twilio. Verifica el ID token de Firebase y limita solicitudes. No guarda credenciales ni archivos en disco.

1. En Twilio, crea una API Key/Secret y copia también el Account SID.
2. Sube el repositorio a GitHub. En Render crea un **Web Service** desde el Blueprint [`render.yaml`](./render.yaml) (o configura **Root Directory** `server`, **Build Command** `npm ci && npm run build` y **Start Command** `npm start`).
3. En Render configura `FRONTEND_ORIGIN` con el origen HTTPS exacto del frontend y `FIREBASE_SERVICE_ACCOUNT_JSON`. Este último es el JSON de una cuenta de servicio Firebase con permiso de verificar tokens y enviar mensajes de Firebase Cloud Messaging; pégalo como variable secreta en Render, nunca en Git. Solo si vas a usar TURN, configura también `TWILIO_ACCOUNT_SID`, `TWILIO_API_KEY` y `TWILIO_API_SECRET`.
4. En los ajustes del frontend, define `VITE_TURN_API_URL=https://TU-SERVICIO.onrender.com/api/turn` y vuelve a construir/desplegar el frontend. Para desarrollo local, apunta a `http://localhost:3000/api/turn` y configura `FRONTEND_ORIGIN=http://localhost:5173`.
5. Comprueba `https://TU-SERVICIO.onrender.com/health`. El navegador pedirá TURN autenticado al iniciar cada llamada; el proveedor cobra según su plan.

Twilio entrega credenciales temporales; el endpoint devuelve los servidores ICE al cliente para esa llamada. Para usar otro proveedor, cambia `server/src/index.ts` por su API de credenciales y conserva la respuesta `{ "iceServers": [...] }`.

## 5. Empaquetar con Capacitor

Después de que la web funcione en HTTPS:

```powershell
npm install @capacitor/core @capacitor/cli
npx cap init Firechat com.ejemplo.firechat --web-dir dist
npm run build
npm install @capacitor/android
npx cap add android
npx cap sync android
npx cap open android
```

En Android, revisa `android/app/src/main/AndroidManifest.xml`. Dentro de `<manifest>` y antes de `<application>`, declara:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

En iOS (se necesita macOS y Xcode), instala y crea la plataforma:

```sh
npm install @capacitor/ios
npx cap add ios
npx cap sync ios
npx cap open ios
```

En `ios/App/App/Info.plist`, agrega descripciones claras:

```xml
<key>NSCameraUsageDescription</key>
<string>La cámara se usa para videollamadas que tú inicias o aceptas.</string>
<key>NSMicrophoneUsageDescription</key>
<string>El micrófono se usa para llamadas de voz y video que tú inicias o aceptas.</string>
```

Solicita permisos solo al iniciar una llamada, prueba aceptar/denegar y volver a habilitarlos desde Ajustes, llamadas con la app en segundo plano y redes móviles/Wi-Fi. Actualiza `dist` y ejecuta `npx cap sync` después de cambios web. Los requisitos de Capacitor, Android Studio, Xcode y las tiendas pueden cambiar; confirma las versiones admitidas en su documentación oficial.

## 6. Privacidad y publicación

Antes de publicar, prepara una política accesible desde la app y una URL pública que describa: datos de cuenta (correo/UID), mensajes y archivos, uso de cámara/micrófono solo durante llamadas, proveedores Firebase/Twilio, finalidad, retención y eliminación de datos, contacto del responsable y derechos/solicitudes aplicables en tu país. No prometas cifrado de extremo a extremo: este starter no lo implementa. Añade consentimiento contextual antes de pedir permisos y una forma clara de borrar la cuenta/datos.

En Google Play completa **Data safety**, clasificación de contenido, acceso de revisión e indica los permisos de cámara/micrófono y el propósito. En App Store Connect completa **App Privacy**, proporciona la política y justifica los textos de privacidad. Publicar requiere cuentas de desarrollador y cumplir sus políticas vigentes; este README no sustituye asesoría legal.

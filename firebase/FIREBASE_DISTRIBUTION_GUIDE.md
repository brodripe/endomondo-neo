# 🚀 Guía de Distribución de Endomondo Neo con Firebase

Tienes **dos formas** de distribuir **Endomondo Neo** a tus móviles y a tus amigos usando tu proyecto **`endomondo-neo`** de Firebase:

---

## Opción A: Distribución 100% Automática desde GitHub Actions a Firebase App Distribution + Hosting

Cada vez que se sube un cambio a `main` (o al pulsar **Run workflow** en GitHub Actions), el flujo [firebase-distribute.yml](file:///Users/benjamin.rodriguez/.gemini/antigravity/scratch/endomondo-neo/.github/workflows/firebase-distribute.yml) incrementa automáticamente el `versionCode`, compila y firma `EndomondoNeo.apk`, lo sube a **Firebase App Distribution** y publica la web + enlace de descarga en **`https://endomondo-neo.web.app`**.

Solo necesitas configurar **2 secretos** una única vez en GitHub (**Settings → Secrets and variables → Actions → New repository secret**):

### 1. Obtener `FIREBASE_ANDROID_APP_ID`
1. Entra en tu proyecto **`endomondo-neo`** en [Firebase Console](https://console.firebase.google.com/project/endomondo-neo/settings/general).
2. En **Tus apps**, pulsa el icono de **Android (🤖)** y registra la app con el paquete exacto:
   ```text
   com.endomondoneo.app
   ```
3. Copia el **ID de la app** que aparece en *Configuración de proyecto → Tus apps → Endomondo Neo Android* (tiene el formato `1:177593536458:android:xxxxxxxxxxxx`).
4. En GitHub (`brodripe/endomondo-neo` → **Settings → Secrets and variables → Actions**), crea el secreto:
   - **Name**: `FIREBASE_ANDROID_APP_ID`
   - **Secret**: `1:177593536458:android:xxxxxxxxxxxx`

### 2. Obtener `FIREBASE_SERVICE_ACCOUNT`
1. En Firebase Console, ve a **Configuración de proyecto → pestaña Cuentas de servicio** (*Service accounts*).
2. Pulsa **Generar nueva clave privada** (*Generate new private key*) — se descargará un archivo `.json`.
3. Abre ese archivo `.json`, copia **todo su contenido** y crea en GitHub el secreto:
   - **Name**: `FIREBASE_SERVICE_ACCOUNT`
   - **Secret**: *(pega el JSON completo)*

### 3. (Opcional) Activar App Distribution y crear grupo de testers
1. En el menú izquierdo de Firebase Console, abre **DevOps y participación → App Distribution** y pulsa **Comenzar**.
2. En la pestaña **Testers y grupos**, crea un grupo llamado `amigos` y añade tus correos `@gmail.com` (o crea un **Enlace de invitación** en la pestaña *Enlaces de invitación* para enviarlo por WhatsApp).
3. Si creaste el grupo `amigos`, puedes añadir opcionalmente el secreto `FIREBASE_TESTER_GROUPS` con valor `amigos` en GitHub para que Firebase envíe automáticamente un correo de nueva versión a todo el grupo en cada build.

---

## Opción B: Subida Manual Rápida en Firebase App Distribution (sin configurar secretos)

1. Abre **DevOps y participación → App Distribution** en tu consola de Firebase.
2. En la pestaña **Versiones (Releases)**, arrastra y suelta directamente el archivo **`EndomondoNeo.apk`** (descargado desde GitHub Actions o desde tu Mac).
3. Copia el **Enlace de invitación** y compártelo por WhatsApp con tus amigos para que instalen la app y reciban avisos de futuras actualizaciones.

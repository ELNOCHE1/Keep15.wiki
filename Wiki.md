
# Bienvenido a la Wiki de KeepIt15

**KeepIt15** es una plataforma de almacenamiento en la nube simple, rápida y gratuita con soporte para inicio de sesión con Google, carga de archivos con barra de progreso, vista de archivos y eliminación con confirmación.

# 🚀 Características

- Subida de archivos con barra de progreso animada estilo MediaFire.
- Hasta 128 GB de almacenamiento por usuario.
- Visualización y descarga directa de archivos.
- Eliminación de archivos con confirmación modal.
- Autenticación con cuenta de Google usando Firebase.
- Interfaz adaptada para dispositivos móviles.
- Menú hamburguesa con navegación moderna.

# 🛠️ Tecnologías utilizadas

- **HTML5 + CSS3 + JavaScript**
- **Firebase Authentication** para inicio de sesión
- **LocalStorage** para guardar archivos simuladamente
- **Font Awesome** para iconos
- **Diseño responsivo** y moderno

# ⚙️ Instalación y configuración

1. Cloná el repositorio:
   ```bash
   git clone https://github.com/tuusuario/keepit15.git
   ```

2. Abrí `index.html` en tu navegador o subilo a un hosting.

3. Configurá tu Firebase:
   - Crea un proyecto en [Firebase Console](https://console.firebase.google.com)
   - Habilitá **Authentication > Sign-in method > Google**
   - Reemplazá el bloque `firebaseConfig` en `index.html` con tus datos:

     ```js
     const firebaseConfig = {
       apiKey: "TU_API_KEY",
       authDomain: "TU_DOMINIO.firebaseapp.com",
       projectId: "TU_PROJECT_ID",
       appId: "TU_APP_ID"
     };
     ```

# 🔐 Autenticación

El sistema usa `signInWithPopup` con Google. Al iniciar sesión, se muestra el área de carga de archivos y el menú completo.

```js
const provider = new firebase.auth.GoogleAuthProvider();
auth.signInWithPopup(provider);
```

# 💾 Subida de archivos

Cuando el usuario selecciona un archivo:

- Se simula la subida con una animación y barra de progreso.
- El archivo se codifica en base64 y se guarda en `localStorage` con clave única por usuario (`archivosDrive_UID`).
- Se actualiza el espacio usado.

# 🧹 Eliminación de archivos

Cada archivo tiene un botón 🗑 que:

1. Muestra un modal de confirmación con nombre y tamaño.
2. Al aceptar, borra el archivo del `localStorage`.

# 💬 Compartir archivos (Beta)

Actualmente genera un enlace simulado con `?file=ID`, sin backend real.
Funcionalidad pensada para futuras integraciones.

# 🖼️ Diseño y estilo

Incluye:

- Barra superior con menú ocultable
- Estilo de tarjetas para cada archivo
- Pantalla de carga negra estilo MediaFire
- Íconos dinámicos según tipo MIME (imagen, video, audio, PDF, ZIP, otros)

# 📦 Archivos importantes

| Archivo              | Función                                      |
|----------------------|----------------------------------------------|
| `index.html`         | Página principal con todo el código fuente   |
| `keepit15-logo.png`  | Logo del proyecto                            |
| Firebase SDK         | Incluido mediante CDN (`firebase-app`, `auth`) |

# 📣 Créditos

Hecho por **ElNoche12** 🇦🇷  
Inspirado en la funcionalidad de Google Drive, MediaFire y Mega.

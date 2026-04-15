# 🙏 Taber Kids Torino - Guía de Instalación

Sistema web de asistencia y calificaciones para la escuela bíblica Taber Kids Torino.

## 📋 Requisitos
- Una cuenta de Gmail (gratis)
- 30-45 minutos para la configuración inicial

## 🚀 Paso 1: Crear Proyecto en Firebase

### 1.1 Crear cuenta Firebase
1. Ve a https://console.firebase.google.com
2. Haz clic en "Comenzar" y accede con tu Gmail
3. Acepta los términos de servicio

### 1.2 Crear nuevo proyecto
1. Haz clic en "Agregar proyecto"
2. Nombre del proyecto: `taber-kids-torino`
3. Desactiva Google Analytics (no lo necesitas)
4. Haz clic en "Crear proyecto"
5. Espera 30 segundos mientras se crea
6. Haz clic en "Continuar"

## 🔐 Paso 2: Configurar Autenticación

### 2.1 Activar Authentication
1. En el menú lateral, haz clic en "Authentication"
2. Haz clic en "Comenzar"
3. En la pestaña "Sign-in method", haz clic en "Email/Password"
4. Activa el primer switch "Email/Password"
5. Haz clic en "Guardar"

### 2.2 Crear primer usuario (maestro)
1. Ve a la pestaña "Users"
2. Haz clic en "Add user"
3. Email: `maestro@tabertorino.com` (o el que prefieras)
4. Contraseña: elige una contraseña segura
5. Haz clic en "Add user"

**⚠️ IMPORTANTE**: Guarda este email y contraseña en un lugar seguro. Los necesitarás para entrar a la app.

## 💾 Paso 3: Configurar Base de Datos

### 3.1 Crear Firestore Database
1. En el menú lateral, haz clic en "Firestore Database"
2. Haz clic en "Crear base de datos"
3. Selecciona "Comenzar en modo de producción"
4. Haz clic en "Siguiente"
5. Ubicación: elige "eur3 (Europe)" (más cercano a Italia)
6. Haz clic en "Habilitar"
7. Espera 1-2 minutos mientras se crea

### 3.2 Configurar reglas de seguridad
1. Una vez creada la base de datos, ve a la pestaña "Reglas"
2. **BORRA** todo el contenido actual
3. **COPIA Y PEGA** estas reglas:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Solo usuarios autenticados pueden leer/escribir
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

4. Haz clic en "Publicar"

## 🔑 Paso 4: Obtener Configuración de Firebase

### 4.1 Crear aplicación web
1. En la página principal de Firebase, haz clic en el ícono `</>`  (código web)
2. Nombre de la app: `Taber Kids Web`
3. **NO** marques "Firebase Hosting"
4. Haz clic en "Registrar app"

### 4.2 Copiar configuración
Verás algo como esto:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyC...",
  authDomain: "taber-kids-torino.firebaseapp.com",
  projectId: "taber-kids-torino",
  storageBucket: "taber-kids-torino.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

**⚠️ MUY IMPORTANTE**: 
1. Copia TODO este bloque
2. Guárdalo en un documento temporal
3. Haz clic en "Continuar a la consola"

## 📝 Paso 5: Configurar el Código

### 5.1 Editar index.html
1. Abre el archivo `index.html` en un editor de texto
2. Busca esta línea (aproximadamente línea 528):
```javascript
// TODO: Reemplazar con tu configuración de Firebase
const firebaseConfig = {
```

3. **REEMPLAZA** todo el bloque de `firebaseConfig` con el que copiaste en el Paso 4.2
4. Guarda el archivo

**Debe quedar así:**
```javascript
const firebaseConfig = {
  apiKey: "TU_API_KEY_REAL_AQUÍ",
  authDomain: "TU_DOMINIO_REAL.firebaseapp.com",
  projectId: "TU_PROJECT_ID_REAL",
  storageBucket: "TU_BUCKET_REAL.appspot.com",
  messagingSenderId: "TU_SENDER_ID_REAL",
  appId: "TU_APP_ID_REAL"
};
```

## 🌐 Paso 6: Publicar la App

### Opción A: Firebase Hosting (Recomendado - Gratis)

#### 6.1 Instalar Firebase CLI
1. Abre tu terminal/consola
2. Instala Node.js desde https://nodejs.org (descarga la versión LTS)
3. Una vez instalado, ejecuta:
```bash
npm install -g firebase-tools
```

#### 6.2 Iniciar sesión
```bash
firebase login
```
Se abrirá tu navegador. Inicia sesión con tu cuenta de Google.

#### 6.3 Ir a la carpeta del proyecto
```bash
cd ruta/a/taber-kids-app
```

#### 6.4 Inicializar Firebase
```bash
firebase init hosting
```

Responde:
- ¿Qué proyecto? → Selecciona `taber-kids-torino`
- ¿Qué usar como directorio público? → Presiona Enter (usa `.`)
- ¿Configurar como single-page app? → `y` (sí)
- ¿Sobrescribir index.html? → `N` (NO)

#### 6.5 Desplegar
```bash
firebase deploy --only hosting
```

Espera 1-2 minutos. Al terminar verás:
```
✔  Deploy complete!

Hosting URL: https://taber-kids-torino.web.app
```

**🎉 ¡Tu app está publicada!** Copia esa URL.

### Opción B: Netlify (Alternativa gratis)

1. Ve a https://www.netlify.com
2. Arrastra la carpeta `taber-kids-app` a la zona de "Drag and drop"
3. Espera 1 minuto
4. Tu app estará en una URL como `https://amazing-tesla-12345.netlify.app`

## 📱 Paso 7: Instalar en Móvil

### En iPhone:
1. Abre Safari
2. Ve a tu URL (ej: `https://taber-kids-torino.web.app`)
3. Toca el botón de compartir (cuadrado con flecha hacia arriba)
4. Desplázate y toca "Añadir a pantalla de inicio"
5. Toca "Añadir"

### En Android:
1. Abre Chrome
2. Ve a tu URL
3. Toca los tres puntos (⋮)
4. Toca "Añadir a pantalla de inicio"
5. Toca "Añadir"

## 🎯 Paso 8: Primer Uso

1. Abre la app desde tu móvil
2. Inicia sesión con:
   - Email: `maestro@tabertorino.com` (el que creaste en Paso 2.2)
   - Contraseña: la que elegiste
3. ¡Comienza a usar la app!

### Agregar estudiantes:
1. Ve a la pestaña "👶 Estudiantes"
2. Toca "+ Agregar"
3. Completa nombre, apellido y fecha de nacimiento
4. Toca "Guardar"

### Registrar asistencia:
1. Ve a "✓ Asistencia"
2. Selecciona el día (Miércoles/Viernes/Domingo)
3. Marca "✓ Presente" o "✗ Ausente" para cada niño

### Agregar calificaciones:
1. Ve a "📝 Calificaciones"
2. Toca "+ Nueva Nota"
3. Selecciona estudiante, actividad, nota y comentarios
4. Toca "Guardar"

## 👥 Agregar Más Maestros

1. Ve a Firebase Console → Authentication → Users
2. Haz clic en "Add user"
3. Agrega el email y contraseña del nuevo maestro
4. Comparte las credenciales de forma segura

## 🔒 Seguridad

- Solo usuarios con cuenta pueden acceder
- Los datos se sincronizan automáticamente en la nube
- Todo está encriptado por Firebase
- Haz copias de seguridad exportando datos si lo necesitas

## 💰 Costos

**TODO ES GRATIS** siempre que:
- Tengas menos de 50,000 lecturas por día
- Tengas menos de 20,000 escrituras por día
- Uses menos de 1 GB de almacenamiento

Con 100 estudiantes y uso diario normal, estarás MUY por debajo de estos límites.

## 🆘 Solución de Problemas

### "Error: Email o contraseña incorrectos"
- Verifica que usaste el email y contraseña correctos
- Ve a Firebase Console → Authentication → Users para verificar el email

### "Error al cargar estudiantes"
- Verifica que las reglas de Firestore estén configuradas correctamente
- Asegúrate de haber iniciado sesión

### La app no se instala en el móvil
- Asegúrate de usar Safari en iPhone o Chrome en Android
- Algunos navegadores de terceros no soportan PWA

### Configuración incorrecta de Firebase
- Verifica que copiaste TODO el bloque firebaseConfig
- No debe tener "TU_API_KEY" sino tus datos reales

## 📞 Contacto

Si tienes problemas, revisa:
1. Que Firebase esté configurado correctamente
2. Que las reglas de Firestore estén publicadas
3. Que iniciaste sesión con el usuario correcto

---

**¡Listo!** Ya tienes tu sistema completo funcionando. 🎉

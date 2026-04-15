# ⚡ Guía Rápida - Taber Kids Torino

## En 5 Pasos:

### 1️⃣ Crear cuenta Firebase
- Ve a https://console.firebase.google.com
- Crear proyecto: "taber-kids-torino"

### 2️⃣ Activar servicios
- **Authentication** → Email/Password → Activar
- **Firestore** → Crear base de datos → Modo producción → Europa

### 3️⃣ Configurar reglas de Firestore
Pega esto en "Reglas":
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### 4️⃣ Copiar configuración
- En Firebase: ícono `</>` → "Registrar app"
- Copiar el bloque `firebaseConfig`
- Pegarlo en `index.html` línea 528

### 5️⃣ Publicar
**Opción fácil** (sin instalar nada):
- Ve a https://www.netlify.com
- Arrastra la carpeta completa
- ¡Listo! Tendrás una URL

**Opción profesional**:
```bash
npm install -g firebase-tools
firebase login
cd taber-kids-app
firebase init hosting
firebase deploy
```

## 📱 Usar en móvil

**iPhone**: Safari → Compartir → Añadir a inicio
**Android**: Chrome → ⋮ → Añadir a inicio

## 👤 Primer login

1. Firebase → Authentication → Add user
2. Email: `maestro@tabertorino.com`
3. Password: (la que elijas)
4. Usar estas credenciales en la app

## 🎯 Funciones principales

✅ Agregar estudiantes
✅ Registrar asistencia (Mié/Vie/Dom)
✅ Agregar calificaciones
✅ Todo se sincroniza automáticamente

---

**¿Problemas?** Lee el `README.md` completo.

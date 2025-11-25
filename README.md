# Jonis Bzar - Sistema Aesthetic 🐝

Sistema de punto de venta aesthetic con temática de abejas para Jonis Bzar. Versión personalizada basada en JaLi Bzar.

## 🎨 Características del Tema

Este sitio ha sido completamente personalizado con un estilo **aesthetic de abejas**:

- **Colores principales:**
  - Amarillo miel (#FFC107)
  - Ámbar oscuro (#F57C00)
  - Ámbar claro (#FFD54F)
  - Crema de miel (#FFECB3)
  - Beige suave (#FFF8E1)

- **Temática:**
  - Logo de abeja personalizado
  - Decoraciones flotantes de abejas, flores y miel
  - Estilo limpio y minimalista
  - Gradientes cálidos y naturales

## ✨ Funcionalidades

### 1. Dashboard 📊
- Ventas del día y de la semana
- Total de clientes
- Pedidos pendientes y pagados
- Gráficas interactivas:
  - Ventas por día
  - Top clientes
  - Ventas por recolector
  - Productos más vendidos

### 2. Live de Ventas 📹
- Sistema de carritos en tiempo real para lives de Facebook
- Agregar productos rápidamente durante el live
- Ver todos los carritos activos
- Generar imágenes de carritos para compartir
- Finalizar y guardar todos los carritos al terminar el live

### 3. Gestión de Ventas 🛍️
- Registrar ventas completas
- Agregar múltiples productos por venta
- Control de paquetes
- Estados de pago (Pendiente, Pagado, No realizó el pago)
- Generar imágenes de ventas
- Imprimir tickets

### 4. Gestión de Clientes 👥
- Registrar clientes con nombre, teléfono y dirección
- Asignar recolectores y grupos automáticamente
- Ver historial de compras por cliente
- Total comprado por cada cliente

### 5. Gestión de Recolectores 🚚
- Registrar recolectores
- Asignar grupos
- Ver total de ventas por recolector

### 6. Historial 📚
- Ver todas las ventas históricas
- Filtrar por fechas y clientes
- Exportar datos

## 🚀 Instalación

### Paso 1: Configurar Firebase

1. Ve a [Firebase Console](https://console.firebase.google.com/)
2. Crea un nuevo proyecto o usa uno existente
3. En la configuración del proyecto, obtén tus credenciales
4. Abre el archivo `firebase-config.js` y actualiza con tus datos:

```javascript
const firebaseConfig = {
    apiKey: "TU_API_KEY",
    authDomain: "TU_AUTH_DOMAIN",
    databaseURL: "TU_DATABASE_URL",
    projectId: "TU_PROJECT_ID",
    storageBucket: "TU_STORAGE_BUCKET",
    messagingSenderId: "TU_MESSAGING_SENDER_ID",
    appId: "TU_APP_ID"
};
```

5. En Firebase Console, habilita Realtime Database
6. Configura las reglas de seguridad (para desarrollo):

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

**⚠️ IMPORTANTE:** Para producción, configura reglas de seguridad apropiadas.

### Paso 2: Personalizar el Logo

El logo actual está en `jonis-logo.png`. Para cambiarlo:

1. Reemplaza el archivo `jonis-logo.png` con tu logo (recomendado: 200x200px, PNG con fondo transparente)
2. Si quieres usar un logo diferente, actualiza la línea 38 en `index.html`:

```html
<img src="tu-logo.png" alt="Jonis Bzar" class="logo-personalizado">
```

### Paso 3: Desplegar

**Opción A: Hosting Local**
1. Abre `index.html` directamente en tu navegador

**Opción B: Firebase Hosting**
1. Instala Firebase CLI: `npm install -g firebase-tools`
2. Inicia sesión: `firebase login`
3. Inicializa: `firebase init hosting`
4. Despliega: `firebase deploy`

**Opción C: Otros servicios**
- Netlify: Arrastra la carpeta al sitio
- Vercel: Importa desde GitHub
- GitHub Pages: Sube a un repositorio y habilita Pages

## 📱 Uso

### Crear un Cliente Nuevo
1. Ve a la sección "Clientes"
2. Clic en "+ Nuevo Cliente"
3. Llena el formulario
4. Guarda

### Registrar una Venta
1. Ve a "Ventas"
2. Clic en "+ Nueva Venta"
3. Selecciona cliente y recolector
4. Agrega productos
5. Guarda

### Usar Live de Ventas
1. Ve a "Live Ventas"
2. Escribe el nombre del cliente y los productos rápidamente
3. Clic en "➕" para agregar al carrito
4. Los carritos se crean automáticamente
5. Clic en cada carrito para ver/editar productos
6. Al terminar el live, clic en "✅ Finalizar Live"

### Generar Imágenes
- **Para ventas foráneas:** Usa el botón "📸 Imagen" para generar una imagen del pedido que puedes compartir por WhatsApp
- **Para ventas locales:** Usa el botón "🧾 Ticket" para imprimir

## 🎯 Diferencias con JaLi Bzar

Este sitio mantiene **TODAS** las funcionalidades de JaLi Bzar, pero con:

✅ Nombre cambiado a "Jonis Bzar"
✅ Estilo aesthetic con temática de abejas
✅ Colores amarillos, ámbar y tonos miel
✅ Logo de abeja personalizado
✅ Decoraciones de abejas, flores y miel
✅ Paleta de colores cálida y natural
✅ Estilo más minimalista y limpio

## 🐝 Personalización Adicional

### Cambiar Colores
Edita las variables en `styles.css` (líneas 8-17):

```css
:root {
    --honey-yellow: #TU_COLOR;
    --amber-dark: #TU_COLOR;
    --light-amber: #TU_COLOR;
    /* etc... */
}
```

### Cambiar Decoraciones Flotantes
Edita las líneas 16-24 en `index.html` para cambiar los emojis flotantes.

### Cambiar Título
Línea 6 en `index.html`:
```html
<title>Tu Título Aquí 🐝</title>
```

## 📞 Soporte

Si necesitas ayuda:
1. Revisa que Firebase esté correctamente configurado
2. Verifica que los archivos estén en el mismo directorio
3. Abre la consola del navegador (F12) para ver errores
4. Asegúrate de que el logo existe y tiene el nombre correcto

## 🔒 Seguridad

**IMPORTANTE para producción:**

1. Configura reglas de seguridad de Firebase
2. Habilita autenticación si es necesario
3. No expongas tus credenciales de Firebase en repositorios públicos

## 📝 Notas

- El sistema sincroniza en tiempo real con Firebase
- Funciona en móvil, tablet y computadora
- Los datos persisten en la nube
- Puedes acceder desde múltiples dispositivos simultáneamente

---

**Desarrollado con 🐝 para Jonis Bzar**

¡Listo para usar! 🎉

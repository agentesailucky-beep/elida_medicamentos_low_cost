# Elida Medicamentos - Next.js Edition

Landing page profesional desarrollada en **Next.js 14** + **React 18** para la aplicación de búsqueda y comparación de medicamentos.

## 🚀 Quick Start

### 1. Instalar dependencias
```bash
cd /Users/lucky/Documents/elida-nextjs
npm install
```

### 2. Ejecutar en desarrollo
```bash
npm run dev
```

### 3. Abrir en navegador
```
http://localhost:3000
```

## 📋 Requisitos Previos

- Node.js 16+ 
- npm 7+

## 🏗️ Estructura del Proyecto

```
elida-nextjs/
├── app/
│   ├── page.jsx              ← Página principal
│   ├── layout.tsx            ← Layout global
│   └── globals.css           ← Estilos globales
├── components/
│   ├── Header/
│   │   └── Header.jsx        ← Componente del header
│   └── MedicineCard.jsx      ← Tarjeta de medicamento
├── lib/
│   ├── medicines.js          ← Base de datos de medicamentos
│   └── constants.js          ← Constantes y utilidades
├── store/
│   └── cartStore.js          ← Estado global con Zustand
├── package.json
├── next.config.js
├── tsconfig.json
└── README.md
```

## ✨ Características

### ✅ Completadas
- Header con logo y carrito
- 4 métodos de búsqueda
- Tarjetas 3D con volteo
- Comparador de precios (Farmacia, IOMA, PAMI)
- Carrito de compras con Zustand
- Diseño responsive
- Colores verde + azul (sin naranja)
- Modal de carrito
- Cálculo de ahorros

### 🔜 Por Implementar
- Integración OCR para imágenes
- Backend API con Node.js/Express
- Base de datos de medicamentos real
- Integración Mercado Pago
- Sistema de autenticación
- Historial de búsquedas

## 🛠️ Tech Stack

- **Framework**: Next.js 14
- **UI Library**: React 18
- **State Management**: Zustand
- **Styling**: CSS-in-JS + CSS Modules
- **Icons**: Unicode/Emoji
- **HTTP Client**: Axios (preparado)

## 📁 Componentes Principales

### Header
- Logo con cruz farmacéutica
- Contador de carrito en tiempo real
- Sticky (se queda arriba al scroll)

### SearchSection
- 4 opciones de búsqueda
- Upload de imágenes simulado
- Búsqueda manual por nombre

### MedicineCard
- Efecto 3D con rotación
- Información frontal: precio farmacia
- Información trasera: IOMA y PAMI
- Badges de cobertura
- Botón agregar al carrito

### CartModal
- Lista de items
- Resumen de precios
- Botones de pago
- Eliminar items

## 🎨 Paleta de Colores

| Elemento | Color | Uso |
|----------|-------|-----|
| Verde Primario | #00A339 | Principal, botones |
| Verde Oscuro | #007A2A | Gradientes, headers |
| Verde Claro | #E8FDEB | Fondos, highlights |
| Azul Acentuado | #1E88E5 | Secundario, alternancia |
| Azul Claro | #E3F2FD | Fondos alternativos |

## 📱 Responsividad

- ✅ Desktop (1200px+)
- ✅ Tablet (768px - 1199px)  
- ✅ Móvil (480px - 767px)
- ✅ Pequeños móviles (< 480px)

## 🚀 Deploy

### Opciones recomendadas

#### Vercel (Recomendado para Next.js)
```bash
npm install -g vercel
vercel
```

#### Netlify
```bash
npm run build
# Sube la carpeta .next a Netlify
```

#### AWS/DigitalOcean
```bash
npm run build
npm start
```

## 🔧 Scripts Disponibles

```bash
npm run dev      # Desarrollo con hot reload
npm run build    # Build para producción
npm start        # Ejecutar build de producción
npm run lint     # Verificar código
```

## 📊 Medicamentos en Demo

### Ibupirac 600mg
- Ibupirac: $450
- Actron: $520
- Tafirol Plus: $380
- Naprosyn: $420

### Amoxicilina 500mg
- Amoxicilina: $320
- Fidapen: $380

## 🔗 API Endpoints (Preparados)

Para integración con backend:

```javascript
// Ejemplos de llamadas futuras
GET    /api/medicines           - Listar medicamentos
GET    /api/medicines/search    - Buscar por término
POST   /api/ocr/image          - Procesar imagen
POST   /api/orders             - Crear orden
POST   /api/checkout/mercado   - Iniciar pago
```

## 📦 Dependencias

### Production
- `react@^18.2.0`
- `react-dom@^18.2.0`
- `next@^14.0.0`
- `zustand@^4.4.0`
- `axios@^1.6.0`

### Development
- `eslint@^8.0.0`
- `eslint-config-next@^14.0.0`

## 🐛 Solución de Problemas

### Puerto 3000 en uso
```bash
# Usar otro puerto
npm run dev -- -p 3001
```

### node_modules corrompido
```bash
rm -rf node_modules package-lock.json
npm install
```

### Cambios no se reflejan
```bash
# Limpiar caché
rm -rf .next
npm run dev
```

## 🎓 Próximos Pasos

1. **Instalar Node.js** si no lo tienes
2. **Ejecutar** `npm install && npm run dev`
3. **Abrir** `http://localhost:3000`
4. **Agregar** más medicamentos en `lib/medicines.js`
5. **Crear** API backend
6. **Integrar** Mercado Pago
7. **Deploy** a producción

## 📚 Documentación Útil

- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)
- [Zustand Docs](https://github.com/pmndrs/zustand)
- [Mercado Pago SDK](https://developers.mercadopago.com)

## 📞 Contacto

Para soporte o preguntas, contacta al equipo de desarrollo.

---

**Desarrollado con ❤️ para Elida Medicamentos Low Cost**

**Última actualización**: 5 de febrero de 2026
# elida_medicamentos_low_cost

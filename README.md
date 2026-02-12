# Mi Trabajo — SaaS RRHH Multi-Sector

**Demo funcional completa** · 13 sectores · 457 módulos · 100% RGPD · Sin biometría

---

## 🚀 DESPLIEGUE EN 3 MINUTOS

### OPCIÓN A: Vercel (Recomendado — Gratis)

**Paso 1: Sube a GitHub**
1. Ve a https://github.com/new
2. Nombre del repo: `mi-trabajo`
3. Clic en "Create repository"
4. Sube TODOS los archivos de esta carpeta al repo (arrastra y suelta)

**Paso 2: Conecta con Vercel**
1. Ve a https://vercel.com (regístrate gratis con GitHub)
2. Clic en "Add New Project"
3. Selecciona el repo `mi-trabajo`
4. Framework: Vite (se detecta automáticamente)
5. Clic en "Deploy"

**Paso 3: ¡Listo!**
- En 60 segundos tendrás tu URL: `mi-trabajo-XXXX.vercel.app`
- Funciona en móvil, tablet y escritorio
- HTTPS automático
- Cada push a GitHub actualiza automáticamente

---

### OPCIÓN B: Netlify (Alternativa — Gratis)

**Paso 1: Sube a GitHub** (igual que arriba)

**Paso 2: Conecta con Netlify**
1. Ve a https://app.netlify.com
2. "Add new site" → "Import an existing project"
3. Conecta con GitHub → selecciona `mi-trabajo`
4. Build command: `npm run build`
5. Publish directory: `dist`
6. Clic "Deploy site"

---

### OPCIÓN C: Local (para desarrollo)

```bash
# 1. Instala dependencias
npm install

# 2. Arranca servidor de desarrollo
npm run dev

# 3. Abre en el navegador
# → http://localhost:5173
```

---

## 📱 FUNCIONALIDADES DE LA DEMO

### Core RRHH (18 módulos funcionales)
- ✅ Dashboard con gráficos en tiempo real
- ✅ Fichaje: PIN + Geofencing 50m + Dispositivo (SOLO MÓVIL)
- ✅ Empleados: CRUD completo (crear, editar, eliminar)
- ✅ Tareas: crear, asignar, prioridades, completar
- ✅ Turnos partidos: mañana/tarde, horas extra automáticas
- ✅ Calendario corporativo con festivos
- ✅ Festivos: crear, tipos, recurrentes
- ✅ Nóminas: salario, IRPF, SS, neto
- ✅ Vehículos: flota, asignación, ITV, seguros
- ✅ Herramientas/EPIs: QR, asignación, estado
- ✅ Puestos de trabajo: requisitos, salarios
- ✅ Entregas: doble confirmación
- ✅ Dispositivos: vinculación, bloqueo
- ✅ Recordatorios: push, email, SMS
- ✅ Almacén/Alquiler: stock, ubicación, rentabilidad, eventos
- ✅ Chat interno
- ✅ Reportes y análisis
- ✅ Auditoría RGPD completa

### Sistema de Precios (funcional)
- ✅ 4 pasos: sector → plan → módulos → checkout
- ✅ 13 sectores con precios reales
- ✅ Core / Completo / À la carte
- ✅ Calculadora en tiempo real
- ✅ Descuento anual -15%

### Asistente Virtual IA (burbuja flotante)
- ✅ Icono naranja abajo a la derecha
- ✅ Contextual: sabe en qué página estás
- ✅ Preguntas rápidas por página
- ✅ Responde sobre todas las funcionalidades

### 13 Sectores (457 módulos definidos)
TallerPRO (42) · HotelPRO (38) · TransLog (35) · RetailPRO (32) ·
AviationSuite (45) · AgroControl (36) · HealthPRO (38) ·
ConstructionPRO (34) · LogiPRO (29) · CleanPRO (24) ·
EnergyPRO (27) · EduPRO Plus (31) · PublicAdmin (28)

---

## ⚖️ Cumplimiento Legal
- RGPD Art. 5, 6, 9, 13, 17, 20, 25
- RD 8/2019 Registro de jornada
- LOPDGDD Ley Orgánica 3/2018
- Directiva UE 2003/88/CE
- Sin biometría (ni facial ni huellas)
- Firma SOLO desde dispositivo móvil verificado

---

## 📁 Estructura del Proyecto

```
mi-trabajo/
├── index.html          ← Punto de entrada HTML
├── package.json        ← Dependencias
├── vite.config.js      ← Config Vite
├── vercel.json         ← Config Vercel
├── netlify.toml        ← Config Netlify
├── public/
│   └── favicon.svg     ← Icono MT
└── src/
    ├── main.jsx        ← Entry point React
    └── App.jsx         ← Aplicación completa (1440 líneas)
```

## 🛠️ Tech Stack
- React 18 + Hooks
- Recharts (gráficos)
- Lucide React (iconos)
- Vite 5 (bundler)
- CSS-in-JS (inline styles, zero dependencies)

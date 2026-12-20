# CheckIt — Landing Page Enterprise B2B

> **Pruebas Admisibles y Verificables en Cada Inspección.**  
> Plataforma tecnológica que transforma las fotografías de entrada, salida y siniestros en **pruebas con fecha e integridad comprobables** para aseguradoras, gestoras de patrimonio, despachos jurídicos y constructoras.

[![Vercel App](https://img.shields.io/badge/App_en_Producción-pfm--check--it.vercel.app-blue?style=for-the-badge&logo=vercel)](https://pfm-check-it.vercel.app/login)
[![GitHub Repo](https://img.shields.io/badge/GitHub-CheckIt--landing--page-181717?style=for-the-badge&logo=github)](https://github.com/PereJSS/CheckIt-landing-page)
[![Sellado](https://img.shields.io/badge/Sellado-SHA--256%20%7C%20RFC%203161-emerald?style=for-the-badge&logo=shield)](https://pfm-check-it.vercel.app/login)
[![React 19](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)

---

## 🎯 ¿Qué es CheckIt?

Una foto enviada por WhatsApp o correo es fácil de discutir: no demuestra cuándo se hizo ni que nadie la haya editado.

**CheckIt** añade a cada foto datos que cualquiera puede comprobar:
1. **Huella SHA-256**: el móvil la calcula antes de subir la foto y el servidor la comprueba al recibirla.
2. **Sello de tiempo RFC 3161 (TSA)**: una autoridad externa acredita que la foto ya existía en esa fecha y hora.
3. **Firma digital X.509**: si alguien modifica el acta, la firma deja de ser válida. No es una firma cualificada eIDAS.
4. **Acta en PDF y verificación pública**: quien recibe el acta puede comprobar las fotos sin cuenta.

---

## 🌟 Características de la Landing Page

Esta landing page ha sido desarrollada con un estándar estético y funcional de nivel enterprise, incorporando elementos 3D, micro-interacciones y componentes interactivos avanzados:

### 1. Command Center Hero & HUD Forense
- Visualizador en tiempo real con reloj sincronizado en CET.
- Simulador de manipulación en vivo que muestra cómo la huella deja de coincidir si la foto cambia.
- Fondo ambiental 3D con retícula en perspectiva y esferas reflectantes de cromo y cristal líquido.

### 2. Escáner Forense Interactivo (`ForensicScannerHero.jsx`)
- Comparación interactiva entre una foto común y una sellada.
- Muestra la huella SHA-256, el sello de tiempo y la firma del acta.

### 3. Demostración 3D Sincronizada con Vídeo (`#showcase-video`)
- Reproductor de vídeo integrado con barra de progreso reactiva.
- Navegación interactiva por 7 capítulos de la cadena de custodia (Activo 3D, Campo, Huella, Manifiesto, TSA, Acta y Verificación).
- Controles de reproducción, silenciado y reinicio fluido.

### 4. Product Tour Interactivo Multi-Rol (`#tour-producto`)
- **Para el Gestor (Panel Web)**: Monitorización centralizada de expedientes en tiempo real con descarga de PDF en 1 clic.
- **Para el Técnico (PWA Móvil)**: Captura sin conexión para sótanos y garajes. La cámara *ghosting* está prevista, todavía no existe.
- **El Acta (PDF)**: Estructura del informe firmado y su verificación pública.

### 5. Calculadora de Importe en Disputa por Sectores (`#calculadora-roi`)
Estimación orientativa que adapta tanto los sliders y magnitudes económicas como los textos explicativos a la realidad de 4 industrias:
- **Seguros & Peritajes**: Preexistencias, fotos de WhatsApp sin fecha fiable y pagos por falta de prueba.
- **Legal & Despachos**: Fotografías admisibles y verificables ante una impugnación (arts. 326 y 384 LEC). No sustituye a un notario ni a un perito.
- **Inmobiliario & SOCIMIs**: El mismo checklist a la entrada y a la salida para justificar retenciones de fianza.
- **Construcción & Obras**: Registro fotográfico previo al cierre de pladur y forjados, y del estado de la zona antes de cada gremio.

### 6. Simulador Visual del Sellado (`#simulador`)
- Prueba en vivo con casos precargados (filtración de agua, cerradura forzada, grieta estructural) o subiendo cualquier imagen desde el dispositivo del usuario.
- Ejemplo visual de una evidencia. Es una demostración: la imagen no se sube y no se emite ningún sello.

### 7. Asistente Interactivo Checky (`CheckyMascot.jsx`)
- Mascota animada con expresiones dinámicas, consejos y atajos rápidos a las diferentes secciones de la plataforma.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Descripción |
| :--- | :--- | :--- |
| **Framework** | React 19.2 | Renderizado reactivo de última generación y hooks de estado |
| **Tooling** | Vite 8.3 | Bundler ultra-rápido con Hot Module Replacement (HMR) |
| **Estilos** | Tailwind CSS v4 + Vanilla CSS | Sistema de diseño de alta gama con variables HSL, gradientes y glassmorphism 3D |
| **Iconografía** | Lucide React | Iconos vectoriales limpios y coherentes |
| **Legal Tech** | RFC 3161 TSA / X.509 / SHA-256 | Protocolos criptográficos y estándares de firma digital |

---

## 🚀 Instalación y Puesta en Marcha

### Prerrequisitos
- **Node.js**: v18.0.0 o superior
- **npm**: v9.0.0 o superior

### 1. Clonar o acceder al proyecto
```bash
git clone https://github.com/PereJSS/CheckIt-landing-page.git
cd CheckIt-landing-page
```

### 2. Instalar dependencias
```bash
npm install
```

### 3. Iniciar el servidor de desarrollo
```bash
npm run dev
```
La aplicación se abrirá en `http://localhost:5173`.

### 4. Compilar para producción
```bash
npm run build
```
Los archivos optimizados se generarán en la carpeta `dist/`.

### 5. Previsualizar la compilación de producción
```bash
npm run preview
```

---

## 📂 Estructura del Proyecto

```text
checkit-landing/
├── public/                     # Recursos estáticos públicos (vídeos, iconos, favicons)
│   ├── video-bg.mp4            # Vídeo 3D del recorrido de una inspección
│   └── ...
├── src/
│   ├── components/             # Componentes modulares
│   │   ├── CheckItLogo.jsx     # Logo oficial y emblema con variantes de brillo
│   │   ├── CheckyMascot.jsx    # Mascota interactiva con consejos contextuales
│   │   └── ForensicScannerHero.jsx # Escáner forense digital de evidencias
│   ├── assets/                 # Recursos multimedia importables
│   ├── App.jsx                 # Componente raíz
│   ├── LandingPage.jsx         # Página principal completa con todas las secciones
│   ├── index.css               # Tokens de diseño, efectos de cristal y perspectiva 3D
│   └── main.jsx                # Punto de entrada de React
├── index.html                  # HTML5 base con metaetiquetas SEO y fuentes de Google
├── package.json                # Dependencias y scripts del proyecto
├── vite.config.js              # Configuración de Vite con soporte para React y Tailwind v4
└── README.md                   # Documentación del proyecto
```

---

## ⚖️ Marco Legal y Normativo

CheckIt usa estándares abiertos para que sus actas sean admisibles y verificables. No presta servicios de confianza cualificados y el valor de cada prueba lo decide el tribunal. Marco de referencia:
- **Reglamento (UE) Nº 910/2014 (eIDAS)**: un sello de tiempo no cualificado es admisible como prueba, sin las presunciones del cualificado (art. 41).
- **Ley 6/2020**: servicios electrónicos de confianza en España (derogó la Ley 59/2003).
- **Ley de Enjuiciamiento Civil (LEC)**: documentos privados y soportes electrónicos como prueba (arts. 326 y 384).
- **RFC 3161**: estándar de los sellos de tiempo emitidos por una autoridad de sellado (TSA).

---

## 🌐 Enlaces de Interés

- **Repositorio de la Landing Page (GitHub)**: [https://github.com/PereJSS/CheckIt-landing-page](https://github.com/PereJSS/CheckIt-landing-page)
- **Aplicación en Producción (Vercel)**: [https://pfm-check-it.vercel.app/login](https://pfm-check-it.vercel.app/login)
- **Repositorio de la App Core (PFM-CheckIt)**: [https://github.com/PereJSS/PFM-CheckIt](https://github.com/PereJSS/PFM-CheckIt)

# ⚡ OpsAutomate — Guía Ejecutiva de Automatización Operativa e IA

> **De la operación manual a la escala inteligente:** Manual interactivo diseñado para líderes y especialistas de negocio que dominan sus procesos diarios y desean automatizarlos combinando **Power Automate Desktop (RPA)** con **Agentes de Inteligencia Artificial**.

![Arquitectura](https://img.shields.io/badge/Arquitectura-Single--File%20HTML-4F46E5?style=flat-square)
![Dependencias](https://img.shields.io/badge/Dependencias-Zero%20Build%20%2F%20Standalone-10B981?style=flat-square)
![Enfoque](https://img.shields.io/badge/Enfoque-Operaciones%20%26%20Control%20de%20Gesti%C3%B3n-0EA5E9?style=flat-square)
![UX](https://img.shields.io/badge/UI-Modo%20Claro%20%2F%20Oscuro%20%2B%20Navegaci%C3%B3n%20Guiada-64748B?style=flat-square)

---

## 📋 Propósito del Proyecto

En la mayoría de las organizaciones, los proyectos de automatización fracasan cuando se delegan exclusivamente en perfiles técnicos que desconocen las excepciones reales del día a día, o cuando los equipos operativos perciben la IA como una «caja negra» inaccesible.

**OpsAutomate** (`guia_automatizacion_operativa.html`) resuelve esa brecha mediante una experiencia autocontenida e interactiva que traduce conceptos técnicos al lenguaje de operaciones, finanzas, compras y logística:

* **Sin barreras técnicas:** No requiere conocimientos previos de programación.
* **Práctico desde el minuto cero:** Incluye simuladores en vivo para experimentar cómo piensa un robot, por qué se detiene ante imprevistos y cómo escala cuando se le apilan habilidades (*Skills*) de IA.
* **Rigor empresarial:** Aborda de forma transparente costes reales, retorno de inversión (ROI), protección de datos (RGPD) y control humano (*Human-in-the-Loop*).

---

## 🧭 Estructura de Contenidos y Simuladores

La guía está organizada en **8 módulos progresivos**, diseñados tanto para lectura individual como para sesiones de formación interna (*workshops*):

| Módulo | Título | Objetivo y Componentes Interactivos |
| :--- | :--- | :--- |
| **01** | **El Bot Literal (La Regla de Oro)** | Explica el funcionamiento real de un bot RPA («el becario rápido pero sin sentido común»). Incluye un **Simulador de Portal Web** que demuestra por qué un flujo básico se bloquea ante un *pop-up* y cómo blindarlo con reglas operativas. |
| **02** | **Trocear el Elefante** | Metodología de diseño previo al software basada en los **4 Ingredientes** (*Disparador, Datos, Reglas, Resultado*). Incorpora un **Laboratorio Interactivo** con casos reales de Facturación, Logística y Altas de Clientes. |
| **03** | **Power Automate Desktop (PAD) Express** | Fundamentos de PAD en entornos Windows corporativos y guía rápida de puesta en marcha sin fricción con sistemas. |
| **04** | **De la App al Informe Ejecutivo** | Caso estrella de Control de Gestión (*Extracción ERP → Fórmulas y Cuadros en Excel → Correo*). Incluye un **Conmutador en Vivo** para comparar el flujo clásico frente al **Plus: Pantallazo + Razonamiento IA**. |
| **05** | **Adiós a la «Caja Negra», Agentes y Skills** | Desmitifica los modelos de IA y define qué es un Agente. Incorpora un **Apilador Interactivo de Skills** (*Visión, Manos PAD, Cálculo Excel y Comunicación*) junto con una matriz de **Costes Reales y Riesgos**. |
| **06** | **PAD Gratuito vs. Con Licencia** | Comparativa operativa entre modo asistido (0 € en Windows) y modo desatendido (24/7 en nube), acompañada de un **Diagnóstico Rápido** para decidir cuándo invertir. |
| **07** | **Portales Web + Toma de Decisión con IA** | Arquitectura completa de lectura de reclamaciones B2B mediante *prompts* estructurados. Incluye un **Simulador de Casos** (aprobación automática vs. escalado a humano) y copia directa de plantilla de *prompt*. |
| **08** | **Plan de Acción Operativo** | *Checklist* interactivo de 5 hitos para lanzar el primer piloto en menos de una semana y medir su ahorro. |

---

## ⚙️ Características Técnicas y Experiencia de Usuario

* **Portabilidad Total (*Single-File*):** Todo el código HTML, estilos y lógica JavaScript residen en un único archivo (`guia_automatizacion_operativa.html`). No requiere servidores, compiladores ni instalación de paquetes.
* **Modo Claro y Modo Oscuro Adaptativo:** Selector accesible desde la cabecera con detección automática de preferencia del sistema y persistencia en `localStorage`.
* **Navegación Guiada entre Secciones:**
  * Cabecera fija con seguimiento automático de lectura (*Scroll-Spy*).
  * Barra flotante inferior (`← Anterior` | `Módulo actual` | `Siguiente →` | `↑ Inicio`) optimizada para presentaciones en sala y dispositivos móviles.
* **Diseño Responsivo:** Maquetación fluida mediante Tailwind CSS adaptada a monitores de escritorio, tabletas y smartphones.

---

## 🚀 Despliegue y Uso Rápido

### 1. Ejecución Local (Inmediata)
1. Descarga el archivo `guia_automatizacion_operativa.html`.
2. Haz doble clic sobre el archivo para abrirlo en cualquier navegador moderno (**Microsoft Edge, Google Chrome, Firefox o Safari**).

### 2. Distribución en Entornos Corporativos
* **Microsoft Teams / SharePoint:** Sube el archivo a una biblioteca de documentos o enlázalo como pestaña web para que todo el equipo de operaciones pueda consultarlo.
* **Presentaciones y Talleres:** Utiliza la barra inferior de navegación para avanzar módulo por módulo como si fuera una presentación interactiva, ejecutando los simuladores en directo frente al equipo.
* **Publicación Web (GitHub Pages / Netlify):** Renombra el archivo a `index.html` si deseas servirlo como página principal en un alojamiento estático.

---

## 🛡️ Principios de Gobernanza Recomendados

Para escalar estas soluciones de forma segura dentro de la empresa, la guía promueve cuatro estándares operativos:

1. **Determinismo para el cálculo, IA para el criterio:** Las operaciones matemáticas y cruces de tablas se delegan siempre a Excel o lógica clásica; la IA se reserva para interpretar textos libres, imágenes y anomalías.
2. **Privacidad por diseño (RGPD):** Uso exclusivo de entornos corporativos con aislamiento de datos (como Microsoft Copilot o Azure OpenAI) para evitar el entrenamiento de modelos externos con información confidencial.
3. **Supervisión Humana (*Human-in-the-Loop*):** En flujos con impacto financiero o comunicación externa sensible, los robots generan borradores o solicitan validación explícita vía Microsoft Teams antes de ejecutar el envío definitivo.
4. **Validación por ROI:** Iniciar cada caso de uso con la versión gratuita de Power Automate Desktop para demostrar ahorro real de horas antes de solicitar licencias desatendidas.

---

## 📁 Estructura del Repositorio

```text
├── guia_automatizacion_operativa.html   # Aplicación web autocontenida (Guía + Simuladores)
└── README.md                            # Documentación ejecutiva y técnica del proyecto
```

---

*Desarrollado como herramienta de capacitación y aceleración digital para equipos de Operaciones y Control de Gestión.*
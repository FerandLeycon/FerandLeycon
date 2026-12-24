# Hola, soy Fernando Leyton 👋

**Arquitecto de Software, Plataformas Cloud & Sistemas Asistidos por IA**  
📍 Santiago, Chile · Ingeniería de Plataformas, Automatización Empresarial, Ciencia de Datos & Gobernanza Técnica

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![Vite 8 Rolldown](https://img.shields.io/badge/Vite_8_(Rolldown)-646CFF?style=flat-square&logo=vite&logoColor=white)
![Next.js 16](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_%2F_GCP-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_Multi--Agent_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

Diseño y construyo ecosistemas de software de alta densidad operativa donde convergen **arquitectura de monorepos**, **infraestructura serverless con disciplina FinOps**, **modelamiento matemático/regulatorio determinista** y **orquestación de agentes de Inteligencia Artificial**.

Mi foco actual está en consolidar plataformas corporativas unificadas, automatizar portales web con garantías de calidad *Self-Healing*, modelar proyectos de infraestructura crítica combinando **BigQuery + Visión Computacional (LPR/ANPR)** y profesionalizar operaciones de crecimiento B2B bajo cultura *Docs-as-Code*.

---

## 🚀 Proyectos y Desarrollos Principales

### 1. `portal-wiki` — Ecosistema Monorepo Empresarial & Single Sign-On Unificado
Plataforma corporativa central que orquesta **41 workspaces** (`Turborepo` + `NPM Workspaces`) y federa **35 aplicaciones React 19** en un único grafo compilado con **Vite 8 (`Rolldown`)** sobre un solo árbol DOM **sin `<iframe />`**.

* **Federación en Memoria y Microfrontends:** Bus de sesión SSO compartida (`@portal-wiki/sso-core`), enrutamiento modular por sub-ruta (`@portal-wiki/router-shim`), singleton de servicios Firebase v12 y aislamiento CSS recursivo por aplicación (`[data-pw-app]`).
* **Módulos de Misión Crítica:** ERP de gastos, CRM comercial omnicanal, control de asistencia y turnos multi-instalación, gestión de licitaciones B2G y radar de renovaciones (*Cold Data*), *WorkManager PMS* multi-área, inventario auditado de bodega, flota, sistemas GIS y reportabilidad ejecutiva *Four-Eyes*.
* **Gobernanza IAM Zero-Read (`RBAC + ABAC + ReBAC`):** *Workspaces* jerárquicos multi-empresa con fronteras de colaboración, proyección de permisos en *Custom Claims* compactos (`< 900 B`) y reglas de seguridad CEL auditadas estáticamente bajo presupuesto AST estricto.
* **Operación Transaccional & FinOps:** Flujos de correo transaccional e *Inbound Webhooks* con **Postmark** sobre **Cloud Functions Gen 2 (Node.js 22)**, junto con telemetría de atribución de lecturas/escrituras para costos marginales mínimos en nube.

### 2. `web-hosting` — Plataforma Multi-Sitio SSG/SSR *Self-Healing* & *Poka-Yoke*
Monorepo aislado de sitios comerciales y portales públicos híbridos (**Next.js 16 SSG + Firebase App Hosting SSR/ISR**, React 19 y Tailwind CSS v4), desplegado con aislamiento estricto de identidad mediante **Workload Identity Federation (OIDC)** sin llaves estáticas.

* **Ingeniería Autónoma (*Sello Oro >= 95/100*):** Motores propios de autorreparación (`heal-monorepo`), bloques de documentación viva (`AUTO-DOC`) sincronizados automáticamente desde la configuración real, generador *Poka-Yoke* para el alta de nuevos sitios y *scorecard* determinista en cada Pull Request.
* **Seguridad, Privacidad y Entregabilidad:** Backend transaccional unificado con validación **Zod**, protección **Cloudflare Turnstile**, cumplimiento de **Ley N° 21.719** (Protección de Datos Personales), políticas `HSTS + CSP` por sitio y publicación de `MTA-STS` (RFC 8461).

### 3. `prt-patentes` — Ingeniería Regulatoria SSOT, Visión Computacional (ANPR) & Econometría
Repositorio maestro **Single Source of Truth (SSOT) en 3 capas con cero duplicidades** para infraestructura de **Plantas de Revisión Técnica (PRT)**, integrando análisis normativo, arquitectura CAD paramétrica, electrónica de pista y ciencia de datos.

* **Visión Computacional y Telemetría de Planta:** Diseño e integración de redes de **lectura automática de patentes LPR/ANPR (`3N + 2` cámaras por planta)**, videovigilancia VMS optimizada y sistemas de cálculo y visualización de tiempo medio de espera en ventana móvil (`2h @ 5s` con Redis, SQL e ITSAPI/MQTT).
* **Ingeniería Paramétrica & BigQuery (+80M de registros):** Catálogo automatizado de **162 planos CAD `.svg`** en 14 capas AIA/ISO, modelos econométricos `P × Q` con simulaciones Monte Carlo y sensibilidad de Sobol en **Google BigQuery**, y compiladores Python reproducibles de presentaciones ejecutivas interactivas `16:9` con cartografía 3D aditiva.
* **Comité Experto Multi-Agente IA:** Orquestación de agentes especialistas por disciplina + auditor *Red-Team* (*Gemini 2.5 Flash/Pro*) acoplados a calculadoras regulatorias deterministas y banco de aprendizaje continuo curado.

### 4. `marketing` — Gobernanza MarTech B2B, *Docs-as-Code* & Analítica de Conversión
Sistema centralizado de ingeniería de medición, manuales operativos, checklists de calidad y auditoría de campañas (**Google Ads Search B2B, Google Tag Manager v4, GA4, Consent Mode v2 y UI/UX de Conversión**) gobernado 100% mediante *Pull Requests*.

* **Contratos de Medición y Blindaje de Datos:** Estandarización de `dataLayer`, persistencia de atribución UTM, exclusión automática de pruebas internas, separación estricta de activadores de conversión (`wa.me/` vs `tel:`) y versionado auditable de contenedores GTM en JSON.
* **Adquisición B2B Basada en API:** Arquitectura dual para mercados industriales de nicho (raíces B2B en concordancia de Frase + escudos de palabras negativas auditados vía **Google Ads API** para erradicar bloqueos por bajo volumen sin sacrificar precisión) y reportabilidad continua por semana ISO.

---

## 🧠 Aprendizajes Clave y Principios de Ingeniería

1. **IA Híbrida: Razonamiento Multi-Agente + Cálculo Determinista**  
   Los modelos de lenguaje sobresalen sintetizando cuerpos normativos extensos y auditando riesgos cruzados, pero nunca deben resolver a texto libre fórmulas tarifarias, garantías en UF, cubicaciones ni puntajes de licitación. Ejecutar toda la matemática en motores deterministas verificados e inyectar sus resultados como hechos inmutables elimina errores de redondeo y alucinaciones.

2. **FinOps Serverless y Diseño Zero-Read en Tiempo Real**  
   En arquitecturas sobre Cloud Firestore, las desviaciones de costo casi nunca vienen del uso humano, sino de asimetrías técnicas: colisiones *case-sensitive* en IDs de caché (`-k` vs `-K`), listeners sin alcance acotado o reglas de seguridad que disparan lecturas adicionales. Normalizar claves canónicas, proyectar permisos en *Custom Claims* compactos (`< 900 B`), auditar el presupuesto AST CEL (`<= 950K` chars) y aplicar *backpressure* en la telemetría mantiene la operación rápida y predecible.

3. **Federación de Aplicaciones sin `<iframe />`**  
   Montar decenas de módulos corporativos en un mismo DOM mediante carga diferida y aislamiento de estilos resuelve de raíz la pérdida de sesión por bloqueo *Cross-Origin* de IndexedDB en navegadores modernos, evita barras de navegación duplicadas en móvil y permite compilar todo el ecosistema en segundos con `Rolldown` y caché distribuida.

4. **Colaboración Paralela sin Colisiones (*Fragmentos Atómicos & AUTO-DOC*)**  
   Cuando ingenieros, equipos comerciales y agentes de IA trabajan en paralelo, los archivos monolíticos (`CHANGELOG.md` o bitácoras generales) chocan en el 100% de los PRs y la documentación estática deriva. Adoptar fragmentos atómicos por cambio ensamblados automáticamente en CI, junto con tablas `AUTO-DOC` generadas desde la configuración viva, convirtió la documentación en un activo verificable.

5. **Trazabilidad Conservativa desde el Dato Fuente**  
   Tanto en visualizaciones analíticas complejas (como diagramas Sankey multi-salto construidos sobre tuplas elementales conservativas que filtran reactivamente sus tablas nominales) como en motores de turnos y dotación, la confiabilidad nace de prohibir parches nominales en el cliente y gobernar cada regla desde catálogos canónicos.

6. **Ingeniería del Último Kilómetro en MarTech y Entregabilidad Corporativa**  
   El éxito de una campaña o de un reporte ejecutivo automático depende de su tubería técnica: ningún sitio sale a producción sin contrato `dataLayer` + `CSP` certificado; la pauta Search B2B exige validación programática por API; y los correos transaccionales hacia servidores corporativos estrictos requieren enlaces *first-party* (sin redirecciones en dominios penalizados por listas URIBL) más alineación `SPF`, `DKIM`, `DMARC` y `MTA-STS`.

---

## 🛠️ Stack y Dominios Técnicos

| Dominio | Tecnologías y Prácticas |
| :--- | :--- |
| **Frontend & Monorepos** | TypeScript · React 19 · Vite 8 (`Rolldown`) · Next.js 16 (SSG / SSR / ISR) · Tailwind CSS v4 · shadcn/ui · Zustand · TanStack Table · Recharts · Turborepo |
| **Cloud & Backend Serverless** | Google Firebase (Auth SSO, Firestore, Storage, Hosting, App Hosting) · Cloud Functions Gen 2 (Node.js 22) · Secret Manager · Postmark (Outbound & Inbound Webhooks) · Cloudflare |
| **Datos, IA & Visión Computacional** | Python · Google BigQuery (+80M registros) · Gemini API (Arquitecturas Multi-Agente & RAG Curado) · LPR / ANPR & CCTV VMS · Simulaciones Monte Carlo · Cartografía SVG/3D |
| **Seguridad, DevOps & MarTech** | IAM `RBAC + ABAC + ReBAC` · Compilación AST CEL · GitHub Actions (OIDC sin llaves) · Playwright E2E · Zod · Ley 21.719 · Google Ads API · GTM v4 · GA4 · Consent Mode v2 |

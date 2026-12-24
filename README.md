<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-hud-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/bento-hud-light.svg" />
  <img alt="Fernando Leyton — Bento Grid de Proyectos y Telemetría en Vivo" src="./assets/bento-hud-dark.svg" width="100%" />
</picture>

<br />

<details>
<summary><b>01 · portal-wiki</b> — Monorepo Empresarial &amp; SSO en Memoria <code>41 Workspaces · 35 Apps React 19 · 0 iframes</code></summary>

- **Federación sin `<iframe />`:** Grafo unificado en **Vite 8 (`Rolldown`) + Turborepo**, bus de sesión compartida (`@portal-wiki/sso-core`), enrutamiento modular (`@portal-wiki/router-shim`) y aislamiento CSS recursivo (`[data-pw-app]`).
- **Ecosistema Operativo:** ERP de gastos, CRM comercial omnicanal, control de asistencia y fuerza laboral, licitaciones B2G y radar de renovaciones (*Cold Data*), *WorkManager PMS* multi-área, bodega, flota, GIS y reportabilidad *Four-Eyes*.
- **Seguridad & FinOps:** Gobernanza IAM **Zero-Read (`RBAC + ABAC + ReBAC`)** con *Custom Claims* `< 900 B`, reglas CEL con presupuesto AST auditado y flujos transaccionales/webhooks **Postmark** en Cloud Functions Gen 2 (Node.js 22).
</details>

<details>
<summary><b>02 · web-hosting</b> — Plataforma Multi-Sitio SSG/SSR <i>Self-Healing</i> <code>Next.js 16 · Sello Oro &gt;=95/100 · OIDC</code></summary>

- **Ingeniería Autónoma:** Motores de autorreparación (`heal-monorepo`), bloques de documentación viva (`AUTO-DOC`) sincronizados desde la configuración real, generador *Poka-Yoke* para nuevos sitios y *scorecard* determinista en CI.
- **Seguridad & Cumplimiento:** Aislamiento IAM vía **Workload Identity Federation (OIDC)** sin llaves estáticas, backend compartido con **Zod + Cloudflare Turnstile**, cumplimiento **Ley N° 21.719**, `HSTS + CSP` estrictos y `MTA-STS` (RFC 8461).
</details>

<details>
<summary><b>03 · prt-patentes</b> — Ingeniería Regulatoria SSOT, Visión ANPR &amp; BigQuery <code>LPR 3N+2 · +80M filas · Comité IA</code></summary>

- **Visión Computacional & Pista:** Redes de lectura automática de patentes **LPR/ANPR (`3N + 2` cámaras por planta)**, circuito VMS optimizado y paneles de tiempo medio de espera en ventana móvil (`2h @ 5s` sobre Redis, SQL e ITSAPI/MQTT).
- **Datos & CAD Paramétrico:** **162 planos CAD `.svg`** en 14 capas AIA/ISO, econometría `P × Q` (Monte Carlo y sensibilidad de Sobol) sobre **+80 millones de registros en Google BigQuery** y presentaciones interactivas `16:9` con cartografía 3D aditiva.
- **IA Híbrida:** Comité experto multi-agente (*Gemini 2.5 Flash/Pro* + auditor *Red-Team*) acoplado a calculadoras regulatorias deterministas y memoria continua curada.
</details>

<details>
<summary><b>04 · marketing</b> — Gobernanza MarTech B2B &amp; <i>Docs-as-Code</i> <code>Google Ads API · GTM v4 · GA4</code></summary>

- **Contratos de Medición:** Estandarización de `dataLayer`, atribución UTM persistente, exclusión automática de pruebas internas, separación estricta `wa.me/` vs `tel:` y respaldos JSON versionados de contenedores GTM.
- **Adquisición B2B por API:** Arquitectura dual para nichos industriales (raíces B2B en concordancia de Frase + escudos de palabras negativas verificados vía **Google Ads API** con `0%` concordancia amplia) y reportabilidad continua por semana ISO.
</details>

<details>
<summary><b>⚡ Bitácora de Decisiones &amp; Aprendizajes en Producción + Stack Completo</b></summary>

| Principio | Aprendizaje Aplicado en Producción |
| :--- | :--- |
| **IA + Determinismo** | Los LLMs auditan pliegos y contexto, pero tarifas, garantías en UF y puntajes se ejecutan siempre en motores deterministas verificados. |
| **FinOps Zero-Read** | Deduplicar claves canónicas (`-K`), proyectar permisos en *Custom Claims* `< 900 B` y auditar el AST CEL (`<= 950K` chars) elimina lecturas fantasma. |
| **0 `<iframe />` SSO** | Montar 35 apps en un mismo DOM erradica bloqueos *Cross-Origin* de IndexedDB, doble barra móvil y compila todo el grafo en segundos con `Rolldown`. |
| **Paralelismo sin Choques** | Fragmentos atómicos (`changelog.d/`) + tablas `AUTO-DOC` en CI eliminan conflictos de `merge` cuando colaboran personas y agentes IA. |
| **Dato Fuente Puro** | Prohibir parches nominales en cliente y modelar flujos sobre tuplas conservativas mantiene paridad 1:1 entre gráficos y tablas. |
| **Último Kilómetro** | Ningún sitio enciende pauta sin `dataLayer` + `CSP`; los reportes SMTP corporativos usan enlaces *first-party* (anti-URIBL) + `MTA-STS`. |

<br />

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
</details>

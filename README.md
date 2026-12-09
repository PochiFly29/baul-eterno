# Baúl Eterno — Plataforma Full Stack de Resguardo de Legado Personal

Plataforma web y móvil híbrida para centralizar y proteger pólizas de seguro, inventario patrimonial/digital, documentos cifrados y cartas póstumas, habilitando su entrega ordenada y verificada a personas de confianza (**albaceas**) ante contingencias.

> **Demo en video:** *(Agrega aquí el enlace a un video corto de 1–2 min en YouTube oculto o Loom)*  
> **Prototipo UI/UX:** [Ver prototipo interactivo en Figma](https://www.figma.com/proto/s6G2EQV48I6itrofIrnfEL/Baul-Eterno?node-id=0-1&t=US5Hg77S9L3U4a1T-1)  
> **Stack principal:** Ionic 9 · React 19 · TypeScript · Node.js 24 · Express 5 · PostgreSQL 16 · Docker Compose · Google Gemini API

---

## El problema que resuelve

Ante un fallecimiento o emergencia inesperada, las familias suelen desconocer qué **seguros de vida, salud o desgravamen** existen, dónde están los documentos clave o cuáles eran las instrucciones sobre cuentas digitales y voluntades personales. **Baúl Eterno** centraliza esta información bajo cifrado en servidor y un protocolo de verificación temporal (*Check-in* + plazo de gracia + alertas progresivas) que evita aperturas indebidas.

---

## Arquitectura del sistema

```mermaid
flowchart LR
    User["Usuario (Web / Móvil Ionic)"] --> Nginx["Frontend Ionic React (Nginx :8100)"]
    Nginx -->|"Axios + JWT"| API["Backend Node.js / Express (:3000)"]
    API --> DB["PostgreSQL 16 (11 tablas)"]
    API -->|"OAuth 2.0 + PKCE S256"| Google["Google Identity Platform"]
    API -->|"SMTP TLS"| Gmail["Gmail SMTP (Notificaciones + Adjuntos)"]
    API -->|"Multimodal + Chat"| Gemini["Google Gemini API"]
    API -->|"UF diaria (caché 6h)"| UF["mindicador.cl"]
```

---

## Funcionalidades destacadas

- **Cuenta dual y Modo Solo-Albacea:** Cada usuario puede gestionar su propia bóveda (**Mi Baúl**) con activación consciente guiada en 4 pasos, o ingresar exclusivamente como **Albacea** invitado para custodiar bóvedas de terceros sin mezclar vistas.
- **Pólizas + Lectura multimodal con IA + UF en vivo:** CRUD paginado de pólizas, **extracción automática desde PDF o foto mediante Google Gemini**, valorización patrimonial en tiempo real **CLP ↔ UF** (`mindicador.cl` con caché de 6 h) y **bóveda documental cifrada en reposo (AES-256-CBC)**.
- **Mensajes póstumos cifrados con adjuntos:** Cartas cifradas en servidor con **AES-256-CBC** (IV aleatorio) y archivos adjuntos cifrados, dirigidas tanto a albaceas como a destinatarios externos por correo electrónico (entregados automáticamente al liberarse la bóveda).
- **Kit de Emergencia PDF ultradiscreto con QR:** Generación dinámica en servidor (`pdfkit` + `qrcode`) de un comprobante imprimible con conteos y acceso rápido sin exponer datos sensibles.
- **Motor de vigilancia y contingencia:** *Check-in* configurable (`30/90/180/365` días), plazo de gracia (`3/7/14` días), aviso previo de 48 h a contacto de confianza, reporte familiar externo (`/consulta-familiar`) y liberación global auditada.
- **Consola de Administración y Soporte:** Tickets trazables (`TK-YYYY-XXXX`), reversión directa de aperturas indebidas, visor de certificados con hash **SHA-256** y bitácora de auditoría.

---

## Seguridad implementada

- **Autenticación robusta:** JWT con expiración controlada, `bcrypt` (10 rondas), validación de RUT chileno (Módulo 11) y **Google OAuth 2.0 (Authorization Code + `state` de un solo uso + PKCE `S256`)**.
- **Cifrado y privacidad:** Cifrado **AES-256-CBC** en mensajes póstumos y documentos adjuntos en reposo; sellado **SHA-256** en certificados de contingencia y tokens temporales.
- **Hardening API y contenedores:** `helmet`, CORS estricto por lista blanca (`FRONTEND_URL`), `express-rate-limit` en endpoints sensibles, consultas SQL 100% parametrizadas (`$1, $2...`) y contenedor backend ejecutándose con usuario sin privilegios (`USER node`).

---

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| **Frontend** | Ionic 9, React 19, TypeScript, React Router v6, Axios, Capacitor 8, Vite 8 |
| **Backend** | Node.js 24 LTS, Express 5 (MVC), `pg`, `helmet`, `cors`, `express-rate-limit`, `jsonwebtoken`, `bcrypt`, `multer`, `nodemailer`, `pdfkit`, `qrcode`, `crypto` |
| **Base de datos** | PostgreSQL 16 (11 tablas normalizadas, FKs en cascada, `CHECK`, índices) |
| **Integraciones** | Google OAuth 2.0 / OIDC, Google Gemini API, `mindicador.cl`, Gmail SMTP |
| **Testing** | **57 pruebas automatizadas** (`node:test` + Supertest en backend: 43; Vitest + Testing Library en frontend: 14) + suites E2E en Cypress + colección Postman |
| **Infraestructura** | Docker (multi-stage Alpine + Nginx SPA) y Docker Compose |

---

## Ejecución rápida con Docker Compose

### Requisitos
- **Docker Desktop** (o Docker Engine + Docker Compose)

```bash
# 1. Clonar el repositorio
git clone https://github.com/PochiFly29/baul-eterno.git
cd baul-eterno

# 2. Configurar variables de entorno
cp backend/.env.example backend/.env
# Edita backend/.env con tus claves (JWT_SECRET, AES_SECRET_KEY de 64 hex, y opcionalmente Google/Gemini/SMTP)

# 3. Levantar PostgreSQL + API + Frontend Nginx
docker compose up --build
```

Servicios disponibles:
- **Frontend (Nginx):** `http://localhost:8100`
- **API REST (Express):** `http://localhost:3000/api/test`
- **PostgreSQL 16:** `localhost:5433`

*(Las integraciones externas —Google OAuth, Gemini IA y SMTP— son opcionales: si no se configuran en `.env`, el sistema opera con respaldos locales y logs en consola).*

---

## Pruebas automatizadas

```bash
# Backend: 43 pruebas (unitarias + integración HTTP con Supertest)
cd backend
npm test

# Frontend: 14 pruebas unitarias con Vitest
cd frontend
npx vitest run
```

---

## Equipo y contexto

Proyecto desarrollado colaborativamente en un equipo de 4 integrantes para la asignatura **Ingeniería Web y Móvil** (PUCV).  
Este repositorio corresponde a mi copia personal de portafolio a partir del proyecto grupal original ([`FabianMaulen/Ingenieria-WEB-Y-MOVIL`](https://github.com/FabianMaulen/Ingenieria-WEB-Y-MOVIL)), donde participé en el **modelado relacional PostgreSQL, diseño y validación de endpoints REST, pruebas funcionales/Postman, y refinamientos finales de seguridad y experiencia de usuario** (junto a Fabián Maulén, Dania Ahuelicán y Mariana Llime).

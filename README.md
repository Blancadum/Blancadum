# Blanca de Uña Martín

<p align="left">
  <strong>Full Stack Developer • Especialista en IA Generativa & Agentes • Perfil híbrido psi-tech</strong><br>
  <em>Desarrollo de software robusto, arquitecturas RAG, sistemas multiagente y diseño centrado en la persona (UX).</em>
</p>

<p align="left">
  <a href="https://linkedin.com/in/blancadeuna"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://docs.google.com/document/d/1G0Rb6__ahn42j6BckkFq-OpY_ET4JyEOgouNBg9q5Oc/edit?usp=drive_link"><img src="https://img.shields.io/badge/CV_ATS_(Google_Docs)-4285F4?style=for-the-badge&logo=googledocs&logoColor=white" alt="CV Google Docs"/></a>
  <a href="https://drive.google.com/file/d/1q8nAUcX96KDHb_Yh9PqC4na8RRJ0GV_z/view?style=drive_link"><img src="https://img.shields.io/badge/CV_(PDF)-1B365D?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="CV PDF"/></a>
  <a href="https://www.credly.com/users/blancadeuna"><img src="https://img.shields.io/badge/Credly_Insignias-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/></a>
  <a href="https://www.psiqfly.com/"><img src="https://img.shields.io/badge/PsiqFly-00C7B7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="PsiqFly"/></a>
  <a href="https://ioc.82.70.94.32.sslip.io/"><img src="https://img.shields.io/badge/IOC_Tracker-005A9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="IOC Tracker"/></a>
  <a href="https://82.70.94.32.sslip.io/"><img src="https://img.shields.io/badge/MiCampus-4F46E5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="MiCampus"/></a>
</p>

---

### 🧬 Sobre mí
Graduada y con dos másteres en **Psicología (UOC e ISEP)**, combino rigor analítico, metodología experimental y visión centrada en el usuario con ingeniería de software moderna (**Java, Spring Boot, React, Angular, Node.js**) y especialización en **IA Generativa y Sistemas Multiagente**. 

Apasionada por el código limpio (*Clean Code*), la integración continua, el desarrollo guiado por especificaciones (*Spec-Driven Development*) y la soberanía de datos mediante LLMs en local.

---

## 🚀 Proyectos destacados

### 📊 [IOC Tracker](https://ioc.82.70.94.32.sslip.io/) — Expediente Académico, Worker 24/7 & Extensión Chrome *(Web en vivo · Repo privado)*
> Aplicación web PWA, extensión de Chrome (Manifest V3) y worker multiusuario 24/7 para el alumnado del Institut Obert de Catalunya (IOC), conectada directamente con la API REST oficial de Moodle. Disponible en **Català, Español e English**.
- **Home con Pizarra IA & UX cuidada:** Resume automáticamente boletines y mensajes de foros (Gemini / OpenAI con API Key propia o resumen local), modo diurno/nocturno con persistencia por dispositivo y cuenta, y alertas visuales de nuevas notas y avisos.
- **Seguimiento Académico Completo:** Notas directas (`EAC`, `EAF`, tareas) con *feedback* del profesorado, medias provisionales `RA/AC`, cálculo global/ponderado del ciclo, informes en **PDF**, copias locales y agenda To-Do exportable a calendario (`.ics`).
- **Bots Bidireccionales en Telegram:** Servicio en **Node.js + SQLite** (tokens cifrados con **AES-256-GCM**) que separa alertas de notas y tablones/urgentes con webhooks interactivos (`/notas`, `/media`, `/forzar`, `/avisos`, `/todo`, `/resumen`).
- **Calidad & CI/CD:** Despliegue continuo en **Oracle Cloud (Docker + Caddy + GitHub Actions)**, **56 tests unitarios** con Vitest (**96,9 %** de cobertura en dominio/servicios/UI), **0 vulnerabilidades** en `npm audit` y **SonarQube Quality Gate Passed (A/A/A/A)**.
- **Stack:** `TypeScript` • `Vite` • `Node.js` • `SQLite` • `Docker` • `Vitest` • `SonarQube` • `Telegram Bot API` • `Chrome Extension MV3`

### 🧠 [MiCampus](https://82.70.94.32.sslip.io/) — Hub Educativo & Tutor IA Local (Hermes) *(Web en vivo · Repo privado)*
> Plataforma web modular para centralizar formaciones técnicas simultáneas (DAW, bootcamps de IA y SEPE), rompiendo el estudio en silos mediante un núcleo transversal (*Second Brain*) que organiza apuntes, glosarios, quizzes y competencias.
- **Módulo transversal "Brain":** Agrupación y tracking 360° del aprendizaje por competencias transversales, mitigando la sobrecarga de información.
- **IA Local (Proyecto Hermes):** Asistente conversacional privado ejecutado en local mediante **Ollama** (Llama 3.1 / Qwen 2.5), con 0 coste de API y total privacidad.
- **Omnicanalidad & Calidad:** Integración con **Telegram Bot API**, visor interactivo de apuntes en Markdown, quizzes de repaso, cobertura con **JaCoCo** y **SonarQube Quality Gate Passed**.
- **Stack:** `Java` • `Spring Boot` • `React` • `Vite` • `Ollama` • `Telegram Bot API` • `SonarQube` • `Tailwind CSS`

### 🩺 [PsiQFly®](https://www.psiqfly.com/) — Salud Mental & Mitigación de Sesgos
> Progressive Web App (PWA) de entrenamiento clínico y simulación interactiva orientada a mitigar sesgos diagnósticos en psicología.
- Arquitectura MERN completa con autenticación segura JWT y endpoints RESTful.
- Validación empírica con Trabajo de Fin de Máster publicado en el repositorio institucional ISEP.
- **Stack:** `MongoDB` • `Express` • `React` • `Node.js` • `JWT` • `Scrum`

### 💻 [FullstackDevLovers](https://fullstack-dev-lovers.vercel.app/) — Plataforma Educativa Tech
> Plataforma web integral orientada a acelerar el aprendizaje práctico de desarrollo Full Stack.
- Integración de agentes conversacionales para tutorización técnica guiada en tiempo real.
- Optimización de Core Web Vitals (**95+ en PageSpeed**) y despliegue continuo en Vercel.
- **Stack:** `React` • `Node.js` • `Express` • `Vercel` • `SEO On-Page`

---

## 🛠️ Stack Tecnológico & Herramientas

#### Lenguajes & Backend
<p align="left">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

#### Frontend & UI
<p align="left">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
</p>

#### IA Generativa, Agentes & Cloud
<p align="left">
  <img src="https://img.shields.io/badge/Ollama_(Local_LLMs)-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/>
  <img src="https://img.shields.io/badge/Microsoft_Azure_AI-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure AI"/>
  <img src="https://img.shields.io/badge/AWS_Bedrock-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS Bedrock"/>
  <img src="https://img.shields.io/badge/Model_Context_Protocol-412991?style=for-the-badge&logoColor=white" alt="MCP"/>
  <img src="https://img.shields.io/badge/GitHub_Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white" alt="Copilot"/>
</p>

#### Bases de Datos, Calidad & DevOps
<p align="left">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/MongoDB-13AA52?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" alt="SonarQube"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
</p>

---

## 🗂️ Repositorios & Formación Práctica

<details>
  <summary><strong>MiniLearnings</strong> (proyectos de consolidación)</summary>

- [Comandas](https://github.com/MiniLearnings/Comandas)
- [Cajero](https://github.com/MiniLearnings/Cajero)
- [Carrito](https://github.com/MiniLearnings/Carrito)
- [CasinoPokemon](https://github.com/MiniLearnings/CasinoPokemon)
- [LoboGAME](https://github.com/MiniLearnings/LoboGAME)
- [Hacker](https://github.com/MiniLearnings/Hacker)
- [Supervivientes](https://github.com/MiniLearnings/Supervivientes)
- [Tiendaonline](https://github.com/MiniLearnings/Tiendaonline)
- [RosaliaShow](https://github.com/MiniLearnings/RosaliaShow)

</details>

<details>
  <summary><strong>My-Ironhack-lab</strong> (+30 labs intensivos Full Stack)</summary>

<details>
  <summary><strong>&nbsp;&nbsp;&nbsp;⚛️ React</strong></summary>

- [lab-react-iron-travels](https://github.com/My-Ironhack-lab/lab-react-iron-travels)
- [lab-react-stack-tracker](https://github.com/My-Ironhack-lab/lab-react-stack-tracker)
- [lab-react-cohort-tools](https://github.com/My-Ironhack-lab/lab-react-cohort-tools)
- [lab-react-tweets-vite](https://github.com/My-Ironhack-lab/lab-react-tweets-vite)
- [lab-profile-app-vite](https://github.com/My-Ironhack-lab/lab-profile-app-vite)
- [iron-brite](https://github.com/My-Ironhack-lab/iron-brite)
- [lab-react-fake-store](https://github.com/My-Ironhack-lab/lab-react-fake-store)
- [react-list-use-effect-lab](https://github.com/My-Ironhack-lab/react-list-use-effect-lab)
- [lab-react-forms](https://github.com/My-Ironhack-lab/lab-react-forms)
- [lab-react-ironnutrition-vite](https://github.com/My-Ironhack-lab/lab-react-ironnutrition-vite)
- [lab-thinking-in-react-vite](https://github.com/My-Ironhack-lab/lab-thinking-in-react-vite)
- [lab-react-exponents-counter](https://github.com/My-Ironhack-lab/lab-react-exponents-counter)
- [react-got](https://github.com/My-Ironhack-lab/react-got)
- [lab-hello-react-vite](https://github.com/My-Ironhack-lab/lab-hello-react-vite)
- [lab-react-state-training](https://github.com/My-Ironhack-lab/lab-react-state-training)
- [lab-react-props-training](https://github.com/My-Ironhack-lab/lab-react-props-training)
- [lab-react-discord-hero](https://github.com/My-Ironhack-lab/lab-react-discord-hero)
- [lab-react-ironbeers-vite](https://github.com/My-Ironhack-lab/lab-react-ironbeers-vite)

</details>

<details>
  <summary><strong>&nbsp;&nbsp;&nbsp;🟩 Node / Express / MongoDB</strong></summary>

- [lab-intro-node](https://github.com/My-Ironhack-lab/lab-intro-node)
- [lab-express-basic-server](https://github.com/My-Ironhack-lab/lab-express-basic-server)
- [lab-express-mongoose-recipes-v2](https://github.com/My-Ironhack-lab/lab-express-mongoose-recipes-v2)
- [lab-advanced-querying-mongo-v2](https://github.com/My-Ironhack-lab/lab-advanced-querying-mongo-v2)
- [lesson-code-h-react-authentication-backend](https://github.com/My-Ironhack-lab/lesson-code-h-react-authentication-backend)
- [ih-lab-login-access](https://github.com/My-Ironhack-lab/ih-lab-login-access)

</details>

<details>
  <summary><strong>&nbsp;&nbsp;&nbsp;🟨 JavaScript / DOM</strong></summary>

- [lab-js-countdown](https://github.com/My-Ironhack-lab/lab-js-countdown)
- [lab-js-challenges](https://github.com/My-Ironhack-lab/lab-js-challenges)
- [lab-js-challenges-2](https://github.com/My-Ironhack-lab/lab-js-challenges-2)
- [lab-js-expense-tracker](https://github.com/My-Ironhack-lab/lab-js-expense-tracker)
- [lab-js-functions-and-arrays](https://github.com/My-Ironhack-lab/lab-js-functions-and-arrays)
- [lab-javascript-basic-algorithms](https://github.com/My-Ironhack-lab/lab-javascript-basic-algorithms)
- [lab-javascript-book-objects](https://github.com/My-Ironhack-lab/lab-javascript-book-objects)
- [lab-javascript-vikings](https://github.com/My-Ironhack-lab/lab-javascript-vikings)
- [lab-js-presidents](https://github.com/My-Ironhack-lab/lab-js-presidents)
- [lab-js-data-types](https://github.com/My-Ironhack-lab/lab-js-data-types)
- [lab-js-strings-cardio](https://github.com/My-Ironhack-lab/lab-js-strings-cardio)
- [lab-es6-promises](https://github.com/My-Ironhack-lab/lab-es6-promises)
- [lab-dom-ironcontacts](https://github.com/My-Ironhack-lab/lab-dom-ironcontacts)
- [lab-dom-race-car](https://github.com/My-Ironhack-lab/lab-dom-race-car)
- [js-dom-manuputation](https://github.com/My-Ironhack-lab/js-dom-manuputation)

</details>

<details>
  <summary><strong>&nbsp;&nbsp;&nbsp;🎨 HTML / CSS</strong></summary>

- [lab-html-exercise](https://github.com/My-Ironhack-lab/lab-html-exercise)
- [lab-css-recipes-clone](https://github.com/My-Ironhack-lab/lab-css-recipes-clone)
- [lab-css-spotify-clone](https://github.com/My-Ironhack-lab/lab-css-spotify-clone)
- [lab-css-ironhack-news](https://github.com/My-Ironhack-lab/lab-css-ironhack-news)
- [iron-helicopter](https://github.com/My-Ironhack-lab/iron-helicopter)

</details>

</details>

---

## 🎯 Enfoque Actual & Objetivos 2026

- 🤖 **Arquitecturas RAG & Sistemas Multiagente:** Integración de protocolos MCP, Agent Framework y modelos open-source (IBM Granite, Llama 3.1).
- ☕ **Backend Empresarial:** Profundización en microservicios, seguridad y persistencia avanzada con Java, Spring Boot y JPA/Hibernate.
- 📐 **Spec-Driven Development (SDD):** Desarrollo guiado por especificaciones con GitHub Spec Kit y Sandboxes seguros.
- 🧠 **Soluciones PsyTech:** Construcción de productos donde la psicología aplicada y la IA optimicen la experiencia humana y el aprendizaje.

---

## 📫 Conecta conmigo

- **LinkedIn:** [linkedin.com/in/blancadeuna](https://www.linkedin.com/in/blancadeuna)
- **Email:** blancadum@gmail.com

---

<p align="center">
  <em>«El código más potente es el que comprende las necesidades humanas que hay detrás de la pantalla.»</em>
</p>

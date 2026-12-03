<h1 align="center">Oscar Guzmán</h1>
<p align="center">
  <b>Desarrollador de IA y automatización</b> · Guadalajara, México 🇲🇽<br>
  Agentes con LLMs · Automatización con n8n · Backends con FastAPI · Visión por computadora
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/oscar-guzman-496329280"><img src="https://img.shields.io/badge/LinkedIn-Contáctame-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:oscar.david.guzman.mares2004@gmail.com"><img src="https://img.shields.io/badge/Gmail-Escríbeme-EA4335?logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="mailto:oscar.guzman@antropa.ai"><img src="https://img.shields.io/badge/ANTROPA-Correo-111111?logo=maildotru&logoColor=white" alt="Correo ANTROPA"></a>
  <img src="https://img.shields.io/badge/Disponible-freelance%20y%20empleo-2EA043" alt="Disponible">
</p>

---

Estudio la **Licenciatura en Inteligencia Artificial y Ciencia de Datos** (CUGDL, Universidad de Guadalajara) y ya construyo sistemas que la gente usa: asistentes de voz que funcionan sin internet, plataformas con recomendaciones hechas con ML, bots de WhatsApp para negocios y APIs en producción.

Me gusta llevar la IA del notebook al producto: **datos limpios, métricas honestas, código que se despliega y seguridad desde el diseño.**

## 💼 Qué puedo hacer por tu negocio

| Servicio | Ejemplos |
|---|---|
| 🤖 **Agentes y asistentes con IA** | Chatbots que responden con la información de tu empresa (RAG), asistentes de voz, agentes que usan herramientas y piden autorización antes de actuar. |
| ⚙️ **Automatización de procesos** | Flujos con n8n: atención por WhatsApp, captura de leads, correos y reportes automáticos, conexión entre CRMs y hojas de cálculo. |
| 🔌 **APIs y plataformas web** | Backends con FastAPI, MongoDB y PostgreSQL, autenticación JWT, paneles de administración en React y despliegue en Vercel o Docker. |
| 👁️ **Visión por computadora** | Clasificación y detección de objetos (YOLO, MobileNet), conteo en video y modelos optimizados con ONNX para que corran en tiempo real. |

## 🚀 Proyectos destacados

### 🎙️ [Odelan](https://github.com/Oscario04/odelan): asistente personal por voz, 100 % local
Un agente que investiga, organiza, redacta y ejecuta tareas en la Mac. **Pide autorización antes de cualquier acción con efectos.**
- **Palabra de activación propia:** un detector ligero (~2 % de un núcleo) escucha "Odelan" y Whisper lo confirma. Lo entrené solo con voces sintéticas.
- **Cerebro híbrido:** usa OpenAI o un modelo local con Ollama (qwen), y guarda memoria con embeddings locales.
- **Voz natural** con Kokoro. Puedes interrumpirlo diciendo su nombre.
- **Herramientas:** correo (Gmail, IMAP y Microsoft), agenda, navegador con un perfil aislado, Telegram, recordatorios y control de apps de macOS con una app propia en Swift.
- **Privacidad:** el audio nunca sale de la computadora. Tiene niveles de permiso: libre, pide un "sí" o bloqueado (contraseñas, tarjetas y descargas).
- **Interfaz en pixel art** dibujada con código, sin imágenes.

`Python` `FastAPI` `Ollama` `Whisper` `Kokoro` `Swift` `JavaScript`

### 🌮 [NutriVisión MX](https://github.com/Oscario04/nutrivision-mx): platillos mexicanos y calorías en tiempo real
Apuntas la cámara a tu plato y te dice qué platillo es y cuántas calorías tiene aproximadamente, **sin mandar la foto a ningún servidor**.
- **F1 macro de 0.859** y exactitud top-3 de 0.965 en 9 clases (9,466 imágenes, sin fuga entre particiones, con duplicados detectados por pHash).
- **68 FPS en CPU** con ONNX. Elegí MobileNetV3 sobre EfficientNet porque, con el mismo F1, es **1.75 veces más rápido**.
- La validé con un conjunto independiente (ISIA Food-500) y le puse un umbral de confianza: cuando duda, lo dice.

`PyTorch` `MobileNetV3` `ONNX Runtime` `OpenCV`

### 📍 GDL Qué Hacer: eventos en Guadalajara con recomendaciones personalizadas
Plataforma completa que recolecta eventos de varias fuentes, los normaliza y los geocodifica, **califica su calidad con ML** y recomienda planes a cada usuario.
- Pipeline automático con GitHub Actions (cron): scraping, normalización, puntaje de calidad, y publicación o revisión manual.
- Recomendaciones con TF-IDF, KNN y SVM, con solución para usuarios nuevos (*cold start*).
- Frontend en React y TypeScript con autenticación JWT y un panel de administración con cola de revisión.

`FastAPI` `MongoDB Atlas` `scikit-learn` `React` `TypeScript` `GitHub Actions` `Vercel` · [Frontend](https://github.com/Oscario04/GdlQueHacerFront)

### ⚛️ [Quantum K-Means](https://github.com/Oscario04/quantum-kmeans): tesis de investigación
Comparo K-Means cuántico (Qiskit, *swap test*) contra K-Means clásico en 4 familias de datos (gaussianos, lunas, espirales y con valores atípicos), de 2 a 32 dimensiones. Mido el efecto del ruido cuántico y del número de *shots*, con 25 repeticiones por configuración.

`Qiskit` `Qiskit Aer` `scikit-learn` `Python`

### 👁️ [Conteo de objetos con YOLO](https://github.com/Oscario04/Vision-Por-computadoras-YOLO)
Detección y conteo de objetos en video desde la cámara del celular, con evidencia en video y capturas.

`YOLO` `OpenCV` `Python`

### 🏢 [Devlisis API](https://github.com/Oscario04/devlisisback): backend de captura de leads
API para mi marca **Devlisis**: recibe leads de la landing, los guarda y avisa por correo. Está organizada por capas (rutas, servicios, repositorios y esquemas) y desplegada en Vercel.

`FastAPI` `Pydantic v2` `MongoDB` `SMTP` `Vercel`

## 🧰 Experiencia con clientes (código privado)

- **ANTROPA Academy:** plataforma de cursos en línea (LMS) con sitio público y paneles para administración, instructores y estudiantes, con inscripciones, pagos, progreso, certificados y funciones con IA. Hecha con React, FastAPI, MongoDB y Docker.
- **Bot de WhatsApp con n8n** para un negocio de distribución: atención y pedidos automatizados.
- **Detección de marcas con IA** para campañas de medios: backend con FastAPI y PostgreSQL, con análisis de detecciones y reportes.
- **Sistemas de punto de venta, fletes y conciliación de pagos y facturas:** backends y frontends a la medida.

## 🛠️ Herramientas

**IA y datos:** Python · PyTorch · scikit-learn · LangChain / LangGraph · OpenAI API · Ollama · RAG y embeddings · Whisper · YOLO · ONNX · Qiskit
**Automatización:** n8n · webhooks · WhatsApp · GitHub Actions · scraping
**Backend:** FastAPI · Pydantic · MongoDB · PostgreSQL / PostGIS · JWT · Docker
**Frontend:** React · TypeScript · Tailwind · Vite
**Otros:** Swift (macOS) · Git · Vercel · Linux

## 📫 Contacto

¿Tienes un proceso que quieres automatizar o una vacante de IA? Escríbeme y te respondo en menos de 24 horas.

- 💼 **LinkedIn:** [oscar-guzman-496329280](https://www.linkedin.com/in/oscar-guzman-496329280)
- ✉️ **Correo:** [oscar.david.guzman.mares2004@gmail.com](mailto:oscar.david.guzman.mares2004@gmail.com)
- ✉️ **Correo ANTROPA:** [oscar.guzman@antropa.ai](mailto:oscar.guzman@antropa.ai)

---

<details>
<summary>🇺🇸 English</summary>

I'm an **AI & automation developer** from Guadalajara, Mexico, studying AI & Data Science at the University of Guadalajara. I build LLM agents and voice assistants (fully local, with a custom wake word), n8n/WhatsApp automations, FastAPI backends and real-time computer-vision models (0.859 macro-F1 at 68 FPS on CPU). **Open to freelance projects and full-time remote roles.** Reach out on LinkedIn or by email.
</details>

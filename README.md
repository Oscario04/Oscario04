<p align="center">
  <img src="assets/banner-odelan.svg" width="100%" alt="Oscar Guzmán · Desarrollador de IA y automatización · Guadalajara, México">
</p>

<p align="center">
  <a href="https://oscario04.github.io"><img src="https://img.shields.io/badge/Sitio_web-oscario04.github.io-4cc9ff?style=flat-square&logo=googlechrome&logoColor=white" alt="Sitio web"></a>
  <a href="https://www.linkedin.com/in/oscar-guzman-496329280"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:oscar.david.guzman.mares2004@gmail.com"><img src="https://img.shields.io/badge/Email-1f2937?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="mailto:oscar.guzman@antropa.ai"><img src="https://img.shields.io/badge/ANTROPA-1f2937?style=flat-square&logo=maildotru&logoColor=white" alt="Correo ANTROPA"></a>
</p>

<p align="center">
  <a href="mailto:oscar.david.guzman.mares2004@gmail.com">oscar.david.guzman.mares2004@gmail.com</a> · <a href="mailto:oscar.guzman@antropa.ai">oscar.guzman@antropa.ai</a> · <a href="https://www.linkedin.com/in/oscar-guzman-496329280">LinkedIn</a> · <a href="https://oscario04.github.io">oscario04.github.io</a>
</p>

## Sobre mí

Desarrollador de inteligencia artificial y automatización en Guadalajara, México. Diseño y construyo sistemas de IA que operan en producción: agentes con LLMs, automatización de procesos de negocio, servicios backend y modelos de visión por computadora.

Mi trabajo cubre el ciclo completo: análisis del problema, datos, modelado, API, interfaz, despliegue y operación. Doy prioridad a la evaluación rigurosa, a la seguridad y al control de costos, incluido el uso de modelos locales cuando la privacidad o el presupuesto lo requieren.

Estudio la Licenciatura en Inteligencia Artificial y Ciencia de Datos en el CUGDL de la Universidad de Guadalajara, donde desarrollo una tesis sobre [clustering con computación cuántica](https://github.com/Oscario04/quantum-kmeans). Además, desarrollo proyectos para clientes bajo mi marca, Devlisis.

Abierto a colaborar en proyectos de IA y automatización.

<p align="center">
  <img src="assets/cifras.svg" width="100%" alt="6 proyectos destacados · F1 macro de 0.859 · 68 FPS en CPU · ~2% de CPU para la palabra de activación · 1,500 corridas experimentales">
</p>

## Áreas de trabajo

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Agentes y asistentes con LLMs</b>
      <ul>
        <li>RAG sobre documentación y datos internos</li>
        <li>Agentes con uso de herramientas (correo, calendario, web, archivos) y flujos de aprobación humana</li>
        <li>Asistentes de voz on-device: wake word, STT y TTS</li>
        <li>Arquitecturas híbridas OpenAI / Ollama con fallback automático</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>Automatización de procesos</b>
      <ul>
        <li>Flujos en n8n integrados con WhatsApp, CRMs, hojas de cálculo y APIs</li>
        <li>Captura y enrutamiento de leads con notificación en tiempo real</li>
        <li>Pipelines programados de ingesta y normalización de datos</li>
        <li>Reportes y notificaciones automatizadas</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Backend y plataformas</b>
      <ul>
        <li>APIs con FastAPI y Pydantic sobre MongoDB y PostgreSQL/PostGIS</li>
        <li>Autenticación JWT, control de acceso por rol, rate limiting y protección anti-bot</li>
        <li>Frontends en React y TypeScript</li>
        <li>Despliegue en Docker y Vercel, CI/CD con GitHub Actions</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>Visión por computadora</b>
      <ul>
        <li>Clasificación (MobileNetV3, EfficientNet) y detección y conteo de objetos (YOLO)</li>
        <li>Optimización de inferencia con ONNX Runtime para CPU</li>
        <li>Evaluación sin fuga de datos, con deduplicación perceptual y pruebas fuera de distribución</li>
      </ul>
    </td>
  </tr>
</table>

## Proyectos

<p align="center">
  <a href="https://github.com/Oscario04/odelan"><img src="assets/proyecto-odelan.svg" width="49%" alt="Odelan: asistente de voz 100 % local"></a>
  <a href="https://github.com/Oscario04/quantum-kmeans"><img src="assets/proyecto-quantum.svg" width="49%" alt="Quantum K-Means: tesis de clustering cuántico"></a>
  <a href="https://github.com/Oscario04/nutrivision-mx"><img src="assets/proyecto-nutrivision.svg" width="49%" alt="NutriVisión MX: platillos mexicanos y calorías en tiempo real"></a>
  <a href="https://github.com/Oscario04/GdlQueHacerFront"><img src="assets/proyecto-gdl.svg" width="49%" alt="GDL Qué Hacer: eventos con recomendaciones personalizadas"></a>
  <a href="https://github.com/Oscario04/Vision-Por-computadoras-YOLO"><img src="assets/proyecto-yolo.svg" width="49%" alt="Conteo de objetos con YOLO"></a>
  <a href="https://github.com/Oscario04/devlisisback"><img src="assets/proyecto-devlisis.svg" width="49%" alt="Devlisis API: backend de captura de leads"></a>
</p>

<details>
<summary><b>Notas técnicas</b></summary>
<br>

**Odelan.** Detección de wake word en dos etapas: un clasificador ligero, entrenado con voz sintética, filtra candidatos con ~2% de un núcleo y Whisper confirma. El agente combina OpenAI y Ollama (qwen) con fallback, memoria semántica con embeddings locales, TTS con Kokoro y un modelo de permisos de tres niveles (libre, con aprobación o bloqueado). La integración con macOS se hace con una app nativa en Swift.

**Quantum K-Means.** Estimación de distancias con swap-test (amplitude y angle embedding) en Qiskit Aer, comparada contra K-Means clásico en cuatro familias de datos, de 2 a 32 dimensiones. Bajo ruido simulado, el error del amplitude embedding crece 6.3 veces, contra 2.8 veces del angle embedding.

**NutriVisión MX.** 9,466 imágenes con particiones sin fuga (deduplicación con pHash y separación por clúster). MobileNetV3-Large alcanza el mismo F1 que EfficientNet-B0 con 1.75 veces menos latencia en ONNX. Validación externa con ISIA Food-500.

**GDL Qué Hacer.** Pipeline programado en GitHub Actions: scraping, geocodificación y puntuación de calidad con ML. Recomendaciones con TF-IDF, KNN y SVM, con manejo de cold start, y panel de moderación.

</details>

<details>
<summary><b>Proyectos con clientes</b> (código privado)</summary>
<br>

- **ANTROPA Academy:** LMS con portales de administración, instructores y estudiantes: inscripciones, pagos, seguimiento de progreso, certificados y funciones con IA. React, FastAPI, MongoDB y Docker.
- **Automatización de pedidos por WhatsApp** para una distribuidora, con n8n.
- **Detección de marcas con IA** en campañas de medios: backend con FastAPI y PostgreSQL, con análisis y reportes.
- **Sistemas a la medida** de punto de venta, logística de fletes y conciliación de pagos y facturas.

</details>

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,pytorch,sklearn,opencv,ts,react,tailwind,mongodb,postgres,docker,swift,git,githubactions,vercel,linux&perline=8" alt="Python, FastAPI, PyTorch, scikit-learn, OpenCV, TypeScript, React, Tailwind, MongoDB, PostgreSQL, Docker, Swift, Git, GitHub Actions, Vercel, Linux">
</p>
<p align="center">
  <code>LLMs</code> <code>RAG</code> <code>LangChain</code> <code>LangGraph</code> <code>Ollama</code> <code>Whisper</code> <code>YOLO</code> <code>ONNX</code> <code>Qiskit</code> <code>n8n</code>
</p>

## Contacto

Para proyectos y colaboraciones:

| | |
|---|---|
| Correo | [oscar.david.guzman.mares2004@gmail.com](mailto:oscar.david.guzman.mares2004@gmail.com) |
| Correo ANTROPA | [oscar.guzman@antropa.ai](mailto:oscar.guzman@antropa.ai) |
| LinkedIn | [linkedin.com/in/oscar-guzman-496329280](https://www.linkedin.com/in/oscar-guzman-496329280) |
| Sitio web | [oscario04.github.io](https://oscario04.github.io) |

<details>
<summary>English</summary>
<br>

AI and automation engineer based in Guadalajara, Mexico. I build production AI systems end to end: LLM agents with human-in-the-loop approvals, on-device voice assistants, n8n and API automations, FastAPI backends and real-time computer vision (0.859 macro-F1 at 68 FPS on CPU). B.Sc. candidate in AI and Data Science at the University of Guadalajara. Open to collaborating on AI and automation projects.

</details>

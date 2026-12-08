# Sistema de Respuestas Automáticas (SRA)

Caso de estudio. Prototipo que construí durante mi práctica profesional para el programa de Administración Financiera de la Universidad de Caldas, de marzo a agosto de 2026. El código es del programa y no es público.

**Rol:** único desarrollador · **Estado:** prototipo validado en un escenario controlado, no está en producción

## El problema

El programa recibe solicitudes por correo, y responder cada una a mano toma tiempo. SRA prepara un borrador de respuesta para que una persona solo lo revise, lo ajuste y lo apruebe.

## Cómo funciona

1. n8n recibe el correo y se lo entrega al backend.
2. Un flujo de agentes en LangGraph clasifica la solicitud, analiza los documentos adjuntos y redacta una respuesta.
3. Una persona revisa el borrador en el panel, lo edita si hace falta y lo aprueba.
4. n8n envía la respuesta.

```mermaid
flowchart LR
  IN[Correo entrante] --> N1[n8n]
  N1 --> API[FastAPI]
  API --> G[LangGraph: clasificar, analizar documentos, redactar]
  G --> LLM[Gemini / Groq]
  G --> P[Panel en React: revisión humana]
  P --> N2[n8n]
  N2 --> OUT[Respuesta enviada]
```

## Decisiones técnicas

- **Revisión humana antes de enviar.** Un error en un correo institucional cuesta más que el minuto que toma revisarlo.
- **LangGraph para los agentes.** Clasificar, analizar y redactar son pasos con estado y decisiones entre ellos, y un grafo los expresa mejor que una sola llamada al modelo.
- **Modelos por API con capa gratuita (Gemini y Groq).** Permitieron validar el prototipo sin costo para el programa.

## Stack

- **Backend:** Python, FastAPI, LangGraph
- **Frontend:** React
- **Automatización y modelos:** n8n, Gemini, Groq
- **Infraestructura:** VPS, Nginx, SSL, CI/CD
- **Calidad:** pytest, flake8, ESLint

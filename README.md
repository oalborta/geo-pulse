# GEO Pulse — AI Share of Voice & Brand Intelligence

Plataforma web modular para auditar la visibilidad, posicionamiento y veracidad de marca en motores de respuesta basados en Inteligencia Artificial (**GEO** — *Generative Engine Optimization*).

## Qué mide y resuelve

- **Share of Voice Ponderado:** Calcula la participación de visibilidad de una marca frente a sus competidores según frecuencia de mención y posición en el ranking de recomendación.
- **Análisis Multi-Motor:** Consulta y contrasta respuestas entre **Google Gemini** (con *Google Search Grounding* en vivo), **ChatGPT (OpenAI)**, **Claude (Anthropic)**, **Llama 3.3 (Groq)** y carga híbrida desde **Perplexity Web**.
- **Radar de Fuentes (Propias vs. Externas):** Extrae las URLs exactas consultadas por los modelos en tiempo real y separa el tráfico proveniente de dominios propios frente a prensa, reguladores y foros.
- **Control de Ficha de Verdad:** Cruza las respuestas generadas contra los datos oficiales vigentes de la marca para detectar información obsoleta o alucinaciones.
- **Evolución Mensual y Reporte Ejecutivo:** Registra cortes históricos con gráficos de tendencia, síntesis ejecutiva automática y exportación limpia a PDF/JSON.

## Arquitectura y Despliegue

- **Frontend:** HTML5, CSS3 y JavaScript vanilla autocontenido en un único archivo (`index.html`).
- **Persistencia:** Almacenamiento local en navegador (`localStorage`) con sincronización opcional en la nube mediante **Firebase Realtime Database**.
- **Seguridad de Credenciales (BYOK):** Las API keys se almacenan exclusivamente en el navegador del usuario final; no se guardan ni exponen llaves en el código fuente.

## Inicio Rápido

1. Abre la aplicación publicada en GitHub Pages (o localmente en tu navegador).
2. Ve a **⚙️ 8. APIs & Nube Firebase** e ingresa tus credenciales (puedes operar a costo $0 usando las capas gratuitas de **Google AI Studio** y **Groq**).
3. Selecciona o crea un perfil de industria con tu marca principal, dominio oficial y competidores.
4. Haz clic en **⚡ Auditar IAs en Vivo** para generar el diagnóstico.

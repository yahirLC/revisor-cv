# Revisor de CV

Una app web gratuita que analiza tu currículum con IA y te dice **qué corregir**, **qué te falta** y **qué cursos y certificaciones** te conviene sacar para hacerlo crecer.

👉 **Pruébala aquí:** https://yahirlc.github.io/revisor-cv/

## Qué hace

1. **Lee tu CV**: lo pegas o subes un PDF, Word (.docx) o .txt.
2. **Revisión rápida al instante**, sin IA y sin enviar nada: extensión, datos de contacto, LinkedIn/GitHub, logros con cifras, verbos de acción y secciones que faltan.
3. **Diagnóstico con IA**:
   - calificación de 0 a 100 en 6 áreas (formato, logros medibles, palabras clave ATS, habilidades, experiencia, formación)
   - correcciones por prioridad, con la frase original tachada y la reescritura sugerida
   - palabras clave que te faltan para tu puesto
4. **Preguntas**: la IA te pregunta lo que tu CV no dice (certificaciones, idiomas, proyectos, logros), además de tu nivel de inglés, tu tiempo y tu presupuesto.
5. **Plan a 90 días**:
   - cursos y certificaciones reales según tu presupuesto
   - proyectos para tu portafolio
   - frases listas para pegar en tu CV

   Lo puedes copiar en Markdown.

## Gratis, con tu propia clave

La app no tiene servidor. Cada persona usa **su propia clave gratuita** del proveedor que prefiera, y el CV viaja directo de su navegador a ese proveedor.

| Proveedor | Cómo obtener la clave | Notas |
|---|---|---|
| **Google Gemini** (recomendado) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | Muy buena calidad. En el plan gratis, Google puede usar lo que envías para mejorar sus productos. |
| **Groq** | [console.groq.com/keys](https://console.groq.com/keys) | Modelos abiertos, muy rápido. |
| **OpenRouter** | [openrouter.ai/keys](https://openrouter.ai/keys) | Usa los modelos terminados en `:free`. |
| **Ollama** | No necesita clave | La IA corre en tu PC y nada sale de tu equipo. Ver abajo. |

La clave solo se guarda en tu navegador si marcas "Recordar la clave". Nunca se sube a ningún lado más que al proveedor.

### Usar Ollama (100 % local)

1. Instala [Ollama](https://ollama.com) y descarga un modelo, por ejemplo `ollama pull qwen3`.
2. Permite que la página hable con Ollama. En PowerShell:
   ```powershell
   setx OLLAMA_ORIGINS "https://yahirlc.github.io"
   ```
   Luego cierra y vuelve a abrir Ollama.
3. En la app elige **Ollama** y pulsa **Cargar modelos**. El navegador puede pedirte permiso para acceder a la red local.

## Correr en tu computadora

Es un solo archivo HTML, sin dependencias que instalar:

```powershell
npx http-server . -p 8790
```

Abre http://localhost:8790.

## Tecnología

- HTML, CSS y JavaScript puros, en un solo archivo y sin frameworks.
- [pdf.js](https://mozilla.github.io/pdf.js/) y [mammoth.js](https://github.com/mwilliamson/mammoth.js) para leer PDF y Word en el navegador.
- APIs de Gemini y compatibles con OpenAI (Groq, OpenRouter, Ollama), con respuestas en JSON.

## Privacidad

- No hay backend, base de datos ni analíticas.
- Tu avance se guarda solo en el `localStorage` de tu navegador.
- El texto del CV se envía únicamente al proveedor de IA que elijas.

## Licencia

MIT. Úsalo, modifícalo y compártelo.

---

Hecho por Yahir · ¿Ideas o errores? Abre un [issue](https://github.com/yahirLC/revisor-cv/issues).

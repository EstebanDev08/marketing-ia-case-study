# Marketing IA · caso de estudio

> *Automatic animated short-video pipeline: a chain of LLM agents (writer, retention critic, art director, illustrator) with code validators, ElevenLabs voice, synthesized music, Remotion rendering and a vision-model QA loop.*

Sistema que genera videos verticales animados en 2D para TikTok y Reels, con contenido de valor para dueños de negocios pequeños. Va de un tema a un MP4 terminado sin edición manual.

> 🔒 El código es privado. Este repositorio documenta el problema, la arquitectura y las decisiones técnicas. Puedo mostrar el código en una entrevista.

![Fotogramas de un video generado](img/fotogramas.jpg)

## En números

| | |
|---|---|
| Código | ~3.400 líneas de TypeScript |
| Historia | 50+ commits, 8 rondas de mejora revisando videos reales |
| Stack | TypeScript · Node.js · Claude · ElevenLabs · Remotion (React) · Zod |

## Pipeline

```mermaid
flowchart LR
  T[Tema + planificador<br/>editorial] --> G[Guionista]
  G --> C[Crítico de retención]
  C --> V[Voz ElevenLabs<br/>+ alineación por palabra]
  V --> D[Director de arte<br/>storyboard validado con Zod]
  D --> I[Ilustrador SVG]
  I --> M[Música sintetizada<br/>+ efectos]
  M --> R[Render Remotion]
  R --> Q{QA visual<br/>modelo con visión}
  Q -- problemas graves --> D
  Q -- ok --> O[video.mp4 + caption]
```

## Decisiones técnicas que destaco

- **Reglas con fuente, no ocurrencias:** cada regla que se inyecta en los prompts (ganchos, ritmo, retención) tiene un código que apunta a la investigación de donde salió.
- **El LLM propone y el código valida:** el guion pasa por un validador (gancho, palabras prohibidas, llamado a la acción) y el storyboard por otro (fotograma 0, ritmo de máximo 3 s por plano, tiempo en pantalla del presentador). Lo que no cumple, se corrige antes de gastar en render.
- **QA con los ojos del modelo:** después del render, un modelo con visión mira fotogramas reales; los problemas graves vuelven al director en modo corrección y se re-renderiza.
- **Cada llamada es independiente:** todo el contexto (marca, reglas, historial) va en el prompt, sin depender de una conversación, para que sea reproducible.
- **Sin derechos de autor de por medio:** la música es original, sintetizada en código.
- **Re-hacer un solo paso:** `--rehacer director` reutiliza lo anterior y solo regenera desde ese paso.

## Autor

Esteban Solarte, desarrollador backend (Node.js, TypeScript) con foco en IA aplicada · [Portafolio](https://estebandev-portfolio.netlify.app) · [GitHub](https://github.com/EstebanDev08)

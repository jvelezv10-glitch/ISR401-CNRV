# Verificación de la salida de ChatGPT

Revisamos cada requisito candidato de `salida_chatgpt.md` contra las respuestas de `entrada_nexora01.md`. Para cada uno comprobamos dos cosas: si lo que pide sale de lo que dijo el participante y si las preguntas que cita ChatGPT de verdad lo respaldan.

Fecha de la verificación: 30/11/2026.

| RC | ¿Lo respalda la entrevista? | Qué encontramos | Decisión |
|---|---|---|---|
| RC-01 | Sí | En P1 busca en páginas web y en P2 dice que muchos profesionales no están en internet. | Se mantiene |
| RC-02 | Sí, con una cita mal puesta | P2 lo respalda (a veces no ofrecen el servicio que necesita). P15 no habla de buscar: solo describe su negocio. | Se mantiene; se quita P15 |
| RC-03 | Sí | En P6 prefiere al profesional cerca de donde vive. | Se mantiene |
| RC-04 | Sí, con una cita mal puesta | P18 lo respalda (las actividades del negocio). P15 no. | Se mantiene; se quita P15 |
| RC-05 | Sí | P4 (experiencia) y P18 (años en el mercado). | Se mantiene |
| RC-06 | Sí | P5, P7 y P20 hablan de fotos de trabajos anteriores. | Se mantiene |
| RC-07 | Sí, pero fuera del alcance | P4 y P7 mencionan opiniones de clientes anteriores, pero el alcance de NEXORA no incluye reseñas. ChatGPT también lo marcó para validar. | Queda en revisión |
| RC-08 | No | En P18 el participante no mencionó teléfono ni dirección, y en P20 la frase "medios de contacto" está en la pregunta, no en su respuesta. P6 habla de reunirse en persona. El requisito sale del alcance que pusimos en la instrucción, no de la entrevista. | Se mantiene porque está en el alcance del PFC, pero su fuente es el alcance, no Nexora-01 |
| RC-09 | Sí | P16 indica que usa redes sociales para llegar a clientes nuevos; P17 y P19 muestran sus dificultades para promocionar el negocio en medios digitales. | Se mantiene |
| RC-10 | Sí, pero no se puede verificar | P17 y P19 muestran poca experiencia con publicidad digital. "Fácil de comprender y utilizar" no se puede medir. | Se reescribe con un criterio medible |

## Resultado

- 5 de 10 requisitos estaban bien tal como los dio ChatGPT (RC-01, RC-03, RC-05, RC-06 y RC-09).
- 3 tenían errores de trazabilidad: RC-02 y RC-04 citaban P15 sin que esa respuesta los respalde, y RC-08 citaba preguntas que no lo respaldan.
- 1 estaba fuera del alcance del sistema (RC-07).
- 1 no se podía verificar (RC-10).

ChatGPT sí ayudó a ordenar la entrevista en requisitos en poco tiempo, pero las citas a las preguntas no se pueden aceptar sin revisarlas una por una. Los requisitos corregidos están en `requisitos_verificados.md` y son los que se cargan en Jira.

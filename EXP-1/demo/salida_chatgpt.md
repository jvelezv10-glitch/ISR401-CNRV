# Salida de ChatGPT (modelo 6, aplicación de escritorio, 30/11/2026)

Respuesta copiada tal como la dio la herramienta a la instrucción de `instruccion.txt`. Capturas en `figuras/chatgpt_02_instruccion_2026-11-30.png`, `figuras/chatgpt_03_salida_2026-11-30.png` y `figuras/chatgpt_04_observaciones_2026-11-30.png`.

---

A partir de las respuestas de la entrevista de **NEXORA-01**, se identifican los siguientes requisitos candidatos. Se consideran tanto las necesidades de los clientes como las de los propietarios de establecimientos comerciales.

Los requisitos están redactados desde la perspectiva del sistema, evitando agregar funcionalidades que no estén respaldadas por la entrevista o por el alcance definido para NEXORA.

## 1. Lista de requisitos candidatos

| Código | Requisito candidato | Tipo | Pregunta |
|---|---|---|---|
| RC-01 | El sistema deberá permitir consultar perfiles de profesionales independientes y establecimientos comerciales que ofrezcan servicios. | Funcional | P1, P2 |
| RC-02 | El sistema deberá permitir buscar profesionales y establecimientos según el servicio que ofrecen. | Funcional | P2, P15 |
| RC-03 | El sistema deberá permitir localizar profesionales y establecimientos según su ubicación geográfica, incluyendo ciudad, cantón o sector. | Funcional | P6 |
| RC-04 | El sistema deberá mostrar información sobre los servicios y actividades que ofrecen los profesionales y establecimientos comerciales. | Funcional | P2, P15, P18 |
| RC-05 | El sistema deberá permitir visualizar información sobre la experiencia de los profesionales y los años de trayectoria de los establecimientos comerciales. | Funcional | P4, P18 |
| RC-06 | El sistema deberá permitir visualizar fotografías de trabajos realizados por los profesionales y establecimientos comerciales. | Funcional | P5, P7, P20 |
| RC-07 | El sistema deberá permitir visualizar opiniones, recomendaciones o referencias de clientes anteriores sobre los servicios ofrecidos. | Funcional | P4, P7 |
| RC-08 | El sistema deberá proporcionar medios de contacto directo entre los usuarios y los profesionales o establecimientos comerciales. | Funcional | P6, P18, P20 |
| RC-09 | El sistema deberá facilitar la publicación y difusión de información sobre los servicios ofrecidos por los establecimientos comerciales. | Funcional | P16, P17, P19 |
| RC-10 | El sistema deberá presentar una interfaz fácil de comprender y utilizar para los propietarios de establecimientos comerciales que tienen poca experiencia en el manejo de herramientas digitales. | No funcional | P17, P19 |

## 2. Observaciones sobre los requisitos

Hay algunos aspectos importantes que debes considerar para el levantamiento de requisitos:

- **RC-03:** La ubicación es importante porque el entrevistado prefiere encontrar profesionales cercanos a su sector. Esto respalda la búsqueda geográfica.
- **RC-05:** La experiencia y los años de trayectoria son datos que los usuarios consideran importantes antes de comunicarse con un establecimiento o profesional.
- **RC-06:** Las fotografías permiten conocer los trabajos realizados y generan confianza. También se destaca el interés por mostrar trabajos realizados en lugares reconocidos.
- **RC-07:** Las opiniones y recomendaciones son importantes para evaluar la confianza en un profesional. Sin embargo, se debe validar si NEXORA contará con opiniones publicadas directamente por clientes o únicamente con referencias mostradas en los perfiles.
- **RC-10:** Se considera un requisito no funcional porque responde a una característica de usabilidad del sistema, especialmente para propietarios con poca experiencia digital.

## 3. Consideraciones finales

Esta lista representa **requisitos candidatos**, no requisitos definitivos. Antes de incorporarlos a la especificación de requisitos, conviene validarlos con los interesados.

También es importante tener presente que:

- No se incluyen pagos ni contratación dentro del sistema.
- No se debe asumir que los establecimientos necesitan anuncios pagados.
- No se deben agregar horarios, direcciones o números telefónicos como campos obligatorios sin validarlos con los interesados.
- Las preguntas P1, P2 y P3 describen principalmente problemas y comportamientos actuales; sirven como evidencia para justificar las funcionalidades de búsqueda y consulta.

**Recomendación:** Para tu trabajo de Ingeniería de Requerimientos, conserva los códigos RC-01, RC-02, etc., durante la etapa de análisis. Posteriormente podrás convertir los requisitos validados en requisitos funcionales y no funcionales definitivos de NEXORA.

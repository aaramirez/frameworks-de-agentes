---
titulo: "Framework, harness, runtime y plataforma: cuatro capas que se confunden"
curso: "Frameworks de agentes"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Framework, harness, runtime y plataforma: cuatro capas que se confunden

*Cada mes aparece un «framework de agentes» nuevo, y las tablas que los comparan ponen en la misma fila una biblioteca de Python, un agente ya armado y un servicio de la nube. Este capítulo separa cuatro capas para que cada pregunta de elección se haga a la capa correcta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html.

## El problema: tablas comparativas que mezclan una librería con un servicio administrado

Rubén Aldana, ingeniero de plataforma de la empresa de servicios ficticia, tiene un encargo: decir con qué se construirán los agentes de la empresa. Busca «mejores frameworks de agentes» y encuentra una tabla con diez filas. En una fila hay una biblioteca de Python que se instala con `pip`; en la siguiente, un agente de código que se usa en la terminal; en otra, un servicio de la nube que se paga por consumo. La tabla les pone una nota de 1 a 5 en «seguridad», «escalabilidad» y «facilidad». Las tres cosas se llaman «framework» en el título.

El error no está en las notas, sino en la comparación. Esas tres cosas resuelven problemas distintos, y la pregunta «¿cuál es más seguro?» tiene tres respuestas que no se pueden restar.

> **Imagínalo así.** Para mover mercancía necesitas un motor, un camión armado y una empresa de transporte. Un motor (la biblioteca) es lo que un mecánico puede montar como quiera. Un camión armado (el agente ya listo) ya sabe arrancar y llevar carga. Una empresa de transporte (el servicio) pone además la flota, los conductores y el seguro. Una tabla que pregunte «¿cuál es más rápido: el motor, el camión o la empresa?» no sirve para decidir nada.

La solución de este curso es separar **cuatro capas** (*layers*) y hacerle a cada capa su propia pregunta. Las capas se mezclan porque en el mercado los nombres se usan con poco cuidado: la palabra *harness* (arnés), por ejemplo, la usa un agente de código, un proyecto de código abierto y hasta un servicio administrado de la nube, tres cosas distintas. Aquí cada palabra tiene un solo sentido.

*Diagrama: **Las cuatro capas de un agente de empresa.** Se leen de abajo hacia arriba, de lo que programa un desarrollador a lo que gobierna la empresa. El framework o SDK da las piezas; el harness las deja ensambladas; el runtime decide dónde y cómo corre; la plataforma pone identidad, permisos, catálogo y presupuesto. A la derecha, la pregunta que le corresponde a cada capa. Ningún producto cubre las cuatro por sí solo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-diagrama-1))

La frase que resume el capítulo es una pregunta que conviene hacer antes de cualquier comparación: **¿qué capa resuelve cada una de estas herramientas?** El resto del capítulo define las cuatro capas, una por una, con ejemplos del mercado. Esos ejemplos son para estudiar y comparar; ninguno es una recomendación, y todos llevan una fecha de corte: diciembre de 2026.

## El framework o SDK (*Software Development Kit*, kit de desarrollo): las piezas para programar un agente

El **framework** o **SDK** es una biblioteca de código que se importa en un programa. Trae las piezas con que se construye un agente: la clase que representa al agente, la forma de declarar herramientas, los adaptadores a los modelos de lenguaje, los ganchos para intervenir y la conexión con herramientas externas. El desarrollador decide cómo se combinan.

Casi todos los de este curso tienen en su centro una pieza con el mismo aspecto. En Strands Agents es la clase `Agent`; en el OpenAI Agents SDK, también `Agent`; en LangChain, la función `create_agent`; en Pydantic AI, `Agent`; en CrewAI, `Agent` con rol, objetivo y trasfondo; en Mastra, `Agent`. El capítulo 2 los pone lado a lado en un diccionario.

Lo que define a esta capa es que **corre dentro de tu proceso**. Un `pip install` y cuatro líneas bastan para tener un agente que llama a un modelo y usa una herramienta. Si el proceso se cae, el agente se cae con él; si hay que decidir quién puede usarlo, el SDK no lo sabe. Eso no es un defecto: es lo que significa ser una biblioteca.

| Ejemplo (diciembre de 2026) | Licencia del paquete | Lenguajes principales |
|---|---|---|
| [Strands Agents](https://strandsagents.com/) | Apache-2.0 | Python, TypeScript y Rust (este último en vista previa para desarrolladores) |
| [LangChain y LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) | MIT | Python y TypeScript |
| [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview) | MIT | Python y C# |
| [Google ADK](https://google.github.io/adk-docs/) (*Agent Development Kit*, kit de desarrollo de agentes) | Apache-2.0 | Python (con otros lenguajes) |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | MIT | Python y TypeScript |
| [Pydantic AI](https://ai.pydantic.dev/) | MIT | Python |
| [CrewAI](https://docs.crewai.com/) | MIT | Python |
| [Mastra](https://mastra.ai/docs) | Apache-2.0 (con partes bajo otra licencia) | TypeScript |

Las licencias salen de los metadatos de los paquetes publicados (versiones de diciembre de 2026: Strands 1.70, LangChain 1.7, LangGraph 1.3, Microsoft Agent Framework 1.29, Google ADK 2.17, OpenAI Agents SDK 0.28, Pydantic AI 2.82, CrewAI 1.15 y Mastra 1.91). Los lenguajes dependen de cada proyecto y cambian; cada capítulo de framework los verifica de nuevo. Fíjate en los números de versión: algunos paquetes están en 0.x y otros en 2.x, y todos se mueven cada semana. Esa velocidad es parte de la decisión.

## El harness (*agent harness*, arnés): el agente ya armado con contexto, memoria, herramientas y límites

Un **harness** es un agente **ya ensamblado**: alguien tomó las piezas de un SDK y las dejó conectadas con decisiones razonables sobre el contexto que se le da al modelo, la memoria, las herramientas de archivos, la planificación y los límites. Se parte de él en lugar de armarlo.

> **Imagínalo así.** Un SDK es una caja de piezas de construcción; un harness es la maqueta armada que compras y a la que le cambias algunas piezas. Con la caja decides todo, pero tardas. Con la maqueta empiezas rápido, pero aceptas decisiones que otro tomó.

Hay harness de varios tipos. Los **agentes de código** en la terminal, como [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) o [Codex CLI](https://github.com/openai/codex), son harness completos para programar. [Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview) se describe a sí mismo como el *agent harness* para tareas complejas de varios pasos, y trae un sistema de archivos virtual, skills que se cargan a demanda, subagentes y planificación opcional; está construido sobre LangChain y usa LangGraph como motor de ejecución. El proyecto [Harness SDK de Strands](https://github.com/strands-agents/harness-sdk) se presenta como un SDK de código abierto para construir un harness y controlarlo de punta a punta. Los servicios administrados también ofrecen el suyo: AgentCore Harness se describe como un bucle de agente que se define con una sola **llamada de API** (*Application Programming Interface*, interfaz de programación: la forma en que un programa le pide algo a otro) e indica el modelo, las instrucciones y las herramientas, y cada sesión corre en una máquina virtual ligera y aislada.

Para ver con qué piezas se arma un harness por dentro (el bucle, las herramientas, el contexto, las políticas, el humano en el bucle), el curso [Cómo construir un arnés](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html) lo construye línea por línea. Aquí solo importa la capa: **el harness define cómo se comporta el agente; no define dónde corre ni quién puede usarlo.**

*Diagrama: **De las piezas al agente armado.** A la izquierda, lo que trae un SDK: piezas sueltas con nombre. En el centro, un harness las deja conectadas y agrega decisiones (qué contexto se arma, cuándo se resume, qué límites aplica). A la derecha, lo que ninguno de los dos decide: dónde corre, quién lo usa y cuánto se le permite gastar. Esas dos cajas vacías son las capas 3 y 4.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-diagrama-2))

## El runtime: dónde corre, cómo se suspende, se recupera y escala

El **runtime** (*runtime*, entorno de ejecución) es el lugar donde el agente corre y lo que pasa cuando algo sale mal. Contesta preguntas que el SDK no contesta: ¿en qué servidor o contenedor se ejecuta cada sesión?, ¿aislada de las demás?, ¿qué ocurre si el proceso muere a la mitad de una tarea de veinte minutos?, ¿se puede suspender mientras se espera una aprobación humana y reanudar mañana?, ¿cómo escala a mil conversaciones a la vez?

Hay runtimes de tres estilos:

- **Local**: el mismo proceso del SDK, en el computador del desarrollador o en un servidor propio. Es el que usan las prácticas del curso.
- **Motores de ejecución durable**, como [Temporal](https://temporal.io), que no son de agentes: guardan cada paso de un proceso para reanudarlo después de una caída. Varios frameworks se integran con ellos (el capítulo 7 lo muestra con Pydantic AI).
- **Servicios administrados**: [Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html), por ejemplo, se describe como un entorno sin servidor para desplegar agentes, con aislamiento de sesión, que funciona con frameworks de código abierto como CrewAI, LangGraph, Google ADK, OpenAI Agents SDK y Strands Agents.

Guardar la conversación de un agente no basta para que una tarea se reanude bien tras una caída: eso es durabilidad, y el capítulo 11 la trata a fondo.

*Diagrama: **Lo que resuelve un runtime.** A la izquierda, el agente armado con un SDK y un harness, que por sí solo corre dentro de un proceso. A la derecha, las cuatro preguntas que contesta el runtime: dónde corre cada sesión, cómo se suspende mientras espera una aprobación, cómo se recupera si el proceso muere y cómo escala cuando hay muchas conversaciones a la vez. Abajo, los tres estilos de runtime.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-diagrama-3))

## La plataforma o plano de control (*control plane*): identidad, permisos, catálogo, presupuesto y gobierno

La **plataforma** o **plano de control** es la capa de la **empresa**, no de un proveedor. Responde: ¿quién es el empleado que usa este agente?, ¿qué modelos puede usar y con qué tope de gasto?, ¿qué herramientas del negocio puede tocar?, ¿qué skills están aprobados y quién es el dueño de cada agente?, ¿dónde queda el registro de lo que hizo?

La empresa ficticia del curso ya construyó la suya (el curso [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html) cuenta cómo). Tiene identidad corporativa (en ese curso, con Keycloak, un servidor de identidad de código abierto), una **puerta de modelos** (*model gateway*) en `https://llm.empresa.ejemplo/v1` con tres **alias** (*aliases*, nombres estables que la empresa reasigna a otro modelo cuando cambia de proveedor): `enterprise-fast`, `enterprise-code` y `enterprise-reasoning`, una **puerta MCP** (*MCP gateway*; MCP es el *Model Context Protocol*, protocolo de contexto de modelos) en `https://mcp.empresa.ejemplo/mcp`, un registro de skills y presupuestos por grupo. Por eso, en este curso **ningún agente conoce una clave de proveedor**: todos llaman a esos alias.

Esta capa es la que ningún framework te da hecha. Algunos productos traen piezas (el servicio AgentCore, por ejemplo, ofrece también identidad, una política de herramientas y un registro), pero atarse a ellas es una decisión de nube, no de SDK. El capítulo 11 hace la lista completa de lo que siempre queda del lado de la empresa.

*Diagrama: **La plataforma de la empresa ficticia, con los agentes por encima.** Arriba, Celia Bastidas, supervisora del centro de atención, pregunta o aprueba. Debajo, los dos agentes del curso, escritos con cualquier framework. Todo pasa por la plataforma: identidad (quién es), puerta de modelos (alias y presupuesto) y puerta MCP (herramientas por grupo). Más abajo, los modelos externos y los sistemas del negocio. Cambiar el framework no cambia nada de lo que está bajo la línea gruesa.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-diagrama-4))

Mira las cuatro capas juntas. En el laboratorio, cada producto o función va a su capa; después marca los que usarías y mira qué capa queda sin cubrir.

> **Laboratorio interactivo: Clasifica las capas: lleva cada producto a la suya y mira cuál queda sin cubrir**
>
> Toca la capa que crees correcta para cada elemento; la explicación dice si acertaste. Después marca «Lo uso» en los elementos que adoptarías y mira el mapa de cobertura: las capas vacías son trabajo que será de tu equipo.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-lab-1

## Código abierto, *open core* y servicio comercial: qué viene con el SDK y qué se paga aparte

Un mismo nombre de producto suele cubrir tres cosas con tres reglas distintas:

- **Código abierto** (*open source*): el código se publica con una licencia libre (MIT, Apache-2.0) y se puede usar, copiar y modificar. Es el caso de casi todos los SDK de esta lista.
- ***Open core*** (núcleo abierto): el núcleo es abierto, pero algunas funciones viven en un directorio o paquete con otra licencia, casi siempre de pago. El caso es frecuente. El repositorio de Mastra, por ejemplo, declara su núcleo bajo Apache-2.0, pero el contenido de los directorios llamados `ee/` (*enterprise edition*) tiene su propia licencia empresarial. LiteLLM, la herramienta que usan muchas empresas como puerta de modelos, publica todo bajo MIT salvo el directorio `litellm/enterprise/`, que tiene licencia propia.
- **Servicio comercial** (*managed service*): el proveedor opera el sistema y cobra por uso o por asiento. AgentCore se anuncia con precio por consumo. LangSmith, de la empresa de LangChain, ofrece observabilidad, evaluación y despliegue como servicio. Pydantic ofrece Logfire, una plataforma de observabilidad construida sobre **OpenTelemetry** (*OpenTelemetry*, un estándar abierto para producir y enviar trazas, métricas y registros), para los agentes de Pydantic AI y otros.

La lección práctica tiene tres partes. Primero, **la licencia se lee por carpeta, no por producto**: «es de código abierto» puede ser cierto para el SDK y falso para la función que necesitas. Segundo, un servicio comercial suele ser opcional: la mayoría de los SDK de la lista emite sus trazas con un estándar abierto (OpenTelemetry, capítulo 2), o permite exportarlas, y se pueden mirar con otra herramienta. Tercero, lo que cobra el servicio es operación, y la operación tiene un costo si se hace en casa: servidores, guardias y tiempo de un equipo.

*Diagrama: **Qué viene con el paquete y qué se paga aparte.** Tres columnas con ejemplos reales y la regla de cada una. Código abierto: se instala, se modifica y se opera por cuenta propia. *Open core*: lo mismo, hasta que se necesita una función que vive en el directorio de otra licencia. Servicio comercial: alguien lo opera y se paga por consumo, a cambio de depender de su nube. Todos los ejemplos son del mercado, con fecha de corte de diciembre de 2026.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-diagrama-5))

Para practicar esta lectura, que es la más importante de la capa, mira las licencias tú mismo.

### Práctica (en el navegador): Lee la licencia de un producto por carpeta

Vas a leer archivos públicos, sin crear cuenta ni instalar nada.

1. Abre el [archivo de licencia de LiteLLM](https://raw.githubusercontent.com/BerriAI/litellm/main/LICENSE) y lee las primeras líneas. Anota qué directorio queda fuera de la licencia MIT.
2. Abre el [archivo de licencia de Mastra](https://raw.githubusercontent.com/mastra-ai/mastra/main/LICENSE.md) y busca los directorios llamados `ee/`. Anota qué directorios quedan fuera de Apache-2.0. Después abre el [archivo `ee/LICENSE`](https://raw.githubusercontent.com/mastra-ai/mastra/main/ee/LICENSE) y anota qué dice su primera cláusula.
3. Abre la página de licencia de un SDK que te interese (por ejemplo la del [OpenAI Agents SDK](https://github.com/openai/openai-agents-python/blob/main/LICENSE)) y comprueba si tiene directorios con licencia distinta.
4. Para cada uno, escribe en una línea: «lo que uso sin pagar» y «lo que necesitaría pagar o reemplazar».

**Qué observar:** una frase como «es de código abierto» casi nunca responde por todo el repositorio. Las excepciones se escriben en los primeros párrafos del archivo de licencia, y ahí se deben mirar antes de planear una función empresarial.

Con las cuatro capas y las reglas de licencia, ya se pueden leer las tablas comparativas con ojo crítico. En el laboratorio, una tabla típica de blog: marca las filas que comparan cosas de capas distintas.

> **Laboratorio interactivo: Lee una tabla comparativa: marca las filas que mezclan capas**
>
> Cada fila compara dos productos con una pregunta. Marca las que a tu juicio mezclan capas distintas y pulsa «Comprobar»: verás cuáles acertaste y cómo reformular las que mezclaban.
>
> Tabla de un blog imaginario: «Los mejores frameworks de agentes: cuál elegir».
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/01-cuatro-capas.html#01-lab-2

> **Un caso real.** Un operador de servicios con varios cientos de empleados armó un cuadro de decisión con seis columnas de «frameworks». Tres meses después, el equipo descubrió que dos de las columnas eran servicios de una nube que ya estaban pagando, una era un agente de código que usaban los desarrolladores en su propio computador y solo tres eran bibliotecas comparables entre sí. Rehicieron el cuadro con las capas como filas y los productos como ejemplos de cada una, y la conversación cambió: dejó de ser «cuál elegimos» y pasó a ser «qué capa necesitamos primero».

## La empresa ficticia y sus dos tareas: el agente de indicadores y el agente de la página web

La empresa de servicios ficticia vende un servicio por suscripción a hogares y pequeños comercios: lo instala, lo mantiene y lo cobra cada mes. Tiene 800 empleados y 150.000 clientes activos. Su centro de atención tiene 90 agentes que atienden unos 40.000 contactos al mes por teléfono, chat y correo. (Es la misma empresa de *IA en la empresa* y de *Plataforma agéntica empresarial*.)

Rubén Aldana arma el banco de pruebas y **propone** la decisión; Valeria Quintero, dueña de la plataforma, **decide**; Irene Castaño, de seguridad y gobierno, fija los requisitos que no se negocian; Matías Ochoa, de **FinOps** (*Financial Operations*, operaciones financieras: vigilar y optimizar el gasto en la nube y en la IA), mira cuánto cuesta cada éxito. Adrián Cuéllar, desarrollador de backend del piloto, escribe las versiones en Python de las dos tareas. Celia Bastidas, supervisora del centro de atención, es quien hace la pregunta y quien aprueba el resultado.

Las dos tareas recorren todo el curso. Con ellas, cada framework se mira igual.

### Tarea 1: `agente-indicadores`

Celia pregunta: **«¿Por qué bajó la resolución en el primer contacto en noviembre?»**. La **resolución en el primer contacto** (*first contact resolution*, FCR) es el porcentaje de contactos que se resuelven sin que el cliente tenga que volver a llamar. El agente usa el alias `enterprise-reasoning` y consulta los datos con herramientas.

| Mes | Contactos | Resueltos al primer contacto | Tasa |
|---|---|---|---|
| Octubre 2026 | 40.000 | 28.800 | 72,0 % |
| Noviembre 2026 | 42.000 | 27.720 | 66,0 % |

La caída es de 6 puntos. Para explicarla hay que separar por motivo y mirar qué cambió en el mes:

| Motivo | Octubre: contactos / resueltos / tasa | Noviembre: contactos / resueltos / tasa |
|---|---|---|
| Facturación | 10.000 / 7.000 / 70,0 % | 14.000 / 7.000 / 50,0 % |
| Otros | 30.000 / 21.800 / 72,7 % | 28.000 / 20.720 / 74,0 % |

Entre los cambios registrados de noviembre hay dos: «2026-11-01: nuevo formato de la factura» y «2026-11-15: el chat atiende hasta las 22:00». El segundo es un **distractor**: no explica la caída. La respuesta correcta es que los contactos de facturación subieron 40 % y su tasa cayó 20 puntos después del nuevo formato de la factura, mientras el resto mejoró. Una regla manda en todo el curso: **las cifras las calcula el código, nunca el modelo.** El modelo decide qué consultar y cómo explicarlo; las divisiones las hace una función.

### Tarea 2: `agente-pagina-ayuda`

La página `ayuda/factura-nueva.html` del repositorio `sitio-ayuda` explica la factura nueva (el mismo cambio de la tarea 1). Tiene tres defectos: falta el atributo `lang` en `<html>`, la imagen `factura-ejemplo.png` no tiene texto alternativo y el enlace `formato-anterior.html` está roto. El agente `agente-pagina-ayuda`, con el alias `enterprise-code`, lee la página, la revisa, la corrige, vuelve a revisar hasta llegar a cero hallazgos y deja el cambio **para aprobación de Celia**: nunca publica solo. (La fábrica completa de sitios es tema del curso [Fábricas de software](https://aaramirez.github.io/fabricas-de-software/12-static-web-factory.html).)

Las dos tareas son pequeñas a propósito. La primera es de **análisis**: pocas herramientas de lectura y una respuesta que hay que explicar. La segunda es de **acción**: lee, escribe y repite hasta cumplir una condición. Entre las dos aparecen casi todos los patrones que importan al elegir un framework. El capítulo 2 presenta las herramientas simuladas de ambas, en un archivo que todas las prácticas del curso reutilizan.

> **En la práctica.** Antes de mirar un framework, escribe en una hoja las dos o tres tareas reales de tu empresa que quieres resolver, con sus datos de ejemplo y su respuesta correcta conocida. Eso es lo que hace Rubén con estas dos tareas: sirven de vara para todo lo demás. Un framework que se prueba con «un chatbot de demostración» no enseña nada que sirva a la empresa.

La idea que se lleva este capítulo cabe en una frase, y las preguntas de elección de los siguientes capítulos la usan una y otra vez.

**Antes de comparar dos herramientas, pregunta qué capa resuelve cada una.**

### Pruébate

- **¿Qué capa resuelve «dónde corre el agente y qué pasa si el proceso se cae»?**
  Respuesta: El runtime. El SDK define cómo se comporta el agente; el runtime, dónde y cómo corre, se suspende, se recupera y escala.
- **¿Por qué una tabla que califica «seguridad» para un SDK y para un servicio administrado en la misma columna engaña?**
  Respuesta: Porque cada uno resuelve una parte distinta: el SDK define qué puede intentar el agente dentro de tu proceso; el servicio puede aportar aislamiento de sesión e identidad. Se complementan, no compiten.
- **¿Qué diferencia hay entre un SDK y un harness?**
  Respuesta: El SDK trae piezas sueltas con las que tú armas el agente; el harness es un agente ya ensamblado, con decisiones tomadas sobre contexto, memoria, herramientas y límites.
- **¿Qué significa que un producto sea *open core*?**
  Respuesta: Que su núcleo es de código abierto pero algunas funciones viven en directorios o paquetes con otra licencia, casi siempre de pago, como los directorios `ee/` de Mastra o `litellm/enterprise/` de LiteLLM.
- **¿Qué capa define quién es el empleado que usa un agente y cuánto puede gastar?**
  Respuesta: La plataforma o plano de control de la empresa. Ningún framework la trae hecha.
- **¿Cuál de las dos tareas del curso es de análisis y cuál de acción?**
  Respuesta: La del indicador es de análisis (consulta datos y explica); la de la página web es de acción (lee, corrige y repite hasta cero hallazgos, con aprobación humana al final).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OpenTelemetry y cómo viaja una traza desde un agente hasta una herramienta que la dibuja?
   Pista: busca «OpenTelemetry traces» en opentelemetry.io.
2. ¿Qué diferencia hay entre una licencia MIT, una Apache-2.0 y una licencia empresarial como la de un directorio `ee/`?
   Pista: busca «choosealicense.com».
3. ¿Qué es una máquina virtual ligera (microVM) y en qué se diferencia de un contenedor?
   Pista: busca «microVM vs container».
4. ¿Qué es una puerta de enlace de API (*API gateway*) y en qué se parece a una puerta de modelos?
   Pista: busca «API gateway».
5. ¿Qué es un servidor de identidad como Keycloak y qué es el inicio de sesión único?
   Pista: busca «Keycloak single sign-on».

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
- [Amazon Bedrock AgentCore: qué es](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) · documentación, en inglés
- [Deep Agents: visión general](https://docs.langchain.com/oss/python/deepagents/overview) · documentación, en inglés
- [Cómo construir un arnés](https://aaramirez.github.io/arneses/) · curso hermano, por dentro del harness
- [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/) · curso hermano, la capa 4 de la empresa ficticia

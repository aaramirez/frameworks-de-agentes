---
titulo: "Patrones multiagente: jerarquía, traspaso, enjambre, grafo y A2A"
curso: "Frameworks de agentes"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones multiagente: jerarquía, traspaso, enjambre, grafo y A2A

*Cuando una tarea parece grande, la tentación es repartirla entre varios agentes. Este capítulo muestra las formas en que colaboran, con la misma tarea en cada una, mide lo que cuesta cada conversación entre agentes y explica por qué un buen agente con buenas herramientas suele ganarle a un equipo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html.

## Agentes como herramientas (*agents as tools*): un supervisor y sus especialistas

En el capítulo 3 elegiste cuánto decide el modelo dentro de **un** agente. Ahora aparece otra pregunta: ¿cuántos agentes hacen falta y cómo se hablan? Un **sistema multiagente** (*multi-agent system*) es el que reparte una tarea entre varios agentes, cada uno con sus propias instrucciones, herramientas y a veces su propio modelo. Hay pocas formas de organizarlos, y casi todos los frameworks ofrecen las mismas con nombres parecidos.

Para compararlas vas a usar **una tarea compuesta** de la empresa ficticia: Celia Bastidas pide que se explique la caída de la resolución en el primer contacto de noviembre (la tarea 1) **y** que se corrija la página de ayuda de la factura nueva (la tarea 2). Hay dos especialistas posibles: el analista de indicadores, con el alias `enterprise-reasoning`, y el revisor de páginas, con `enterprise-code`.

La primera forma es **agentes como herramientas** (*agents as tools*). Un agente **supervisor** (*supervisor*, también llamado orquestador o gestor) recibe la conversación con la persona y, cuando le toca, le encarga trabajo a un especialista **como si fuera una herramienta**: le manda un encargo, el especialista trabaja por su cuenta y le devuelve un resultado. El supervisor nunca suelta la conversación.

> **Imagínalo así.** Es la gerente de una oficina que atiende a un cliente. Cuando el cliente pregunta algo técnico, la gerente llama por teléfono al especialista, le dice qué necesita y espera su respuesta. Después se la explica al cliente con sus propias palabras. El cliente nunca habla con el especialista, y el especialista no ve la conversación completa, solo lo que la gerente le contó.

*Diagrama: **Agentes como herramientas.** Celia habla solo con el supervisor (①). El supervisor entrega un encargo al analista (②) y recibe un resumen (③); entrega otro al revisor (④) y recibe otro resumen (⑤); y responde a Celia (⑥). Los especialistas ven su encargo, no la conversación con Celia. El supervisor es quien conserva el contexto y arma la respuesta.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-1))

En la documentación pública, esta es la forma más sencilla de ir de un agente a varios. El OpenAI Agents SDK la llama el patrón «gestor» (*manager*) y la expresa con `agent.as_tool(tool_name=..., tool_description=...)`: el agente de cada especialista se convierte en una herramienta del supervisor. Strands Agents la describe como «el paso más pequeño» respecto de un solo agente: pasas el agente especialista en la lista `tools` del orquestador. LangChain la llama «subagentes» (*subagents*): un agente principal llama a otros como herramientas y todo el trabajo pasa por él.

Tiene dos ventajas. Los especialistas se **aíslan**: cada uno tiene sus herramientas, sus permisos y su modelo, y un cambio en uno no toca a los demás. Y el supervisor es un **punto de control**: toda la comunicación con la persona pasa por él. Tiene dos riesgos: el supervisor es un punto único (si decide mal a quién llamar, nada lo corrige) y cada **resumen** que devuelve un especialista pierde detalle.

Para ver cómo se vería esto en un framework sin pagar ni conectarte a un modelo, puedes inspeccionar lo que el framework le muestra al modelo. Eso hace la práctica siguiente.

### Práctica (en la terminal): Mira qué «herramientas» ve el modelo cuando usas agentes como herramientas y cuando usas traspaso

Vas a instalar el OpenAI Agents SDK y crear los agentes **sin llamar a ningún modelo**: no hay red ni claves. Solo lees las especificaciones que el SDK le generaría al modelo. Necesitas Python 3.10 o superior y el archivo `herramientas_empresa.py` del capítulo 2 en la carpeta. Se probó con `openai-agents` 0.28.0.

Crea el entorno virtual y actívalo:

```
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
```

Instala el paquete:

```
pip install openai-agents
```

Crea `especificaciones.py`:

```
# especificaciones.py: qué herramientas ve el modelo según el patrón (sin red y sin claves)
import json
import sys

sys.stdout.reconfigure(encoding="utf-8")  # que los acentos se vean bien en la terminal de Windows
from agents import Agent, function_tool, handoff
import herramientas_empresa as he

@function_tool
def leer_indicador(mes: str) -> dict:
    """Tasa de resolución en el primer contacto (%) de un mes, con sus totales."""
    return he.leer_indicador(mes)

@function_tool
def revisar_html(ruta: str) -> list:
    """Hallazgos de una revisión simple de una página del sitio de ayuda."""
    return he.revisar_html(ruta)

analista = Agent(name="Analista de indicadores", instructions="Explica cambios de indicadores.",
                 tools=[leer_indicador], model="enterprise-reasoning")
revisor = Agent(name="Revisor de paginas", instructions="Revisa páginas de ayuda.",
                tools=[revisar_html], model="enterprise-code")

# Patrón 1: agentes como herramientas. El supervisor conserva la conversación.
supervisor = Agent(
    name="Supervisor", instructions="Responde al usuario y delega en especialistas.",
    tools=[analista.as_tool(tool_name="analista_indicadores",
                            tool_description="Explica por qué cambió un indicador."),
           revisor.as_tool(tool_name="revisor_paginas",
                           tool_description="Revisa una página de ayuda.")],
    model="enterprise-fast")

# Patrón 2: traspaso. La conversación pasa a otro agente.
recepcion = Agent(name="Recepcion", instructions="Atiende y transfiere al especialista.",
                  handoffs=[analista, handoff(revisor)], model="enterprise-fast")

print("== Agentes como herramientas: lo que ve el supervisor ==")
for t in supervisor.tools:
    print(t.name, "|", t.description)
    print("   parámetros:", json.dumps(t.params_json_schema["properties"], ensure_ascii=False))

print("\n== Traspaso: lo que ve la recepción ==")
for h in recepcion.handoffs:
    h = h if not isinstance(h, Agent) else handoff(h)
    print(h.tool_name, "|", h.tool_description)
```

Córrelo:

```
python especificaciones.py
```

1. En el primer bloque, mira el nombre de cada herramienta del supervisor y sus parámetros. ¿Cuántos parámetros tiene cada especialista y de qué tipo son?
2. En el segundo bloque, mira cómo se llaman las herramientas de traspaso. ¿Qué patrón siguen sus nombres?
3. Cambia `name="Analista de indicadores"` por otro nombre y vuelve a correr. ¿Qué cambia en la herramienta de traspaso y qué no cambia en la de agente-herramienta?
4. Agrega `tool_name_override="pasar_a_analisis"` en un `handoff(...)` del analista (sustituye el agente suelto por `handoff(analista, tool_name_override="pasar_a_analisis")`) y observa el nombre.

**Qué observar:** para el modelo, un especialista llamado como herramienta es una función con un solo parámetro de texto (el encargo) y un traspaso es otra función con un nombre `transfer_to_…`. En los dos casos el modelo no sabe «que hay un agente al otro lado»: solo ve herramientas. La diferencia está en lo que hace el framework después: en un caso devuelve un resultado al supervisor, en el otro le entrega el control a otro agente. Los nombres y detalles pueden cambiar entre versiones.

## Traspaso (*handoff*): un agente le entrega la conversación a otro

La segunda forma cambia **quién conversa con la persona**. En un **traspaso** (*handoff*), un agente le entrega la conversación entera a otro y se retira: el nuevo agente continúa hablando con la persona, con toda la historia a la vista.

> **Imagínalo así.** Es la recepción de una clínica. La recepcionista te recibe, entiende qué necesitas y te dice: «Pase con el doctor de facturación». Desde ese momento hablas con el doctor, no con ella, y el doctor ya sabe lo que le contaste a la recepcionista. Si hace falta, el doctor te pasará a otro especialista; la recepcionista no vuelve a intervenir.

En el OpenAI Agents SDK, los traspasos se representan **como herramientas para el modelo**: para un agente llamado «Refund Agent», la herramienta se llama `transfer_to_refund_agent`. Cuando el modelo la llama, el SDK cambia el agente activo, y la documentación dice que el agente delegado recibe el historial de la conversación y toma el control. La función `handoff()` permite renombrar la herramienta, filtrar qué historial se le pasa al siguiente agente (`input_filter`) o pedir al modelo datos al traspasar (`input_type`, por ejemplo el motivo de una escalada). LangChain lo llama «traspasos» (*handoffs*), con un estado que dice qué agente está activo.

*Diagrama: **Un traspaso, en orden.** Tres participantes y el tiempo hacia abajo. Celia pregunta a la recepción (①); la recepción traspasa la conversación con toda la historia al analista (②); el analista responde directamente a Celia (③) y, cuando ella sigue, conversa con el analista (④): la recepción ya no interviene. A la derecha, las tres fases: antes, traspaso y después.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-2))

Mira la diferencia con el patrón anterior en el simulador del final del capítulo. Aquí basta con anticipar dos consecuencias:

- **La historia viaja completa.** Cada agente nuevo recibe todo lo anterior, incluidos los resultados de herramientas de los agentes previos. El contexto no se reinicia, y el costo crece.
- **El control cambia de manos.** Hay que definir qué pasa si nadie puede atender el traspaso, cómo se devuelve y quién da la respuesta final.

El traspaso es la forma natural cuando **cambia quién habla con la persona**: un chat de atención que pasa a un especialista de facturación, o un agente de ventas que pasa a soporte. Cuando lo que quieres es solo una consulta a un especialista y seguir con el mismo interlocutor, es mejor el patrón anterior.

## Enjambre (*swarm*): agentes que se pasan la responsabilidad sin jefe

El **enjambre** (*swarm*) generaliza el traspaso: no hay un supervisor ni una ruta fija. Un conjunto de agentes especializados se pasan la tarea unos a otros, y **cada uno decide a quién se la pasa**. Strands Agents lo ofrece como la clase `Swarm` y lo describe como un conjunto de agentes especializados que se traspasan las tareas y deciden el camino, útil para respuesta a incidentes o trabajo exploratorio.

El nombre viene de un experimento. OpenAI publicó hace tiempo un proyecto llamado Swarm, que su propio repositorio marca como «experimental y educativo» y reemplazado por el OpenAI Agents SDK, «su evolución lista para producción». Su aporte fue la idea de que un traspaso puede ser tan simple como una función que devuelve otro agente.

*Diagrama: **Traspaso y enjambre, lado a lado.** A la izquierda, el traspaso: Celia habla con la recepción, que transfiere la conversación completa al analista o al revisor; quien tiene el control responde. A la derecha, el enjambre: analista, revisor y redactor se pasan la tarea en cualquier dirección, sin jefe. El recuadro de abajo señala el riesgo propio del enjambre: pasarse la tarea en círculo, y que nadie sea dueño de la respuesta.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-3))

Un enjambre funciona cuando **no se sabe de antemano** qué especialista hará falta: una caída de servicio que nadie vio antes, una investigación abierta. Pero la libertad se paga:

- **Ciclos.** Dos agentes pueden pasarse la tarea de ida y vuelta sin avanzar.
- **Sin dueño.** Nadie es responsable de la respuesta final.
- **Poco reproducible.** El camino cambia en cada ejecución, y una auditoría tiene que reconstruirlo.

Por eso los enjambres necesitan topes: máximo de traspasos, de pasos y de tiempo, y alguien que decida cuándo termina. Es la misma lección del capítulo 3 aplicada a varios agentes: la autonomía necesita barreras.

## Grafo y flujo de trabajo: dependencias, paralelo y ciclos de corrección

La cuarta forma devuelve el camino al código. Un **flujo de trabajo** (*workflow*) o **grafo** (*graph*) define de antemano qué agente o paso actúa, en qué orden, qué corre en paralelo y bajo qué condiciones se repite. Es el capítulo 3 llevado a varios agentes: los nodos pueden ser agentes, herramientas o código.

Un flujo puede tener tres cosas que los otros patrones no garantizan:

- **Dependencias**: el paso B no empieza hasta que A termina, y los datos de A son su entrada.
- **Paralelo** (*fan-out* y *fan-in*): varios pasos independientes corren a la vez y se unen después.
- **Ciclos con condición de salida**: se repite corregir y revisar hasta que no haya hallazgos, con un tope.

La tarea 2 de Celia es un ejemplo completo: se lee la página; en paralelo se revisan idioma, imágenes y enlaces; se unen los hallazgos; si los hay, un agente corrige y el flujo vuelve a leer; si no, se pide la aprobación de Celia y solo entonces se publica.

*Diagrama: **Un flujo con paralelo y ciclo de corrección.** Se lee la página y tres revisiones corren en paralelo (idioma, imágenes y enlaces). Los hallazgos se unen en un solo punto y una condición decide: con hallazgos, un agente corrige y el flujo vuelve a leer la página (ciclo); con cero hallazgos, pide la aprobación de Celia y publica. Los nodos de código están en ladrillo, el agente en violeta y la persona en verde azulado.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-4))

Los frameworks lo ofrecen con nombres distintos. Strands lo expone como `GraphBuilder` en Python, con nodos unidos por aristas fijas, paralelas o condicionales, y permite ciclos; para decisiones simples sugiere incluso escribir el flujo en tu propio código. LangGraph se construye alrededor de grafos de estados (`StateGraph`, con `add_node`, `add_edge` y `add_conditional_edges`), y se tratan en el capítulo 6. Para supervisar con plazos, cancelación y puntos de aprobación, la documentación de Strands recomienda justamente Graph o Swarm.

Anthropic, en su guía sobre cómo construir agentes, nombra los mismos bloques con otras palabras: encadenar, enrutar, paralelizar, orquestador-trabajadores y evaluador-optimizador. Son ciclos y ramas escritos en código, con un modelo en algunos pasos.

## Equipos con roles (*crews*): la metáfora del departamento

La quinta forma usa una metáfora organizacional: un **equipo** (*crew*) de agentes, cada uno con un **rol** (*role*), un **objetivo** (*goal*) y una **historia** (*backstory*), que reciben **tareas** (*tasks*) y colaboran como un departamento. CrewAI es el ejemplo más conocido (capítulo 10).

En su documentación, un `Crew` reúne agentes y tareas, y su `process` puede ser **secuencial** (*sequential*, las tareas una tras otra, que es el valor por defecto) o **jerárquico** (*hierarchical*), donde un agente gestor coordina el equipo, delega y revisa los resultados antes de seguir; este último exige indicar `manager_llm` o `manager_agent`. CrewAI separa además dos ideas: un *Flow* controla el proceso, el estado y las condiciones, y un *Crew* es el equipo de agentes que trabaja dentro de un paso. Su propia guía de inicio recomienda comenzar por un *Flow* en las aplicaciones de producción y usar un *Crew* cuando una tarea necesita un equipo.

La metáfora ayuda a pensar en responsabilidades («quién revisa lo que escribe quién»), pero tiene un costo oculto: las historias de cada rol hacen más largas las instrucciones, y un jefe que revisa cada resultado agrega conversaciones. En el simulador del final verás cuánto.

| Patrón | Quién conserva la conversación con la persona | Quién decide el camino | Cómo lo llaman algunos frameworks |
|---|---|---|---|
| Un solo agente | El agente | El modelo | `Agent` con `tools` |
| Agentes como herramientas | El supervisor | El supervisor (modelo) | `as_tool()` (OpenAI Agents SDK); agente en `tools` (Strands); subagentes (LangChain) |
| Traspaso | El agente que recibe el traspaso | Cada agente, al pasar | `handoffs` y `transfer_to_…` (OpenAI Agents SDK); traspasos (LangChain) |
| Enjambre | El agente activo | Los propios agentes | `Swarm` (Strands) |
| Grafo o flujo | El flujo | El código | `GraphBuilder` (Strands); `StateGraph` (LangGraph); *Flows* (CrewAI) |
| Equipo con roles | El equipo o su gestor | Proceso fijo o un gestor | `Crew` con `Process.sequential` o `Process.hierarchical` (CrewAI) |

## A2A (*Agent2Agent*, protocolo entre agentes) frente a MCP (*Model Context Protocol*): agentes que hablan con agentes y agentes que usan herramientas

Hasta aquí, todos los agentes vivían en el mismo programa. Pero hay agentes que están en **otra organización o en otro sistema**: el de un contratista, el de un proveedor, el de otro equipo con otro framework. Para eso existen **protocolos** (*protocols*), reglas comunes para hablar. Dos son los que más suenan, y se confunden con frecuencia.

**MCP** (*Model Context Protocol*, protocolo de contexto de modelos) conecta un agente con sus **herramientas y datos**. La especificación vigente (revisión 2026-07-28) lo define sobre mensajes **JSON-RPC 2.0** (*JSON Remote Procedure Call*, llamada a un procedimiento remoto en JSON: un formato de mensajes en el que se pide ejecutar un método con unos parámetros y se recibe un resultado o un error), entre **anfitriones** (*hosts*, las aplicaciones con el modelo), **clientes** y **servidores**; los servidores ofrecen **herramientas** (funciones que el modelo ejecuta), **recursos** (contexto y datos) e **indicaciones** (*prompts*, mensajes con plantilla). Define también extensiones opcionales, como una de **tareas** (*tasks*) para operaciones largas. La empresa ficticia ya tiene su puerta MCP en `https://mcp.empresa.ejemplo/mcp`. El detalle de MCP está en [Aplicaciones con IA, capítulo 10](https://aaramirez.github.io/aplicaciones-con-ia/10-mcp.html) y en [Plataforma agéntica empresarial, capítulo 10](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html).

**A2A** (*Agent2Agent*) conecta un agente con **otro agente**. Es un protocolo abierto que nació para que agentes «opacos» (que no muestran su interior) de distintos fabricantes y organizaciones colaboren; su repositorio indica que es un proyecto de la Linux Foundation y parte de la Agentic AI Foundation, con licencia Apache 2.0 y SDK en Python, Go, JavaScript, Java, .NET y Rust. La especificación publica la versión 1.0.0 como la última versión liberada.

Su documentación resume la diferencia en dos frases: MCP es **vertical** y «profundiza a un solo agente»; A2A es **horizontal** y «conecta agentes». Y la fórmula: A2A conecta a los agentes entre sí y MCP conecta a cada agente con sus herramientas. Una herramienta MCP suele ser una función estructurada y casi sin estado, como una calculadora o una consulta; un agente A2A razona, planifica, conserva estado entre intercambios y puede sostener una conversación de varios turnos.

*Diagrama: **Dos organizaciones, dos protocolos.** En la empresa, un agente usa MCP para llegar a sus herramientas y datos (vertical). En un contratista, otro agente usa MCP para llegar a los suyos. Entre los dos agentes está A2A (horizontal): uno encarga una tarea y el otro responde con estado. Abajo, la regla: MCP es agente con herramienta, A2A es agente con agente.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-5))

El **ciclo de una tarea A2A** muestra qué trae de más. Según la especificación 1.0.0:

1. El cliente **descubre** al agente leyendo su **tarjeta del agente** (*Agent Card*), un documento JSON que publica el servidor, normalmente en `/.well-known/agent-card.json`. Incluye `name`, `description`, `skills`, `capabilities`, `supportedInterfaces` y `securitySchemes`, entre otros campos.
2. Le envía un mensaje (operación `SendMessage`; hay también `SendStreamingMessage` para recibir la respuesta por partes).
3. El trabajo se vuelve una **tarea** (*task*) con un identificador y un **estado**: por ejemplo `TASK_STATE_SUBMITTED`, `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED` (el agente necesita un dato), `TASK_STATE_AUTH_REQUIRED`, y los finales `TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` y `TASK_STATE_REJECTED`.
4. El cliente puede consultar la tarea (`GetTask`, `ListTasks`), cancelarla (`CancelTask`) o suscribirse a sus cambios (`SubscribeToTask`).
5. El resultado llega como **artefactos** (*artifacts*), compuestos de **partes** (*parts*).

La especificación define tres formas de transporte, llamadas **protocol bindings** (*protocol bindings*, enlaces de protocolo: la manera concreta de enviar por la red los mismos mensajes): JSON-RPC, el formato de mensajes ya visto; **gRPC** (*gRPC Remote Procedure Calls*, llamadas a procedimientos remotos de gRPC: un sistema de llamadas remotas que usa mensajes binarios compactos sobre HTTP/2); y HTTP con JSON, las peticiones web de siempre con cuerpo JSON.

*Diagrama: **Una tarea A2A de ejemplo.** El agente de la empresa (cliente A2A) lee la tarjeta del agente del contratista (①②), le envía una solicitud para agendar una visita (③) y el servidor responde que la tarea está en trabajo (④). A mitad de camino, el servidor pide un dato con `TASK_STATE_INPUT_REQUIRED` (⑤); el cliente contesta en la misma tarea (⑥) y la tarea termina como `TASK_STATE_COMPLETED` con su resultado (⑦). A la derecha, el estado de la tarea en cada paso.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-6))

### Práctica (en el navegador): Compara una tarjeta A2A con las funciones de MCP en las especificaciones oficiales

No necesitas cuenta ni instalar nada. Abre la [especificación de A2A](https://a2a-protocol.org/latest/specification/), la página [A2A y MCP](https://a2a-protocol.org/latest/topics/a2a-and-mcp/) y la [especificación de MCP](https://modelcontextprotocol.io/specification/latest).

1. En la especificación de A2A, busca «Agent Card» y anota cinco de sus campos. ¿Cuál dice qué sabe hacer el agente?
2. Busca la ruta bien conocida donde se publica la tarjeta y los nombres de los estados de una tarea. ¿Cuáles son finales y cuáles interrumpen la tarea?
3. En la página «A2A y MCP», lee el ejemplo del taller de reparaciones. Anota cuáles pasos usan A2A y cuáles MCP.
4. En la especificación de MCP, anota qué ofrecen los servidores. Compara: ¿qué tiene A2A que MCP no tiene en su núcleo, y viceversa?
5. Para cada caso, escribe cuál usarías: (a) consultar el saldo de una factura, (b) pedirle a un contratista que agende una visita y te avise, (c) buscar un tiquete.

**Qué observar:** MCP describe funciones que un agente llama; A2A describe tareas con estado que un agente le pide a otro. El caso (b) necesita A2A porque hay un diálogo y un estado; (a) y (c) son herramientas MCP. Las especificaciones se actualizan: confirma la versión vigente al leer.

El **costo** de A2A es el de cualquier integración entre organizaciones: autenticación entre agentes (la tarjeta declara sus esquemas de seguridad), confianza en lo que responde el otro lado, trazas que cruzan fronteras y un contrato que mantener. La seguridad de las herramientas MCP sigue el criterio del capítulo 3: lo que cuesta dinero o confianza lo decide el código. Strands expone A2A como una forma de usar agentes que corren como servicios separados (capítulo 5).

## El costo oculto: conversaciones entre agentes que multiplican los tokens

Cada vez que dos agentes conversan, se paga, y se paga en **tokens** (*tokens*): la unidad de texto en que el modelo cuenta lo que lee y escribe, y por la que se cobra. Cada llamada al modelo reenvía el contexto completo de ese agente, así que **cada agente más es una conversación más** que pagar, probar y auditar. Anthropic lo midió en su sistema de investigación de varios agentes: informa que los agentes usan alrededor de 4 veces más tokens que una conversación simple, y los sistemas multiagente alrededor de 15 veces más; por eso solo conviene reservarlos para tareas de mucho valor.

Para que lo veas con la tarea compuesta de Celia, el laboratorio simula los seis patrones con reglas explícitas: instrucciones de 700 tokens por agente, cada llamada reenvía todo el contexto del agente, un traspaso copia la historia y un agente-herramienta solo recibe el encargo. Son **cifras ilustrativas**, no una medición de ningún framework.

| Patrón (sin rondas extra, `enterprise-reasoning`) | Llamadas al modelo | Tokens | Costo | Tiempo |
|---|---|---|---|---|
| Un solo agente | 8 | 17.270 | 0,109 USD | 27,5 s |
| Agentes como herramientas | 12 | 17.660 | 0,125 USD | 39,5 s |
| Traspaso | 11 | 22.570 | 0,143 USD | 36,5 s |
| Enjambre | 13 | 31.110 | 0,189 USD | 42,5 s |
| Equipo con roles (jefe) | 17 | 31.720 | 0,205 USD | 54,5 s |
| Grafo con ramas en paralelo | 3 | 5.620 | 0,049 USD | 7 s |

*Diagrama: **Tokens de una ejecución según el patrón.** Barras horizontales con los tokens totales de la misma tarea: un solo agente 17.270, agentes como herramientas 17.660, traspaso 22.570, enjambre 31.110, equipo con roles 31.720 y grafo con ramas en paralelo 5.620. A la derecha de cada barra, las llamadas y el costo simulados. El grafo gasta menos porque el código lee los datos sin pasar por el modelo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-diagrama-7))

Dos lecturas honestas de la tabla. Primera: el grafo es el más barato porque **el código hace las lecturas** que en los demás patrones hace el modelo turno por turno. No es magia del grafo, es el capítulo 3: lo que el código puede hacer no gasta tokens. Segunda: un solo agente con buenas herramientas queda por debajo de todos los patrones con jefe o con historia compartida, y el equipo de roles cuesta casi el doble.

Ahora agrega conversaciones. Cada «ronda extra» es un intercambio de ida y vuelta entre dos agentes (¿seguro?, sí). Mira cómo crece la cuenta.

> **Laboratorio interactivo: Simulador de patrones: el recorrido, los tokens y dónde puede fallar**
>
> Elige un patrón para la misma tarea y mira el recorrido de los mensajes. Sube las rondas extra de conversación entre agentes y compara cómo crece el costo en cada patrón. Cambia el modelo de los agentes y mira cuánto pesa el precio del alias frente al número de conversaciones.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-lab-1

Con dos rondas extra, los agentes como herramientas pasan de 0,125 a unos 0,172 USD, el enjambre sube a unos 0,263 y el equipo con jefe también, mientras un solo agente no cambia. Una conversación entre agentes no es gratis ni siquiera cuando es corta, porque cada mensaje reenvía todo lo anterior. Y no solo es dinero: el equipo de Cognition, que desarrolla un agente de programación, argumenta que los sistemas multiagente son frágiles porque los subagentes toman decisiones sin ver el contexto de los demás. Propone dos principios: compartir el contexto y las trazas completas de los agentes, y recordar que las acciones llevan decisiones implícitas que pueden entrar en conflicto. Es una opinión, no una medición, pero señala el riesgo de fondo.

La otra cara del costo es el beneficio. Anthropic encontró que un sistema de varios agentes rinde bien en tareas de investigación con partes independientes que se pueden explorar en paralelo, y mal en dominios donde los agentes deben compartir el mismo contexto o tienen muchas dependencias entre sí. Eso nos lleva a la última pregunta.

## Cuándo no hace falta más de un agente

La regla práctica es empezar por el patrón más simple que cubra el caso. Strands Agents lo dice en su guía de patrones: se parte de un solo agente y se sube un escalón solo cuando hace falta. Un agente con buenas herramientas y buenas instrucciones suele ganarle a un equipo de agentes, que es más caro, más lento y más difícil de probar.

Conviene **dividir en varios agentes** cuando se cumple al menos una de estas condiciones:

- **Permisos distintos.** Un agente debe poder leer facturas y otro no. Separarlos pone la frontera de seguridad donde corresponde.
- **Modelos o costos distintos.** Una parte de la tarea se resuelve con `enterprise-fast` a un precio de 0,20 / 0,80 USD por millón de tokens y otra necesita `enterprise-reasoning` a 5 / 25.
- **Contexto que no cabe**, con partes independientes: cada subagente trabaja con su propio contexto y devuelve un resumen.
- **Trabajo en paralelo** de partes independientes.
- **Otra organización o equipo dueño** del agente: ahí aparece A2A.

Y conviene **no dividir** cuando los pasos comparten mucho contexto, cuando los datos de un paso son la entrada del siguiente sin posibilidad de trabajar en paralelo, o cuando la única razón es que «así se ve más ordenado». Si no puedes decir qué permiso, qué modelo, qué contexto o qué dueño se separa, probablemente es un solo agente.

Una pregunta final de calidad: ¿el equipo mejora los resultados? No se contesta con una opinión, sino con el banco de pruebas del capítulo 13. Y quién orquesta los subagentes por dentro, con qué reglas, está en [Cómo construir un arnés, capítulo 13](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html).

Practica ahora la decisión con seis casos de la empresa ficticia.

> **Laboratorio interactivo: Elige el patrón: para cada caso de la empresa ficticia, decide y compara con la justificación**
>
> Lee cada caso, elige el patrón y pulsa «Comprobar». Si el patrón que elegiste no es el más simple que cubre el caso, la justificación te dice por qué.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/04-patrones-multiagente.html#04-lab-2

> **En la práctica.** **Datos de los protocolos y frameworks citados** (fecha de corte: diciembre de 2026; son ejemplos del mercado, no recomendaciones).
>
> | Pieza | Lo verificado | Fuente |
> |---|---|---|
> | A2A | Especificación 1.0.0 (última versión liberada); proyecto abierto con licencia Apache 2.0, en la Linux Foundation y la Agentic AI Foundation según su repositorio | [especificación](https://a2a-protocol.org/latest/specification/) · [repositorio](https://github.com/a2aproject/A2A) |
> | MCP | Revisión de la especificación 2026-07-28; JSON-RPC 2.0; herramientas, recursos e indicaciones; extensión de tareas | [especificación](https://modelcontextprotocol.io/specification/latest) |
> | OpenAI Agents SDK | `as_tool()` y `handoffs`; probado en este capítulo con `openai-agents` 0.28.0 | [handoffs](https://openai.github.io/openai-agents-python/handoffs/) · [agentes](https://openai.github.io/openai-agents-python/agents/) |
> | Strands Agents | Agentes como herramientas, `GraphBuilder`, `Swarm` y A2A; versión publicada en PyPI al escribir: 1.70.0 (no probada aquí) | [patrones](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/multi-agent/multi-agent-patterns/) |
> | CrewAI | `Crew`, `Process` secuencial y jerárquico, *Flows*; versión publicada en PyPI: 1.15.54 (no probada aquí) | [crews](https://docs.crewai.com/en/concepts/crews) |
> | LangGraph y LangChain | `StateGraph`; subagentes, traspasos, habilidades y enrutador; LangGraph 1.3.5 en PyPI (no probada aquí) | [multiagente](https://docs.langchain.com/oss/python/langchain/multi-agent) |

La idea que se lleva este capítulo es una cuenta, no una moda.

**Cada agente más es una conversación más que pagar, probar y auditar.**

### Pruébate

- **¿Qué diferencia hay entre agentes como herramientas y traspaso en cuanto a quién conversa con la persona?**
  Respuesta: En agentes como herramientas, el supervisor conserva la conversación y los especialistas solo reciben un encargo y devuelven un resumen. En un traspaso, el nuevo agente toma la conversación con toda la historia.
- **¿Cómo ve un modelo un traspaso en el OpenAI Agents SDK?**
  Respuesta: Como una herramienta con nombre `transfer_to_<nombre_del_agente>`. Cuando la llama, el SDK cambia el agente activo.
- **¿Qué riesgos son propios de un enjambre?**
  Respuesta: Que los agentes se pasen la tarea en círculo, que nadie sea dueño de la respuesta final y que el camino cambie en cada ejecución. Por eso necesita topes de traspasos, pasos y tiempo.
- **¿Qué puede garantizar un grafo o flujo que los otros patrones no?**
  Respuesta: Dependencias entre pasos, ramas en paralelo que se unen y ciclos con condición de salida y tope, todo escrito en el código.
- **Según la documentación de A2A, ¿en qué se diferencian A2A y MCP?**
  Respuesta: MCP conecta un agente con sus herramientas y datos (vertical); A2A conecta agentes entre sí (horizontal). Un agente A2A razona, conserva estado y conversa; una herramienta MCP es una función estructurada.
- **¿Por qué en la tabla del capítulo el grafo gasta menos tokens que los patrones con agentes?**
  Respuesta: Porque el código lee los datos sin pasar por el modelo, y cada llamada al modelo reenvía todo el contexto; con menos llamadas hay menos tokens.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué se diferencia JSON-RPC de una API REST, y cuándo conviene cada una?
   Pista: busca «JSON-RPC vs REST».
2. ¿Qué ventajas y qué desventajas tiene gRPC frente a HTTP con JSON, y qué es Protocol Buffers?
   Pista: busca «gRPC introduction».
3. ¿Qué son los eventos enviados por el servidor (SSE) y por qué se usan para transmitir respuestas por partes?
   Pista: busca «Server-Sent Events».
4. ¿Cómo se autentica un agente ante otro agente de otra organización? Investiga OAuth 2.0 y OpenID Connect.
   Pista: busca «OAuth 2.0 client credentials».
5. ¿Qué es una condición de carrera (*race condition*) y qué pasa cuando dos agentes editan el mismo archivo a la vez?
   Pista: busca «race condition concurrent writes».

### Para saber más

- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) · artículo de Anthropic, en inglés
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) · artículo de Cognition, en inglés
- [Handoffs (OpenAI Agents SDK)](https://openai.github.io/openai-agents-python/handoffs/) · documentación, en inglés
- [Multi-agent patterns (Strands Agents)](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/multi-agent/multi-agent-patterns/) · documentación, en inglés
- [Multi-agent (LangChain)](https://docs.langchain.com/oss/python/langchain/multi-agent) · documentación, en inglés
- [A2A y MCP](https://a2a-protocol.org/latest/topics/a2a-and-mcp/) · documentación de A2A, en inglés
- [Especificación de MCP](https://modelcontextprotocol.io/specification/latest) · documentación, en inglés

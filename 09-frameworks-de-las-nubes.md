---
titulo: "Los frameworks de las nubes: Microsoft Agent Framework y Google ADK"
curso: "Frameworks de agentes"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los frameworks de las nubes: Microsoft Agent Framework y Google ADK

*Dos frameworks que nacieron dentro de una nube y se nota: Microsoft Agent Framework trae middleware, flujos y una extensión de ejecución durable pensados para Azure; Google ADK trae agentes de flujo, sesiones, artefactos y un registro de skills pensados para Google Cloud. Los dos corren fuera de su nube. La pregunta es cuánto de lo que adoptas es de la biblioteca y cuánto del servicio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html.

Los capítulos 5 a 8 recorrieron frameworks que nacieron como bibliotecas. Los dos de este capítulo nacieron en una **nube** (*cloud*, el servicio de computación que alquila un proveedor grande) y están pensados para integrarse con ella. Eso tiene una ventaja concreta, que muchas cosas ya vienen conectadas, y un costo que se paga más tarde, al salir. El capítulo los mira con las mismas preguntas del resto del curso y separa en cada uno lo que es del **SDK** (*Software Development Kit*, el kit de programación que se instala con `pip` y corre en tu proceso) de lo que es del servicio, que es la distinción del capítulo 1 aplicada a dos casos reales.

> **En la práctica.** **Ficha de Microsoft Agent Framework (fecha de corte: diciembre de 2026).**
>
> | Dato | Valor verificado |
> |---|---|
> | Qué es | Framework para programar agentes y flujos multiagente, y un agente «harness» ya armado para tareas largas |
> | Versión probada aquí | `agent-framework` 1.29.0 (Python); en esa versión, `agent-framework-core` 1.29.0 trae el núcleo |
> | Licencia | MIT |
> | Lenguajes | Python y C# (.NET); Go, en un repositorio aparte y en vista previa pública |
> | Origen | Microsoft; sucesor declarado de Semantic Kernel y AutoGen |
> | Enlace oficial | [learn.microsoft.com/agent-framework](https://learn.microsoft.com/en-us/agent-framework/overview/) |
>
> **Ficha de Google ADK (fecha de corte: diciembre de 2026).**
>
> | Dato | Valor verificado |
> |---|---|
> | Qué es | Kit de desarrollo de agentes (*Agent Development Kit*): agentes, flujos, sesiones, herramientas y evaluación |
> | Versión probada aquí | `google-adk` 2.17.1 (Python) |
> | Licencia | Apache 2.0 |
> | Lenguajes | Python, TypeScript, Go, Java y Kotlin, con funciones que no son las mismas en cada uno |
> | Origen | Google; la documentación oficial se mudó a `adk.dev` (la dirección anterior, `google.github.io/adk-docs`, redirige) |
> | Enlace oficial | [adk.dev](https://adk.dev/) |
>
> Son ejemplos del mercado, no recomendaciones. Las dos versiones se instalaron y se probaron en este curso; los nombres de clases cambian entre versiones, así que fija la versión antes de copiar nada.

## Microsoft Agent Framework: la unión de Semantic Kernel y AutoGen

Para entender de dónde viene **Microsoft Agent Framework** (*Microsoft Agent Framework*, MAF) hay que conocer a sus dos padres. **Semantic Kernel** era la biblioteca de Microsoft para meter modelos de lenguaje dentro de aplicaciones empresariales: filtros, telemetría, tipos, muchos proveedores. **AutoGen** era el proyecto de investigación para conversaciones entre varios agentes. La documentación oficial lo dice sin rodeos: Agent Framework es el **sucesor directo** de los dos, creado por los mismos equipos, y combina las abstracciones simples de AutoGen para uno o varios agentes con las funciones empresariales de Semantic Kernel (estado por sesión, tipado, filtros, telemetría). Además agrega algo que ninguno tenía: **flujos de trabajo basados en grafos** (*workflows*) para controlar explícitamente el recorrido de varios agentes. Hay guías de migración desde los dos.

> **Imagínalo así.** Imagina que una empresa tenía dos departamentos: uno de integración, que sabía conectar sistemas con reglas y bitácoras, y otro de investigación, que sabía hacer conversar a varios especialistas. Un día los fusionan bajo una sola dirección. El resultado hereda las dos culturas: el rigor del primero y la flexibilidad del segundo. Quien tenía procesos en cualquiera de los dos departamentos recibe una guía para mudarse al nuevo.

Ese pasado tiene una consecuencia práctica: si buscas ejemplos en internet, encontrarás código de Semantic Kernel y de AutoGen que ya no es el camino recomendado. Lo vigente está en el sitio oficial y en el repositorio `microsoft/agent-framework`.

Según la documentación, el framework se organiza en cuatro áreas. Los **agentes** son los individuales: usan un modelo, llaman herramientas (incluidos servidores **MCP**, *Model Context Protocol*, el protocolo para conectar herramientas del capítulo 4) y generan respuestas; el modelo puede ser de Microsoft Foundry, Azure OpenAI, OpenAI, Anthropic, Ollama y otros. El **agente harness** (*Harness Agent*) es un agente con opiniones y «baterías incluidas» para tareas largas: planificación y lista de pendientes, compactación de contexto, archivos y memoria, aprobación de herramientas del tipo «no volver a preguntar» y observabilidad (es la idea de *harness* del capítulo 1). Los **flujos** conectan agentes y funciones con caminos de ejecución explícitos. Las **integraciones** son las conexiones con proveedores de modelos, servicios de agentes, herramientas, almacenes de contexto y marcos de interfaz. La observabilidad usa **OpenTelemetry** (*OpenTelemetry*, el estándar abierto de trazas y métricas que vio el capítulo 2).

*Diagrama: **Microsoft Agent Framework en una vista.** A la izquierda, los dos proyectos de los que viene. En el centro, el SDK (franja azul): agentes, el agente harness, flujos con ejecutores y aristas, y las piezas de base que atraviesan todo: sesión, proveedores de contexto, middleware y trazas. A la derecha, lo que se conecta por una integración (franja ladrillo): modelos y servicios de Microsoft Foundry, la extensión de ejecución durable y los almacenes de memoria. Las flechas punteadas son opcionales: el SDK corre sin ninguna de ellas.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-1))

La relación con la **fecha** importa tanto como la arquitectura. El framework es joven, publica versiones con frecuencia y muchos de sus paquetes de integración todavía llevan marca de **beta** (en el paquete probado, por ejemplo, varios llevan versiones `1.0.0b…` mientras el núcleo ya está en 1.29). Por eso la ficha pide fijar la versión. También conviene saber que `pip install agent-framework` instala el conjunto completo de paquetes de integración (decenas de dependencias); el núcleo se instala solo con `pip install agent-framework-core`, y eso es lo que usa la práctica de este capítulo.

## Middleware, proveedores de contexto y ejecución durable en Azure

La sección 6 del capítulo 2 explicó dónde se interviene en un agente: ganchos, *middleware* y barreras. MAF lo resuelve con **middleware** (*middleware*, código que envuelve una operación y puede mirarla, cambiarla o cancelarla) de tres clases según qué envuelve:

- **Middleware de agente** (`AgentMiddleware`): envuelve la corrida completa. Ve los mensajes que entran y puede cambiar o reemplazar la respuesta.
- **Middleware de función** (`FunctionMiddleware`): envuelve cada llamada a una herramienta. Es el lugar natural para validar argumentos, registrar o bloquear una escritura.
- **Middleware de chat** (`ChatMiddleware`): envuelve cada llamada al modelo, incluidas las que devuelven al modelo el resultado de una herramienta.

Cada uno se puede escribir como función con el decorador correspondiente (`@agent_middleware`, `@function_middleware`, `@chat_middleware`) o como clase con un método `process`. Los de una misma clase forman una cadena en la que cada eslabón llama a `call_next()` para seguir. Si no la llama, la corrida se corta ahí; y se puede cortar de forma explícita con `MiddlewareTermination`. El de nivel de agente envuelve al de nivel de corrida, así que con `[A1, A2]` en el agente y `[R1, R2]` en la corrida el orden de entrada es A1, A2, R1, R2, y la salida es la inversa.

*Diagrama: **Un middleware es una cebolla alrededor de la llamada.** Cinco participantes arriba y el tiempo hacia abajo. La corrida entra por el middleware de agente (①), llega al cliente de chat (②) y se llama al modelo, cuyo middleware de chat corre en cada ida (③). El modelo propone dos herramientas (④), cada una pasa por el middleware de función antes de ejecutarse (⑤), los resultados vuelven (⑥) y, tras llamar de nuevo al modelo, sale el texto final por el middleware de agente (⑦). Los tres tipos de middleware son código de la empresa, no del modelo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-2))

Los **proveedores de contexto** (*context providers*) son la otra pieza de intervención, pero de entrada y no de salida: corren **antes** de cada llamada para agregar contexto (instrucciones, mensajes o herramientas) y **después** para procesar lo que pasó. Se pasan al agente con `context_providers=[...]`. En Python, `ContextProvider` define dos métodos, `before_run` y `after_run`; su especialización `HistoryProvider` carga y guarda mensajes, y `InMemoryHistoryProvider` es el que guarda el historial en memoria. Con la terminología del capítulo 2: el historial es la **sesión** (`AgentSession`, que se crea con `agent.create_session()`), y la memoria que cruza conversaciones se arma con proveedores de contexto, por ejemplo `FileMemoryProvider`, que deja que el modelo decida qué guardar y recordar en archivos. La documentación advierte un detalle que importa: se pueden configurar varios proveedores de historial, pero **solo uno** debe cargar mensajes; los demás sirven para auditoría o evaluaciones.

Un flujo de trabajo (*workflow*) de MAF es un grafo dirigido de **ejecutores** (*executors*, unidades que reciben una entrada, hacen algo y emiten una salida) unidos por **aristas** (*edges*). Se construye con `WorkflowBuilder` y se ejecuta por **superpasos** (*supersteps*): en cada uno se recogen los mensajes pendientes, se enrutan, se corren concurrentemente los ejecutores destino y se espera a que todos terminen antes de pasar al siguiente. El modelo es una variante de Pregel, el estilo de cómputo por pasos con barrera, y tiene una consecuencia: los **puntos de control** (*checkpoints*) se guardan en las fronteras entre superpasos. Python agrega, como experimental, una interfaz de programación (**API**, *Application Programming Interface*) funcional con `@workflow` y `@step` para quien prefiera escribir el flujo con `if` y bucles de Python. Un ejecutor puede ser un agente, y la propia documentación aconseja lo contrario del entusiasmo: «si puedes escribir una función para resolver la tarea, hazlo en lugar de usar un agente».

*Diagrama: **Un superpaso, paso a paso.** Cuatro participantes arriba y el tiempo hacia abajo. El motor del flujo recoge los mensajes que quedaron pendientes (①) y los enruta por las aristas a sus ejecutores destino (②); los ejecutores B y C corren al mismo tiempo (③) y devuelven su salida (④). La barrera (⑤) impide pasar al siguiente superpaso hasta que terminan todos. Entonces el motor guarda el punto de control (⑥) y empieza otra vez con los mensajes nuevos (⑦). A la derecha, la fase de cada tramo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-3))

### Práctica (en la terminal): Un agente de Microsoft con modelo falso: middleware, herramientas y un flujo sin modelo

Vas a ejecutar un agente de Agent Framework con un «cliente de chat» falso que sigue un guion, y a poner middleware alrededor de la corrida y de cada herramienta. No hace falta clave ni cuenta. Necesitas Python 3.11 o superior. Crea una carpeta con un entorno virtual e instala solo el núcleo:

```
# Windows (PowerShell)
mkdir fwag-maf
cd fwag-maf
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install agent-framework-core

# macOS y Linux
mkdir fwag-maf
cd fwag-maf
python3 -m venv .venv
source .venv/bin/activate
python -m pip install agent-framework-core
```

Guarda en la carpeta el archivo `herramientas_empresa.py` del capítulo 2. Después crea `agente_maf.py`:

```
"""Microsoft Agent Framework sin clave: un cliente de chat falso, herramientas reales y middleware."""
import asyncio
from collections.abc import Awaitable, Callable

from agent_framework import (Agent, AgentContext, BaseChatClient, ChatResponse, Content,
                             FunctionInvocationContext, FunctionInvocationLayer, Message,
                             agent_middleware, function_middleware, tool)

import herramientas_empresa as he

# Las mismas funciones del capítulo 2, envueltas como herramientas.
leer_indicador = tool(he.leer_indicador, approval_mode="never_require")
desglose = tool(he.desglose_por_motivo, approval_mode="never_require")

class ClienteFalso(FunctionInvocationLayer, BaseChatClient):
    """Un «modelo» de guion: primero pide dos herramientas, después responde con texto."""
    def __init__(self):
        super().__init__()
        self.turno = 0

    async def _inner_get_response(self, *, messages, stream, options, **kwargs):
        self.turno += 1
        if self.turno == 1:
            contenido = [
                Content.from_function_call(call_id="c1", name="leer_indicador", arguments='{"mes": "2026-11"}'),
                Content.from_function_call(call_id="c2", name="desglose_por_motivo", arguments='{"mes": "2026-11"}'),
            ]
        else:
            contenido = ["La tasa bajó de 72,0 a 66,0 %; facturación cayó a 50,0 %."]
        return ChatResponse(messages=[Message(role="assistant", contents=contenido)])

@agent_middleware
async def registra_corrida(context: AgentContext, call_next: Callable[[], Awaitable[None]]) -> None:
    print("[agente] entra la corrida")
    await call_next()
    print("[agente] sale la corrida")

@function_middleware
async def registra_herramienta(context: FunctionInvocationContext, call_next: Callable[[], Awaitable[None]]) -> None:
    print(f"[herramienta] {context.function.name}({context.arguments})")
    await call_next()
    print(f"[herramienta] devolvió {context.result[0].text}")

async def main():
    agente = Agent(client=ClienteFalso(), name="agente-indicadores",
                   instructions="Explica por qué cambió el indicador.",
                   tools=[leer_indicador, desglose],
                   middleware=[registra_corrida, registra_herramienta])
    respuesta = await agente.run("¿Por qué bajó la resolución en el primer contacto en noviembre?")
    print(respuesta.text)

asyncio.run(main())
```

Córrelo (en Windows, `-X utf8` evita que las tildes salgan rotas):

```
# Windows (PowerShell)
python -X utf8 agente_maf.py

# macOS y Linux
python3 agente_maf.py
```

Después, el flujo sin modelo, en `flujo_maf.py`. Cada ejecutor es una función con el decorador `@executor(id=…)`. `WorkflowContext[tipo]` declara qué tipo de mensaje envía al siguiente con `ctx.send_message`; el último ejecutor agrega el tipo de la salida que entrega con `ctx.yield_output`:

```
"""Un flujo de Microsoft Agent Framework sin modelo: tres ejecutores que son funciones de Python."""
import asyncio

from agent_framework import WorkflowBuilder, WorkflowContext, executor

import herramientas_empresa as he

@executor(id="pedir")
async def pedir(mes: str, ctx: WorkflowContext[str]) -> None:
    await ctx.send_message(mes)          # pasa el mes al siguiente ejecutor

@executor(id="leer")
async def leer(mes: str, ctx: WorkflowContext[dict]) -> None:
    await ctx.send_message(he.leer_indicador(mes))   # la tasa sale de la herramienta, no de un modelo

@executor(id="resumir")
async def resumir(dato: dict, ctx: WorkflowContext[None, str]) -> None:
    await ctx.yield_output(f"{dato['mes']}: {dato['tasa']} % de resolución en el primer contacto")

flujo = WorkflowBuilder(start_executor=pedir).add_edge(pedir, leer).add_edge(leer, resumir).build()

async def main():
    resultado = await flujo.run("2026-11")
    for evento in resultado:
        print(evento.type, "-", getattr(evento, "executor_id", ""), "-", evento.data)
    print("salida:", resultado.get_outputs())

asyncio.run(main())
```

Córrelo igual que el anterior:

```
# Windows (PowerShell)
python -X utf8 flujo_maf.py

# macOS y Linux
python3 flujo_maf.py
```

1. Lee el orden de las líneas de `agente_maf.py`: el middleware de agente envuelve toda la corrida y el de función envuelve cada herramienta. ¿Cuántas veces entra `registra_herramienta`?
2. Copia `registra_corrida` con otro nombre y otros mensajes (por ejemplo `[agente 2] entra` y `[agente 2] sale`) y agrégalo a la lista `middleware=[…]` después del primero. ¿En qué orden entran y salen?
3. Dentro de `registra_herramienta`, borra la línea `await call_next()` y cambia el último `print` para que imprima `context.result`. ¿La función llega a ejecutarse? ¿Qué vale el resultado?
4. Corre `flujo_maf.py` y lee los eventos. ¿Cuántos superpasos hay y qué ejecutor se invoca en cada uno?

**Qué observar:** el middleware no es del modelo: es código tuyo que corre siempre, aunque el «modelo» diga otra cosa. En el paso 2 la salida es la inversa de la entrada (entra 1, entra 2, sale 2, sale 1). En el paso 3 el resultado es `None`: la función no se ejecutó porque no llamaste a `call_next()`, que es exactamente cómo se bloquea una escritura. En el paso 4 verás los eventos `superstep_started`, `executor_invoked` y `output`: tres superpasos, uno por ejecutor, y la salida aparece en el último; el flujo avanza por superpasos y no usó ningún modelo. Esta práctica se ejecutó con `agent-framework-core` 1.29.0.

La **ejecución durable** (*durable execution*) es la parte donde MAF se apoya en Azure, y es fácil malentenderla. No viene en el núcleo. Es una **extensión** (*Durable Task extension*) que vive en su propio repositorio, `microsoft/agent-framework-durable-extension`: registras un agente en ella y la extensión lo hace durable, según su documentación, sin cambiar la lógica del agente: sesiones persistentes y puntos de control automáticos. Por dentro, cada sesión de agente es una **entidad durable** (*durable entity*) que maneja el estado de la conversación y sus puntos de control. La documentación describe dos modos de alojamiento: **Azure Functions**, con un paquete de integración que además genera los puntos de acceso (*endpoints* **HTTP**, *HyperText Transfer Protocol*, las direcciones web por las que se llama al agente), o **cómputo propio**, con el paquete base, donde la aplicación expone y protege sus propias interfaces. El respaldo recomendado es el **Durable Task Scheduler**, un servicio de Azure. En el entorno probado, el paquete `agent-framework-durabletask` está en 1.0.0 y `agent-framework-azurefunctions` aún en beta. Que una sesión persista y que un proceso sea durable son cosas distintas, y el capítulo 11 las separa con cuidado.

## Google ADK (*Agent Development Kit*): LlmAgent, SequentialAgent, ParallelAgent y LoopAgent

**Google ADK** hace una distinción que el capítulo 3 llamó el espectro de autonomía y que ADK convierte en tipos de clase. Hay agentes que **usan un modelo** para decidir y agentes que **solo controlan el orden**. Los primeros son `LlmAgent` (de *large language model*, modelo de lenguaje, el del capítulo 2; en la versión 2 también se importa como `Agent`): reciben modelo, instrucciones y herramientas, y el modelo decide. Los segundos se llaman **agentes de flujo** (*workflow agents*) y, según la documentación, **no llaman a ningún modelo** para orquestar: siguen una lógica predefinida y su ejecución es determinista. Son tres:

- `SequentialAgent` ejecuta sus subagentes en el orden de la lista; cada uno puede dejar su resultado en el estado con una clave de salida (`output_key`) para el siguiente.
- `ParallelAgent` ejecuta sus subagentes a la vez. Cada uno corre en su propia **rama** (*branch*): comparten el estado de la sesión, pero no el historial de conversación, y por eso cada uno escribe en su propia clave.
- `LoopAgent` repite sus subagentes hasta que alguno **escala** (`escalate`, la señal de «ya terminé») o se llega al máximo de iteraciones. En Python `max_iterations` vale `None` por defecto: sin alguna de las dos condiciones el ciclo no termina. La herramienta incluida `exit_loop` pone esa señal.

Además existe el agente propio: una subclase de `BaseAgent` con un método `_run_async_impl` que devuelve eventos. Es la pieza que permite poner **código de la empresa** en cualquier lugar del flujo, sin modelo.

*Diagrama: **Las tres piezas de flujo de ADK, combinadas.** Un `SequentialAgent` raíz recorre dos etapas. La primera es un `ParallelAgent` que lee octubre y noviembre al mismo tiempo, cada rama con su propia clave en el estado. La segunda es un `LoopAgent` que revisa y corrige la página de ayuda: cada vuelta corrige un defecto y, cuando la revisión da cero hallazgos, el agente emite `escalate` y el ciclo termina. Debajo, la sesión compartida: todos escriben en el mismo `state`, pero cada agente solo ve su propia rama de eventos. Ningún recuadro de esta figura llama a un modelo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-4))

Hay una novedad que cambia cómo se enseña este tema. En ADK 2 la documentación marca los agentes de flujo («plantillas», *template workflows*) como **superados** por estructuras más flexibles: los **flujos de grafo** (*graph workflows*) y los **flujos dinámicos** (*dynamic workflows*), en los que la clase `Workflow` conecta con aristas agentes y funciones de Python, y los pasos pueden decidir la ruta con eventos de ruta. En la versión probada (2.17.1) las tres clases siguen funcionando pero imprimen una advertencia de obsolescencia que dice que `SequentialAgent`, `ParallelAgent` y `LoopAgent` están «deprecated in favor of Workflow» y se retirarán en una versión futura; la advertencia añade que `Workflow` todavía no puede usarse como subagente de un `LlmAgent`. Por eso este capítulo los enseña por lo que son, patrones de control que existen en cualquier framework (secuencia, paralelo, ciclo), y muestra la práctica con las dos formas.

> **Laboratorio interactivo: Agentes de flujo de ADK: combina secuencial, paralelo y ciclo y mira el orden en que corren los subagentes**
>
> Elige cómo se leen los dos meses (uno tras otro o a la vez), cuántas iteraciones permite el ciclo y si el corrector avisa con `escalate` cuando no quedan hallazgos. La línea de tiempo muestra qué subagente corre en cada instante, qué claves quedan en el estado y cuántas vueltas se gastaron. Prueba con un máximo de 2 iteraciones: la página tiene tres defectos.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-lab-1

### Práctica (en la terminal): Los agentes de flujo de ADK con subagentes propios, sin modelo

Vas a armar el flujo de la figura con subagentes escritos en Python que llaman a las funciones del capítulo 2. Ningún paso usa un modelo: no hace falta clave. Necesitas Python 3.11 o superior (la instalación descarga unas cincuenta dependencias).

```
# Windows (PowerShell)
mkdir fwag-adk
cd fwag-adk
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install google-adk

# macOS y Linux
mkdir fwag-adk
cd fwag-adk
python3 -m venv .venv
source .venv/bin/activate
python -m pip install google-adk
```

Guarda aquí el archivo `herramientas_empresa.py` del capítulo 2 y crea `flujo_adk.py`:

```
"""Los agentes de flujo de ADK con subagentes propios: ningún paso llama a un modelo."""
import asyncio

from google.adk.agents import BaseAgent, LoopAgent, ParallelAgent, SequentialAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event, EventActions
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

import herramientas_empresa as he

def mensaje(texto):
    return types.Content(role="model", parts=[types.Part(text=texto)])

class LeeIndicador(BaseAgent):
    """Subagente propio: lee el indicador de un mes y lo deja en el estado de la sesión."""
    mes: str

    async def _run_async_impl(self, ctx: InvocationContext):
        dato = he.leer_indicador(self.mes)
        yield Event(author=self.name, content=mensaje(f"{self.mes}: {dato['tasa']} %"),
                    actions=EventActions(state_delta={f"tasa_{self.mes}": dato["tasa"]}))

class CorrigeUnDefecto(BaseAgent):
    """Revisa la página y corrige un defecto por vuelta; sin hallazgos, escala y el ciclo termina."""

    async def _run_async_impl(self, ctx: InvocationContext):
        ruta = "ayuda/factura-nueva.html"
        hallazgos = he.revisar_html(ruta)
        if not hallazgos:
            yield Event(author=self.name, content=mensaje("0 hallazgos"), actions=EventActions(escalate=True))
            return
        html = he.leer_archivo(ruta)
        if "lang" in hallazgos[0]:
            html = html.replace("<html>", '<html lang="es">')
        elif "alternativo" in hallazgos[0]:
            html = html.replace('<img src="factura-ejemplo.png">',
                                '<img src="factura-ejemplo.png" alt="Ejemplo de factura nueva: el total a pagar aparece primero">')
        else:  # el enlace roto se quita; no se crea la página que no existe
            html = html.replace('<p><a href="formato-anterior.html">Compárala con el formato anterior</a></p>\n', "")
        he.escribir_archivo(ruta, html)
        yield Event(author=self.name, content=mensaje(f"corregido: {hallazgos[0]}"))

flujo = SequentialAgent(name="flujo_empresa", sub_agents=[
    ParallelAgent(name="lee_los_dos_meses",
                  sub_agents=[LeeIndicador(name="oct", mes="2026-10"), LeeIndicador(name="nov", mes="2026-11")]),
    LoopAgent(name="corrige_la_pagina", max_iterations=5, sub_agents=[CorrigeUnDefecto(name="corrige")]),
])

async def main():
    servicio = InMemorySessionService()
    runner = Runner(app_name="demo", agent=flujo, session_service=servicio, auto_create_session=True)
    entrada = types.Content(role="user", parts=[types.Part(text="empieza")])
    async for ev in runner.run_async(user_id="celia", session_id="s1", new_message=entrada):
        texto = ev.content.parts[0].text if ev.content and ev.content.parts else ""
        print(f"{ev.author:10} {texto}")
    sesion = await servicio.get_session(app_name="demo", user_id="celia", session_id="s1")
    print("estado:", sesion.state)
    print("hallazgos finales:", he.revisar_html("ayuda/factura-nueva.html"))

asyncio.run(main())
```

```
# Windows (PowerShell)
python -X utf8 flujo_adk.py

# macOS y Linux
python3 flujo_adk.py
```

1. Mira el orden de los eventos: primero `oct` y `nov` (las dos ramas del paralelo), después `corrige` cuatro veces. ¿Por qué cuatro y no tres?
2. Cambia `max_iterations=5` por `2` y vuelve a correrlo. ¿Qué hallazgos quedan al final?
3. Mira el estado de la sesión: ¿qué claves dejaron las dos ramas?
4. Lee las advertencias de obsolescencia que imprime ADK 2 al arrancar. ¿Qué clase dice que reemplaza a las tres?

**Qué observar:** el ciclo hace tres correcciones y una vuelta más para comprobar que no quedan hallazgos; en esa vuelta el agente emite `escalate`. Con `max_iterations=2` el ciclo se corta antes y deja defectos: el límite protege contra el ciclo infinito, pero no garantiza el resultado. Las ramas del paralelo dejan sus claves en el mismo estado, pero ninguna vio los mensajes de la otra. Esta práctica se ejecutó con `google-adk` 2.17.1.

## Sesiones, eventos, artefactos y el registro remoto de skills

El **ejecutor** (*Runner*) de ADK es el motor que conduce una corrida: recibe el mensaje del usuario, avanza el agente y entrega **eventos** (*events*), los registros de todo lo que pasó (mensajes, llamadas a herramientas, cambios de estado). Alrededor del ejecutor hay servicios intercambiables, y la separación es útil porque cada uno tiene una versión local para desarrollar y otra duradera para producción.

- La **sesión** (*Session*) es la conversación en curso: guarda sus eventos y su **estado** (`session.state`, los datos de esa conversación, por ejemplo lo que dejaron las claves de salida). El `SessionService` crea, recupera y actualiza sesiones. Hay una versión en memoria (`InMemorySessionService`, que pierde todo al reiniciar), una con base de datos (`DatabaseSessionService`) y una de Vertex AI (`VertexAiSessionService`).
- La **memoria** (*Memory*) es un almacén con búsqueda que cruza conversaciones, administrado por un `MemoryService`.
- Un **artefacto** (*artifact*) es un dato binario con nombre y versión: un archivo, una imagen, un PDF. Se guarda con `save_artifact` y se recupera con `load_artifact`, y guardar con un nombre ya usado crea una versión nueva. Un nombre sin prefijo pertenece a la sesión; con el prefijo `user:` pertenece al usuario y lo ven todas sus sesiones. Las implementaciones son `InMemoryArtifactService` y `GcsArtifactService` (Google Cloud Storage). Para el agente de la página de ayuda, el artefacto es el lugar natural del HTML corregido: es un archivo con versiones, no un valor pequeño del estado.

*Diagrama: **El ejecutor de ADK y sus servicios.** Al centro, el `Runner` con el agente raíz. A su izquierda, quien lo invoca (una persona, un programa u otro agente, que puede hablarle por **A2A**, *Agent2Agent*, el protocolo entre agentes del capítulo 4). A su derecha, los servicios que se conectan: sesión y estado, memoria, artefactos, y las herramientas por MCP. Cada servicio tiene dos columnas: la versión local (en memoria, para desarrollar) y la durable (base de datos, Vertex AI o Cloud Storage). Abajo, el registro remoto de skills, un servicio de Google Cloud en vista previa.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-5))

ADK entiende las **skills** (*skills*, los paquetes de instrucciones y recursos del capítulo 2) con la misma idea de carga progresiva del resto del mercado: el nombre y la descripción se leen siempre, el cuerpo de `SKILL.md` se carga cuando el agente la usa y los recursos (`references/`, `assets/`, `scripts/`) solo cuando hacen falta. En Python se carga un directorio con `load_skill_from_dir()` y se entrega al agente dentro de un `SkillToolset`. La documentación pone el nombre en minúsculas con guiones (máximo 64 caracteres) y exige que el nombre del directorio coincida con el de la ficha. Es el mismo formato que los skills de la empresa ficticia: `ticket-triage` sería un directorio con su `SKILL.md`.

El **registro remoto de skills** es la parte que ata a la nube. Con `GCPSkillRegistry` (en `google.adk.integrations.skill_registry`) y el mismo `SkillToolset`, el agente no carga todas las skills al arrancar: **busca** en el registro con la herramienta `search_skills` y **carga** solo las que su tarea necesita con `load_skill`. La documentación lo marca como **vista previa** (*Preview*), pide un proyecto de Google Cloud con la API del registro habilitada y credenciales de aplicación, y dice que si el registro no es alcanzable el agente vuelve a las skills locales. Es una buena idea de arquitectura (un catálogo central de capacidades, el tema del capítulo 11), pero es un servicio de Google. La empresa ficticia ya tiene su propio registro de skills, `https://skills.empresa.ejemplo`; para ADK, el equivalente sería una carga desde ese catálogo y no desde el de Google.

La interoperabilidad con otros agentes se hace con A2A. Con la extra `pip install google-adk[a2a]`, la función `to_a2a(root_agent, port=…)` envuelve un agente de ADK como aplicación web que publica su **tarjeta de agente** (*agent card*) en `/.well-known/agent-card.json`, y un `RemoteA2aAgent` consume un agente remoto como si fuera un subagente local. La documentación señala A2A como experimental en Go, Java y Kotlin, y no lo marca así en Python.

## Lo que es del SDK y lo que es del servicio de la nube

La pregunta del capítulo 1 («¿qué capa resuelve esto?») se contesta aquí con una regla: una función es **del SDK** si corre en tu proceso con el paquete instalado y nada más; es **del servicio** si necesita una cuenta, un proyecto o una credencial del proveedor. La tabla separa las dos mitades de cada framework.

| Función | En el SDK (corre en tu proceso) | En el servicio de la nube (necesita cuenta del proveedor) |
|---|---|---|
| **Microsoft: agentes y flujos** | `Agent`, `WorkflowBuilder`, ejecutores, superpasos |  |
| **Microsoft: intervención** | Middleware de agente, función y chat; proveedores de contexto; trazas |  |
| **Microsoft: sesión y memoria** | `AgentSession`, `InMemoryHistoryProvider`, `FileMemoryProvider` | Almacenes de memoria como Cosmos, Redis o Azure AI Search, por paquetes de integración |
| **Microsoft: modelos** | Cualquier endpoint compatible (OpenAI, Ollama, la puerta de la empresa) | Microsoft Foundry y Azure OpenAI, con credencial de Azure |
| **Microsoft: durabilidad** | Puntos de control del flujo en tus almacenes | Extensión Durable Task, Durable Task Scheduler y Azure Functions |
| **Google: agentes de flujo y grafos** | `LlmAgent`, `BaseAgent`, `SequentialAgent`, `ParallelAgent`, `LoopAgent`, `Workflow` |  |
| **Google: sesión y artefactos** | `InMemorySessionService`, `DatabaseSessionService`, `InMemoryArtifactService` | `VertexAiSessionService`, `GcsArtifactService` |
| **Google: skills** | `SkillToolset` con directorios locales | Registro de skills de Google Cloud (vista previa) |
| **Google: modelos** | Por LiteLLM (*LiteLLM*, la puerta que traduce a muchos proveedores, capítulo 5) u Ollama, cualquier proveedor | Gemini en Vertex AI, con credencial de Google Cloud |
| **Google: despliegue** | `adk run` y servidor web local | Cloud Run, GKE (*Google Kubernetes Engine*) o el servicio administrado de agentes |

Dos observaciones. La primera: la columna derecha casi siempre es **opcional**. Los dos frameworks corren con modelos de otro proveedor y con almacenes propios, y eso es lo que permite usarlos detrás de la puerta de modelos de la empresa ficticia sin que ningún agente conozca una clave de proveedor. La segunda: la documentación de Microsoft advierte que, si se usan servidores, agentes, código o modelos de terceros que no son de Azure, la responsabilidad del uso, los costos y el flujo de datos fuera de los límites de cumplimiento de la organización es de quien construye; es el mismo criterio que pide el capítulo 11 para cualquier integración.

*Diagrama: **Dos capas, dos dueños.** A la izquierda, Microsoft Agent Framework; a la derecha, Google ADK. Cada columna tiene tres niveles: el SDK (azul), que se instala con `pip` y corre en tu proceso; las integraciones (naranja), paquetes que conectan con un servicio pero se pueden reemplazar; y el servicio de la nube (ladrillo), que requiere cuenta. Cuanto más abajo se adopta, más cuesta volver: el servicio se reemplaza por una integración propia sin tocar el SDK.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-6))

Mide tu propia dependencia en el laboratorio: marca qué servicios de cada nube adoptarías y mira cuánto costaría salir después.

> **Laboratorio interactivo: Medidor de dependencia: marca qué servicios de la nube adoptas y mira cuánto cuesta salir después**
>
> Marca los servicios de Microsoft y de Google que usarías. Cada uno tiene un costo de salida de 1 (cambiar una línea) a 5 (rehacer datos o procesos) y un reemplazo propio. El medidor suma el costo y la lista de reemplazos te dice qué interfaz conviene poner delante.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-lab-2

## Las dos tareas del curso escritas con cada uno

Las dos tareas usan el mismo archivo `herramientas_empresa.py` y el mismo alias de modelo detrás de la puerta de la empresa ficticia, `https://llm.empresa.ejemplo/v1`. Lo que cambia es la envoltura. **Los fragmentos que llaman a un modelo son ejemplos de referencia: necesitan un modelo real, y por eso no se ejecutaron.** Lo que sí se ejecutó está en las prácticas de arriba.

**Tarea 1 con Microsoft Agent Framework** (agente de indicadores, alias `enterprise-reasoning`). Las funciones se pasan tal cual a `tools=`, y el cliente apunta a la puerta de la empresa con la clave virtual:

```
# pip install agent-framework-openai   (el cliente de OpenAI viene en un paquete aparte)
import os

from agent_framework import Agent
from agent_framework.openai import OpenAIChatCompletionClient
import herramientas_empresa as he

CLAVE_VIRTUAL = os.environ["CLAVE_VIRTUAL"]   # la clave virtual del servicio, nunca la del proveedor

cliente = OpenAIChatCompletionClient(
    model="enterprise-reasoning",               # el alias, no el nombre del proveedor
    base_url="https://llm.empresa.ejemplo/v1",  # la puerta de modelos
    api_key=CLAVE_VIRTUAL,
)
agente = Agent(
    client=cliente,
    name="agente-indicadores",
    instructions=("Explica por qué cambió el indicador. Las cifras salen de las herramientas; "
                  "no calcules ni inventes."),
    tools=[he.leer_indicador, he.desglose_por_motivo, he.cambios_del_mes],
)
# respuesta = await agente.run("¿Por qué bajó la resolución en el primer contacto en noviembre?")
```

**Tarea 2 con Microsoft Agent Framework** (agente de la página de ayuda, alias `enterprise-code`). La escritura se marca con `approval_mode="always_require"`: el framework detiene la corrida y devuelve una solicitud de aprobación, que Celia resuelve antes de que la función corra:

```
# pip install agent-framework-openai
import os

from agent_framework import Agent, tool
from agent_framework.openai import OpenAIChatCompletionClient
import herramientas_empresa as he

CLAVE_VIRTUAL = os.environ["CLAVE_VIRTUAL"]   # como en la tarea 1

escribir = tool(he.escribir_archivo, approval_mode="always_require")  # espera a Celia

agente = Agent(
    client=OpenAIChatCompletionClient(model="enterprise-code",
                                      base_url="https://llm.empresa.ejemplo/v1", api_key=CLAVE_VIRTUAL),
    name="agente-pagina-ayuda",
    instructions=("Revisa ayuda/factura-nueva.html, corrige y vuelve a revisar hasta cero hallazgos. "
                  "No publiques: deja el cambio para aprobación."),
    tools=[he.leer_archivo, he.revisar_html, escribir],
)
```

**Tarea 1 con Google ADK.** Aquí el modelo entra por LiteLLM, que ADK usa para proveedores que no son Gemini (se instala aparte). Las funciones de Python se pasan en `tools=` y ADK les arma el esquema:

```
# pip install "google-adk[extensions]"   (LiteLlm viene en las extensiones)
import os

from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm
import herramientas_empresa as he

CLAVE_VIRTUAL = os.environ["CLAVE_VIRTUAL"]   # la clave virtual del servicio, nunca la del proveedor

agente = LlmAgent(
    name="agente_indicadores",
    model=LiteLlm(model="openai/enterprise-reasoning",   # alias detrás de la puerta
                  api_base="https://llm.empresa.ejemplo/v1", api_key=CLAVE_VIRTUAL),
    instruction="Explica por qué cambió el indicador. Las cifras salen de las herramientas.",
    tools=[he.leer_indicador, he.desglose_por_motivo, he.cambios_del_mes],
    output_key="explicacion",     # deja la respuesta en el estado de la sesión
)
```

**Tarea 2 con Google ADK.** El ciclo de «revisar, corregir, volver a revisar» es un `LoopAgent`: un `LlmAgent` corrige y un agente propio (el de la práctica) comprueba y escala cuando hay cero hallazgos. La confirmación de Celia se pide con `FunctionTool(..., require_confirmation=True)`:

```
import os

from google.adk.agents import LlmAgent, LoopAgent
from google.adk.models.lite_llm import LiteLlm
from google.adk.tools import FunctionTool
import herramientas_empresa as he

CLAVE_VIRTUAL = os.environ["CLAVE_VIRTUAL"]   # como en la tarea 1

corrector = LlmAgent(
    name="corrector", model=LiteLlm(model="openai/enterprise-code",
                                    api_base="https://llm.empresa.ejemplo/v1", api_key=CLAVE_VIRTUAL),
    instruction="Corrige los hallazgos de ayuda/factura-nueva.html y guarda el cambio.",
    tools=[he.leer_archivo, he.revisar_html,
           FunctionTool(he.escribir_archivo, require_confirmation=True)],   # espera a Celia
)
# `Verifica` es un BaseAgent como CorrigeUnDefecto: llama a revisar_html y escala si no hay hallazgos.
ciclo = LoopAgent(name="corrige_la_pagina", sub_agents=[corrector, Verifica(name="verifica")], max_iterations=5)
```

*Diagrama: **La aprobación humana de una escritura, en Microsoft y en Google.** Cuatro participantes arriba y el tiempo hacia abajo. Celia pide corregir la página (①) y la aplicación ejecuta el agente (②). El modelo propone llamar a `escribir_archivo` (③), pero la herramienta está marcada: en Microsoft con `approval_mode="always_require"`, en Google con `require_confirmation=True`. El framework detiene la corrida y devuelve la decisión pendiente (④); la aplicación muestra el cambio a Celia (⑤), ella aprueba o rechaza (⑥) y la aplicación reanuda la corrida con esa decisión (⑦). Solo si aprobó, la herramienta escribe (⑧).* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/09-frameworks-de-las-nubes.html#09-diagrama-7))

Lee las dos versiones con el diccionario del capítulo 2 en la mano. En Microsoft, el agente es `Agent(client=…)`, las instrucciones `instructions=`, la herramienta una función o `@tool`, y se ejecuta con `agente.run(…)`. En Google, el agente es `LlmAgent(model=…)`, las instrucciones `instruction=`, la herramienta una función de Python en `tools=[…]`, y se ejecuta con `Runner.run_async(…)`. El **ciclo de corrección**, en cambio, es un concepto distinto en cada uno: en Google es una clase (`LoopAgent`); en Microsoft sería un flujo con una arista que vuelve, o el propio bucle del agente. La lógica de las herramientas, la que de verdad importa, no cambió en ninguna.

| Pieza | Microsoft Agent Framework | Google ADK |
|---|---|---|
| Agente y modelo | `Agent(client=…)` | `LlmAgent(model=…)` |
| Instrucciones | `instructions=` | `instruction=` |
| Herramienta | función o `tool(…)` | función en `tools=[…]` o `FunctionTool` |
| Aprobación de la escritura | `approval_mode="always_require"` | `require_confirmation=True` |
| Sesión | `AgentSession` | `Session` de un `SessionService` |
| Ganchos | `AgentMiddleware`, `FunctionMiddleware`, `ChatMiddleware` | retrollamadas (`before_tool_callback`…) y plugins |
| Flujo explícito | `WorkflowBuilder` | `SequentialAgent` y compañía, o `Workflow` |
| Ejecutar | `agente.run(…)` | `Runner.run_async(…)` |

## Riesgos: dependencia del ecosistema y funciones distintas en cada lenguaje

**Riesgo 1: la dependencia se instala sin avisar.** Ningún framework te obliga a usar su nube, pero cada ejemplo, cada tutorial y cada plantilla de despliegue la usa. Los ejemplos de Microsoft empiezan por Foundry y credenciales de Azure; los de Google, por Gemini y Vertex AI. Cuando el equipo copia el ejemplo, adopta el servicio sin decidirlo. La defensa es la del capítulo 2 y la del capítulo 14: la envoltura de cada servicio detrás de una interfaz propia, y el modelo siempre detrás de la puerta de la empresa.

**Riesgo 2: los lenguajes no son iguales.** Los dos frameworks tienen varios lenguajes y ninguno tiene paridad completa. En Microsoft, Go está en vista previa pública y, según su documentación, no implementa los agentes declarativos (definidos en un archivo de configuración y no en código), CodeAct (agentes que actúan escribiendo y ejecutando código) ni los flujos funcionales. En Google, la documentación lista A2A como experimental en Go, Java y Kotlin, pero no en Python, y marca las skills como experimentales solo en TypeScript y Kotlin. La regla es la del capítulo 1: **la fecha de corte y el lenguaje** son parte de la ficha de cualquier función.

**Riesgo 3: el ritmo del cambio.** Dos señales de este mismo capítulo: ADK 2 dejó los agentes de flujo en obsolescencia mientras muchos tutoriales los enseñan como lo moderno; y MAF tiene su núcleo en 1.29 con integraciones todavía en beta. Quien escribe sobre ellos aprende a **fijar versiones** y a leer las advertencias de obsolescencia como el aviso que son.

**Riesgo 4: confundir un servicio con una garantía.** Que el SDK tenga una sesión no la hace durable, y que exista un registro de skills no lo hace el de la empresa. El capítulo 11 reúne lo que ningún framework trae, y el capítulo 12 vuelve a estas dos filas de la matriz con un peso para la dependencia.

> **Un caso real.** Un patrón frecuente en empresas que adoptan el framework de una nube: el piloto se hace con el modelo y el servicio de sesiones de esa nube, porque así funciona la guía de inicio. Meses después, la empresa decide poner una puerta de modelos propia y descubre que el código del agente construye el cliente del proveedor en veinte lugares. El arreglo, que se pudo hacer desde el primer día, es una función `crear_modelo(alias)` en un solo archivo. El costo de salir depende de dónde estaba la línea que construía el cliente.

### Pruébate

- **¿De qué dos proyectos es sucesor Microsoft Agent Framework y qué agrega que ninguno tenía?**
  Respuesta: De Semantic Kernel y AutoGen. Agrega flujos de trabajo basados en grafos, con caminos de ejecución explícitos, además de un manejo de estado por sesión y de puntos de control.
- **¿Qué clases de middleware tiene Microsoft Agent Framework y qué envuelve cada una?**
  Respuesta: De agente (la corrida completa), de función (cada llamada a una herramienta) y de chat (cada llamada al modelo).
- **¿Qué diferencia hay entre un `LlmAgent` y un `SequentialAgent` de ADK?**
  Respuesta: El `LlmAgent` usa un modelo para decidir; el `SequentialAgent` solo ejecuta sus subagentes en orden, sin llamar a ningún modelo.
- **¿Cómo termina un `LoopAgent`?**
  Respuesta: Cuando un subagente emite `escalate` o cuando se llega a `max_iterations`. En Python, ese máximo vale `None` por defecto: sin `escalate` el ciclo no termina.
- **¿Qué cambió en ADK 2 respecto a los agentes de flujo?**
  Respuesta: La documentación los marca como superados por los flujos de grafo y los flujos dinámicos (`Workflow`); en la versión 2.17.1 las clases siguen funcionando pero avisan que están en obsolescencia.
- **¿Por qué un artefacto de ADK es mejor que el estado para guardar el HTML corregido?**
  Respuesta: Porque es un dato binario o grande con nombre y versiones automáticas; el estado es para valores pequeños de la conversación.
- **Una función del SDK frente a una del servicio de la nube: ¿cómo se distinguen?**
  Respuesta: La del SDK corre en tu proceso con el paquete instalado; la del servicio necesita una cuenta, un proyecto o una credencial del proveedor.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué se gana y qué se pierde al ejecutar un flujo por superpasos con barrera (*bulk synchronous parallel*, BSP) frente a una ejecución asíncrona en la que cada ejecutor sigue en cuanto recibe su mensaje?
2. ¿Qué es una **entidad durable** (*durable entity*) y qué relación tiene con los actores y con la reproducción de historia (*replay*)?
3. ¿Qué es **Cloud Run** y en qué se diferencia de alojar un agente en un clúster de Kubernetes (GKE) o en un servidor propio?
4. ¿Cuál es la diferencia entre **Vertex AI**, **Gemini API** y Google AI Studio como orígenes del modelo?
5. ¿Qué es **Microsoft Entra ID** y qué es una *managed identity* (identidad administrada)?

### Para saber más

- [Microsoft Agent Framework: visión general](https://learn.microsoft.com/en-us/agent-framework/overview/) · documentación, en inglés
- [Middleware de agente](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/middleware/) · documentación, en inglés
- [Flujos de trabajo: constructor y ejecución](https://learn.microsoft.com/en-us/agent-framework/concepts/workflows/builder-and-execution) · documentación, en inglés
- [Extensión Durable Task para Agent Framework](https://learn.microsoft.com/en-us/azure/durable-task/sdks/durable-agents-microsoft-agent-framework) · documentación, en inglés
- [microsoft/agent-framework](https://github.com/microsoft/agent-framework) · repositorio, en inglés
- [Google ADK](https://adk.dev/) · documentación, en inglés
- [Agentes de flujo de ADK](https://adk.dev/agents/workflow-agents/) · documentación, en inglés
- [Registro de skills de Google Cloud en ADK](https://adk.dev/integrations/skills-registry/) · documentación, en inglés

Por último, la idea que se lleva este capítulo cabe en una línea.

**Integrarse con el ecosistema acelera; depender de él se paga al salir.**

---
titulo: "Strands Agents y AgentCore"
curso: "Frameworks de agentes"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/05-strands.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Strands Agents y AgentCore

*Un framework de código abierto, impulsado por AWS, que parte de una idea simple: dale al modelo instrucciones, herramientas y límites, y deja que él decida el camino. Este capítulo lo desarma pieza por pieza, lo compara con el servicio administrado que suele confundirse con él y escribe con él las dos tareas del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/05-strands.html.

Hasta aquí el curso no miró ningún producto: aprendió las preguntas. En este capítulo empieza la parte 2, ocho frameworks del mercado vistos con las mismas preguntas. El primero es **Strands Agents**. Se verá con calma porque es el ejemplo más claro de la filosofía «decide el modelo» del capítulo 3, y porque su nombre se confunde con un servicio de AWS que es otra cosa.

> **En la práctica.** **Ficha de Strands Agents (fecha de corte: diciembre de 2026).**
>
> | Dato | Valor verificado |
> |---|---|
> | Qué es | Framework para programar agentes, en forma de SDK (*Software Development Kit*, kit de desarrollo), más un harness (*agent harness*, arnés: un agente ya armado que se configura en vez de programarse) y piezas sueltas |
> | Versiones probadas aquí | `strands-agents` 1.70.0 (SDK de Python), `strands-harness` 0.8.0 (en beta, aún sin versión 1.0), `strands-agents-evals` 1.14.0 |
> | Licencia | Apache-2.0 |
> | Lenguajes | Python, TypeScript y Rust; la versión de Rust se anuncia como vista previa para desarrolladores (v0.1.0) |
> | Origen | Proyecto de código abierto impulsado por AWS; el repositorio del SDK es `strands-agents/harness-sdk` |
> | Enlace oficial | [strandsagents.com](https://strandsagents.com/) |
>
> Es un ejemplo del mercado, no una recomendación. Los nombres y versiones cambian rápido: comprueba la documentación antes de decidir nada.

## La filosofía guiada por el modelo y la anatomía de un agente Strands

Strands se presenta como un enfoque **guiado por el modelo** (*model-driven*): el programador no dibuja el flujo paso a paso. Declara un objetivo, entrega herramientas y límites, y el modelo decide qué herramienta llamar y cuándo parar. Es la posición del extremo «un solo agente libre» del espectro del capítulo 3.

> **Imagínalo así.** Piensa en un técnico de campo experimentado al que le das la orden de trabajo, la caja de herramientas y un tope de gasto. No le dictas «primero el destornillador, luego el multímetro»: él decide el orden según lo que encuentra. Un framework guiado por el modelo es la orden, la caja y el tope. Lo que cambia entre frameworks es qué tan buena es la caja y qué tan firme el tope.

La pieza central es la clase `Agent`. Un agente Strands se arma con las mismas piezas que el capítulo 2 resumió: un **modelo** (*model*), **instrucciones de sistema** (*system prompt*), **herramientas** (*tools*) y un **bucle** (*agent loop*) que se ejecuta cuando alguien llama al agente como a una función. Alrededor del bucle hay piezas opcionales: el **gestor de conversación** (*conversation manager*, recorta o resume el historial), el **gestor de sesión** (*session manager*, guarda y recupera la conversación), los **ganchos** (*hooks*) y las **intervenciones** (*interventions*), que son puntos donde el código interviene, y la telemetría con OpenTelemetry (capítulo 2).

*Diagrama: **Anatomía de un agente Strands.** La persona o el sistema llama al agente con un texto (izquierda). Dentro del objeto `Agent` están las instrucciones, las herramientas y el bucle de eventos, que habla con el modelo de un proveedor (derecha): le pide, recibe su propuesta, ejecuta la herramienta que propuso y repite. Debajo del bucle, la conversación, la sesión y los ganchos; al pie, la telemetría, que deja un tramo por cada turno y cada llamada. Las herramientas pueden venir de funciones propias o de un servidor MCP (*Model Context Protocol*, protocolo de contexto de modelos: un estándar abierto para publicar herramientas; capítulo 4).* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-diagrama-1))

Las herramientas se definen con un **decorador** (*decorator*: una línea que empieza con `@` y le agrega un comportamiento a la función que tiene debajo), `@tool`: Strands lee la firma de la función y su descripción y genera la **especificación de la herramienta** (*tool spec*), el esquema que el modelo recibe. Lo importante para el curso es lo que no aparece: ninguna línea decide el camino. El bucle lo decide el modelo en cada turno.

Veámoslo en el agente de la tarea 1, el de indicadores. Estas son las líneas esenciales; léelas una por una en el laboratorio de abajo.

> **Laboratorio interactivo: Lee el agente: qué pieza del bucle resuelve cada línea**
>
> Toca una línea del código del agente de indicadores y mira qué pieza se enciende: modelo, instrucciones, herramientas, bucle o salida. Fíjate en que la mayor parte del código son las herramientas y en que ninguna línea dice en qué orden se llaman.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-lab-1

### Práctica (en la terminal): Inspecciona la especificación de una herramienta y corre un agente sin modelo real

Vas a correr el agente de indicadores con un «modelo» falso que responde según un guion: no hace falta clave, cuenta ni red. Necesitas Python 3.10 o superior. Primero crea una carpeta de trabajo con un entorno virtual y activa el entorno.

```
# Windows (PowerShell)
mkdir fwag-strands
cd fwag-strands
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install strands-agents

# macOS y Linux
mkdir fwag-strands
cd fwag-strands
python3 -m venv .venv
source .venv/bin/activate
python -m pip install strands-agents
```

Si PowerShell no deja activar el entorno (la política de ejecución bloquea `Activate.ps1`), usa `.venv\Scripts\python` en lugar de `python` en los comandos siguientes. Guarda aquí el archivo `herramientas_empresa.py` del capítulo 2 (las mismas funciones de siempre). Después crea `modelo_guionado.py`, el modelo falso. Sale de la clase base `Model` de Strands: solo emite, como lo haría un proveedor, los eventos de un mensaje.

```
"""Un «modelo» falso para practicar sin claves: responde lo que dice un guion."""
import json
from strands.models import Model

class ModeloGuionado(Model):
    def __init__(self, guion):
        self.guion = list(guion)   # texto, o (herramienta, argumentos, id)
        self.config = {}

    def update_config(self, **cfg):
        self.config.update(cfg)

    def get_config(self):
        return self.config

    async def structured_output(self, output_model, prompt, system_prompt=None, **kw):
        raise NotImplementedError
        yield

    async def stream(self, messages, tool_specs=None, system_prompt=None, **kw):
        paso = self.guion.pop(0)
        yield {"messageStart": {"role": "assistant"}}
        if isinstance(paso, str):
            yield {"contentBlockStart": {"start": {}}}
            yield {"contentBlockDelta": {"delta": {"text": paso}}}
            yield {"contentBlockStop": {}}
            yield {"messageStop": {"stopReason": "end_turn"}}
        else:
            nombre, args, ident = paso
            yield {"contentBlockStart": {"start": {"toolUse": {"name": nombre, "toolUseId": ident}}}}
            yield {"contentBlockDelta": {"delta": {"toolUse": {"input": json.dumps(args)}}}}
            yield {"contentBlockStop": {}}
            yield {"messageStop": {"stopReason": "tool_use"}}
        yield {"metadata": {"usage": {"inputTokens": 0, "outputTokens": 0, "totalTokens": 0},
                            "metrics": {"latencyMs": 0}}}
```

Y crea `agente_indicadores.py`:

```
import json
from strands import Agent, tool
import herramientas_empresa as h
from modelo_guionado import ModeloGuionado

@tool
def leer_indicador(mes: str) -> dict:
    """Tasa de resolución en el primer contacto (%) de un mes, con sus totales.

    Args:
        mes: Mes en formato AAAA-MM, por ejemplo 2026-11.
    """
    return h.leer_indicador(mes)

@tool
def desglose_por_motivo(mes: str) -> list:
    """La misma tasa, separada por motivo de contacto.

    Args:
        mes: Mes en formato AAAA-MM.
    """
    return h.desglose_por_motivo(mes)

@tool
def cambios_del_mes(mes: str) -> list:
    """Cambios registrados en el mes (productos, procesos, horarios).

    Args:
        mes: Mes en formato AAAA-MM.
    """
    return h.cambios_del_mes(mes)

guion = [
    ("leer_indicador", {"mes": "2026-10"}, "t1"),
    ("leer_indicador", {"mes": "2026-11"}, "t2"),
    ("desglose_por_motivo", {"mes": "2026-11"}, "t3"),
    ("cambios_del_mes", {"mes": "2026-11"}, "t4"),
    "La tasa bajó de 72,0 a 66,0 %: facturación cayó de 70 a 50 % tras el nuevo formato de la factura.",
]
agente = Agent(
    model=ModeloGuionado(guion),
    tools=[leer_indicador, desglose_por_motivo, cambios_del_mes],
    system_prompt="Explicas por qué cambió un indicador. Las cifras salen de las herramientas.",
    callback_handler=None,   # sin impresión en vivo
)

print(json.dumps(agente.tool_registry.get_all_tool_specs()[0], ensure_ascii=False, indent=2))
resultado = agente("¿Por qué bajó la resolución en el primer contacto en noviembre?")
print(resultado)
print("motivo de parada:", resultado.stop_reason)
print("ciclos del bucle:", resultado.metrics.cycle_count)
print("herramientas usadas:", list(resultado.metrics.tool_metrics))
```

Córrelo (en Windows, `-X utf8` evita que las tildes salgan rotas):

```
# Windows (PowerShell)
python -X utf8 agente_indicadores.py

# macOS y Linux
python3 agente_indicadores.py
```

1. Mira la especificación que imprime la primera herramienta. Encuentra el nombre, la descripción y el esquema. ¿De dónde salió cada uno?
2. Cuenta los ciclos del bucle: son cinco, cuatro llamadas a herramientas y la respuesta final.
3. Cambia el tipo `mes: str` por `mes: int` en `leer_indicador` y vuelve a imprimir la especificación. ¿Qué cambió en el esquema?
4. Borra la línea `Args:` de la descripción de una herramienta y mira qué pasa con la descripción de su argumento.

**Qué observar:** el esquema que ve el modelo sale de tu código: del nombre de la función, de su texto de documentación y de los tipos. No es magia: si el modelo usa mal una herramienta, lo primero que se revisa es esa especificación. También se ve que el «modelo» del guion pide las herramientas en el orden que se le dio: en un agente real, ese orden lo decide un modelo de verdad, y por eso el guion no prueba que el agente razone bien, solo que las piezas están bien conectadas.

## SDK y harness: construir el motor o partir de uno armado

El sitio oficial distingue dos puntos de entrada, y la diferencia es la que el capítulo 1 llamó framework frente a harness.

- El **SDK** (se instala con `pip install strands-agents`) trae las piezas: el agente, los modelos, las herramientas, las sesiones, los almacenes de memoria opcionales (`strands.vended_memory_stores`), las skills (el plugin `AgentSkills`), el manejo de contexto, los patrones multiagente y las intervenciones. Tú armas el motor.
- El **harness** (se instala con `pip install strands-harness`) es el agente ya armado de la ficha. Según su página, trae un prompt de sistema, herramientas de shell y archivos, acceso a la web, sesiones que se retoman por identificador, memoria de largo plazo, habilidades (*skills*), subagentes, servidores MCP y un manejo de contexto que saca de la ventana los resultados de herramientas muy grandes.

Las dos opciones existen en Python, TypeScript y Rust. En el sitio, el SDK aparece como «Harness SDK» y como «Agents SDK» según la página; es el mismo paquete (`strands-agents`) y el repositorio se llama `harness-sdk`. Si lees material que mezcla los nombres, no es un error tuyo.

*Diagrama: **SDK, harness y las piezas que los acompañan.** Arriba, los dos puntos de entrada: el SDK (tú construyes el motor y lo mantienes) y el harness (parte de un agente armado y lo configuras); el harness usa el SDK. En el centro, cuatro piezas sueltas que ambos pueden usar: Box (aísla lo que el agente corre), Shell (terminal virtual para agentes), Stash (contexto montado como archivos) y Evals (casos, evaluadores y optimización). Abajo, en línea punteada, lo que el proyecto marca como experimental.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-diagrama-2))

¿Cuál conviene? Depende de la tarea. Para el agente de indicadores, que usa tres herramientas propias y debe responder con cifras del código, el SDK es suficiente y es lo más transparente. Para un agente que necesita leer y escribir archivos y correr comandos durante muchos turnos, como el que corrige la página, un harness ahorra construir esas piezas. A cambio, aceptas sus decisiones: qué recorta del contexto, qué herramientas trae y con qué permisos. Es el dilema del capítulo 1: más piezas listas, menos control. Y una advertencia práctica: el harness está en versión 0.x. Se usa sabiendo que el contrato puede cambiar.

## Las piezas del ecosistema: aislamiento, evaluaciones, optimización y la fábrica de referencia

Alrededor del SDK hay piezas que se instalan aparte. Esto es lo que dicen el sitio y las páginas oficiales en la fecha de corte:

| Pieza | Para qué sirve | Detalle verificable |
|---|---|---|
| **Box** (caja) | Correr agentes en un entorno aislado (*sandbox*) con acceso controlado | Repositorio en Rust; el sitio lo describe como aislamiento impuesto por el sistema operativo, y marca como experimental su política nativa del sistema de archivos |
| **Shell** | Una terminal virtual pensada para que los agentes la usen con seguridad | Repositorio en Rust; no expone las credenciales de la máquina |
| **Stash** | Montar fuentes de contexto como archivos y mantener un espacio de trabajo entre sesiones | Repositorio en Rust |
| **Evals** (`strands-agents-evals`) | Medir un agente: casos, evaluadores exactos y basados en modelo, simuladores de usuarios, detección de fallas, pruebas adversarias y optimización de instrucciones y descripciones de herramientas | Biblioteca de Python |
| **Decider** | Clasificar, evaluar y enrutar entradas | Listado en Labs: experimental |
| **Factory** (fábrica) | Un sistema autónomo de código abierto que atiende incidencias, las convierte en cambios probados y revisa código | Un artículo del proyecto, del 30 de noviembre de 2026, lo declara experimental |

Dos cuidados. Primero, el blog de Strands Factory explica que su protección depende del entorno que lo rodea, como una cuenta de AWS dedicada y una cuenta de GitHub con permisos limitados, y que un mantenedor aprueba cada cambio antes de fusionarlo: es una referencia, no un producto que se deje suelto con acceso a repositorios de la empresa. La fábrica de software completa, con sus sandboxes y su orquestación, es el tema del curso Fábricas de software; para la comparación entre sistemas de ese tipo mira su [capítulo del runtime del agente](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html). Segundo, las cifras de mejora que el proyecto publica sobre la optimización con Evals vienen de pruebas escogidas por quien las publica. Sirven de pista, no de promesa: el capítulo 13 enseña a medirlo con tareas propias.

Para el equipo de Rubén, lo más útil de esta lista es lo que **no** hay: no hay identidad de empleados, ni presupuesto por persona, ni catálogo de skills de la empresa. Eso se queda para el capítulo 11.

## Agentes como herramientas, enjambre, grafo y A2A en Strands

El capítulo 4 enseñó los patrones en abstracto. Strands trae los cuatro, con estos nombres:

- **Agentes como herramientas** (*agents as tools*): un agente se convierte en herramienta de otro con `agente.as_tool(name=..., description=...)`, o se envuelve a mano con `@tool` cuando se necesita preprocesar o manejar errores. Con `delegate=True` la respuesta del especialista llega a la persona sin que el supervisor la reescriba; la documentación advierte que solo una herramienta delegada puede llamarse por turno.
- **Enjambre** (`Swarm`): una lista de agentes sin jefe. A cada uno el enjambre le inyecta una herramienta, `handoff_to_agent`, con la que pasa la responsabilidad a otro. Tiene límites explícitos, `max_handoffs`, `max_iterations` y tiempos máximos, y una detección de traspasos repetitivos que viene apagada por defecto.
- **Grafo** (`GraphBuilder`): nodos que son agentes, aristas con condiciones (funciones que reciben el estado y devuelven verdadero o falso) y, si hay ciclos, un tope de ejecuciones por nodo (`set_max_node_executions`). Un grafo con ciclo y sin tope corre sin límite; el SDK avisa con una advertencia.
- **A2A** (*Agent2Agent*): `A2AServer` publica un agente por red y `A2AAgent` lo invoca como si fuera local. Se instala con `pip install 'strands-agents[a2a]'`. Para las diferencias con MCP, el capítulo 4.

*Diagrama: **Los cuatro patrones, con la tarea de la página web.** Arriba a la izquierda, un supervisor llama a un revisor y a un corrector como si fueran herramientas. Arriba a la derecha, un enjambre: el revisor pasa la responsabilidad al corrector con `handoff_to_agent`, sin jefe. Abajo a la izquierda, un grafo: la arista de «revisar» a «corregir» se toma solo si quedan hallazgos, y si no, termina. Abajo a la derecha, A2A: un agente local llama por red a un agente remoto, que puede ser de otro equipo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-diagrama-3))

La tarea 2 (revisar y corregir hasta cero hallazgos) se parece mucho a un grafo con ciclo, y lo veremos así en el capítulo siguiente. En Strands se puede escribir de cualquiera de las dos maneras. Un recordatorio del capítulo 4 que vale aquí: cada agente adicional es una conversación más que pagar, probar y auditar. Para dos tareas tan acotadas como las del curso, un solo agente con buenas herramientas suele ser lo correcto.

## Modelos de varios proveedores y la puerta LiteLLM

Strands incluye proveedores de modelos para Amazon Bedrock, Anthropic, OpenAI, Google, Ollama y otros, además de `LiteLLMModel`, que habla con **LiteLLM**: una biblioteca y un servidor intermediario (*proxy*) que traduce un mismo formato de pedido a los modelos de muchos proveedores. Si se crea un `Agent` sin indicar modelo, el SDK usa Amazon Bedrock por omisión, pero ninguno es obligatorio: la lista es parte de su atractivo para una empresa que quiere cambiar de modelo.

En la empresa ficticia, la elección ya está hecha por la plataforma: nadie en el equipo conoce la clave de un proveedor. Todos llaman a la **puerta de modelos** (capítulo 5 de Plataforma agéntica empresarial, [puerta a los modelos](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html)), un LiteLLM en `https://llm.empresa.ejemplo/v1` con los alias `enterprise-fast`, `enterprise-code` y `enterprise-reasoning`. Desde Strands eso se escribe con el proveedor de LiteLLM:

```
from strands.models.litellm import LiteLLMModel

modelo = LiteLLMModel(
    model_id="litellm_proxy/enterprise-reasoning",   # el alias, no un modelo de un proveedor
    client_args={
        "api_base": "https://llm.empresa.ejemplo/v1",
        "api_key": CLAVE_VIRTUAL,                    # la clave virtual, no la del proveedor
    },
)
```

Se instala con `pip install 'strands-agents[litellm]'`. La documentación oficial muestra dos formas de apuntar a un proxy: `use_litellm_proxy: True` dentro de `client_args`, o el prefijo `litellm_proxy/` en el `model_id`, como arriba. Dos detalles de la misma página que importan en producción: el proveedor de LiteLLM solo existe en el SDK de Python (los de TypeScript y Rust no lo implementan) y, cuando el alias no revela qué modelo hay detrás, la optimización de la caché de prompts necesita que se declare esa información con `ModelInfo`.

*Diagrama: **La puerta LiteLLM vista desde Strands.** A la izquierda, el código con Strands: un `Agent` y un `LiteLLMModel` que pide el alias `enterprise-reasoning` con una clave virtual. En el centro, la puerta de modelos de la empresa: identifica quién llama, revisa los permisos del alias, descuenta del presupuesto, traduce el alias a un modelo y pone la clave del proveedor, que vive solo ahí. A la derecha, los proveedores aprobados. Cambiar de proveedor es cambiar la configuración de la puerta, no una línea del agente.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-diagrama-4))

Esta es la razón por la que, para este curso, el proveedor de modelos casi nunca decide qué framework elegir: la puerta lo vuelve un detalle de configuración.

## Strands frente a Amazon Bedrock AgentCore: framework abierto y servicio administrado

La confusión más frecuente alrededor de Strands es creer que Strands y **Amazon Bedrock AgentCore** son lo mismo, o que uno necesita al otro. No es así. Son de capas distintas (capítulo 1):

- Strands es una **biblioteca de código abierto**: define cómo se comporta el agente.
- AgentCore es un **servicio administrado de AWS**: define dónde y cómo corre. Según la documentación de AWS, sus servicios son, entre otros, Runtime (sesiones aisladas y sin servidores), Memory, Gateway (convierte APIs y funciones en herramientas MCP), Identity, Observability (compatible con OpenTelemetry), Evaluations, Policy (control determinista de las llamadas a herramientas), Registry, Optimization, Code Interpreter y Browser. Su cobro es por consumo, sin cuotas mínimas.

AWS dice que AgentCore funciona con cualquier framework y cualquier modelo, y nombra, entre otros, a LangGraph, CrewAI, Google ADK, el SDK de agentes de OpenAI y Strands. Y al revés: Strands corre en tu portátil, en un contenedor o en un servidor propio, sin AWS. El blog de Strands Factory, por ejemplo, la despliega sobre AgentCore Runtime, pero eso es una decisión de esa fábrica, no un requisito del SDK.

*Diagrama: **Strands frente a AgentCore.** A la izquierda, Strands: biblioteca de código abierto (Apache-2.0) que define instrucciones, herramientas, bucle y patrones, y que tú operas. A la derecha, AgentCore: servicio administrado de AWS que aporta Runtime, Memory, Identity, Gateway, Observability, Evaluations y otros, y que admite agentes de cualquier framework. En el centro, la zona donde se combinan. Al pie, una advertencia: AgentCore tiene también un «Harness» propio, un bucle de agente administrado con una sola llamada de API, que no es el harness de Strands.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-diagrama-5))

Usa el laboratorio para ver, necesidad por necesidad, quién la cubre.

> **Laboratorio interactivo: Framework o servicio: qué necesidad cubre cada parte**
>
> Marca lo que tu equipo necesita (correr fuera de AWS, aislar comandos, memoria administrada, escalar sin servidores, identidad de empleados...) y mira en la tabla qué lo cubre: Strands, AgentCore o la empresa. Casi siempre la tercera columna no queda vacía.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-lab-2

Una advertencia: pensar que AgentCore puede reemplazar partes de la plataforma de la empresa es razonable en una empresa que ya vive en AWS, pero tiene un costo de salida que el capítulo 9 (dependencia del ecosistema) y el 14 (contrato común) tratan. En la empresa ficticia, que ya tiene su propia puerta de modelos y su propia identidad, AgentCore sería una opción para el runtime, no una necesidad.

### Práctica (en el navegador): Compara en la documentación oficial qué es de Strands y qué es de AgentCore

Vas a leer dos páginas públicas, sin crear cuentas: la [página principal de Strands](https://strandsagents.com/) y la [introducción de AgentCore en la documentación de AWS](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html).

1. En la de Strands, anota qué piezas aparecen (agente, harness, evals, box, shell, stash...) y cuáles se marcan como experimentales.
2. En la de AWS, anota la tabla de servicios. ¿Cuántos tienen que ver con *ejecutar* el agente y cuántos con *gobernarlo*?
3. Busca, en la de AWS, qué frameworks se mencionan como compatibles. ¿Strands es el único?
4. Busca en las dos páginas la palabra «harness». ¿Significa lo mismo en cada una?

**Qué observar:** las dos páginas nombran cosas parecidas con palabras iguales («harness», «evaluations», «memory»), pero la primera describe una biblioteca y la segunda un servicio. Por eso este curso exige, antes de comparar, preguntar siempre en qué capa está cada pieza. Las páginas cambian: anota la fecha en que las leíste.

## Las dos tareas del curso escritas con Strands

Los dos ejemplos siguientes son de **referencia: necesitan un modelo real** (el alias de la puerta). Las piezas ya las ejecutaste en esta práctica con un modelo falso; lo que cambia es el modelo.

**Tarea 1: el agente de indicadores.** Las tres herramientas son las del ejemplo de arriba. Con el modelo de la puerta:

```
from strands import Agent
from strands.models.litellm import LiteLLMModel

modelo = LiteLLMModel(
    model_id="litellm_proxy/enterprise-reasoning",
    client_args={"api_base": "https://llm.empresa.ejemplo/v1", "api_key": CLAVE_VIRTUAL},
)
agente = Agent(
    model=modelo,
    tools=[leer_indicador, desglose_por_motivo, cambios_del_mes],   # las tres de arriba
    system_prompt="Explicas por qué cambió un indicador mensual. Las cifras salen "
                  "SIEMPRE de las herramientas; no calcules ni redondees tú. "
                  "Ignora cambios que no puedan explicar la caída.",
)
print(agente("¿Por qué bajó la resolución en el primer contacto en noviembre?"))
```

La respuesta correcta está fijada por el curso: la tasa bajó 6 puntos (72,0 a 66,0 %); los contactos de facturación subieron 40 % y su tasa cayó 20 puntos (70 a 50 %) después del nuevo formato de la factura del 1 de noviembre; el resto mejoró (72,7 a 74,0 %); el cambio del chat hasta las 22:00 no explica la caída. Cómo se obtiene la salida como un objeto `ExplicacionIndicador` validado es el tema del capítulo 7. Lo importante aquí: las cifras las calculan las herramientas, no el modelo.

**Tarea 2: el agente de la página de ayuda.** El agente lee, revisa, corrige y vuelve a revisar, y se detiene antes de escribir hasta que Celia apruebe. La parada la hace un gancho que se dispara antes de cada llamada a una herramienta y usa el mecanismo de **interrupciones** (*interrupts*) del SDK: una interrupción detiene el turno del agente, devuelve el control a la aplicación y se reanuda cuando llega la respuesta de una persona. Este es el recorrido completo, con Celia como quien decide:

*Diagrama: **Parada y reanudación con aprobación.** Cuatro participantes: la aplicación, el agente, el gancho y Celia, con el tiempo hacia abajo. La aplicación llama al agente (①); el modelo pide `escribir_archivo` y, antes de ejecutarla, el agente avisa al gancho (②), que llama a `event.interrupt(...)` (③). El turno se detiene y el agente devuelve a la aplicación el motivo de parada `interrupt` con la lista de interrupciones (④); la aplicación le pregunta a Celia (⑤), que responde (⑥) cuando pueda. Para reanudar, la aplicación vuelve a llamar al agente con un `interruptResponse`, que lleva el identificador de la interrupción y la respuesta (⑦); el gancho corre otra vez y `interrupt()` devuelve la respuesta, así que la herramienta se ejecuta (⑧) y el agente termina con `end_turn` (⑨). Con «NO», el gancho cancela la herramienta y el modelo recibe el mensaje de rechazo. A la derecha, las tres fases.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html#05-diagrama-6))

Esta parte sí se ejecutó, con un modelo falso:

### Práctica (en la terminal): Detén un agente antes de que escriba y reanúdalo con la aprobación de Celia

Usa el mismo entorno virtual de la práctica anterior (con `herramientas_empresa.py` y `modelo_guionado.py` en la carpeta). Crea `agente_pagina.py`:

```
from strands import Agent, tool
from strands.hooks import HookProvider, HookRegistry, BeforeToolCallEvent
import herramientas_empresa as h
from modelo_guionado import ModeloGuionado

RUTA = "ayuda/factura-nueva.html"

@tool
def escribir_archivo(ruta: str, texto: str) -> str:
    """Guarda el texto en la copia en memoria del sitio de ayuda.

    Args:
        ruta: Ruta del archivo.
        texto: Contenido nuevo.
    """
    return h.escribir_archivo(ruta, texto)

class PedirAprobacion(HookProvider):
    """Antes de escribir, detiene el agente hasta que Celia responda."""

    def register_hooks(self, registry: HookRegistry, **kwargs) -> None:
        registry.add_callback(BeforeToolCallEvent, self.revisar)

    def revisar(self, event: BeforeToolCallEvent) -> None:
        if event.tool_use["name"] == "escribir_archivo":
            ruta = event.tool_use["input"]["ruta"]
            respuesta = event.interrupt("aprobacion-celia", reason={"ruta": ruta})
            if respuesta != "SI":
                event.cancel_tool = "Celia no aprobó el cambio."

html_corregido = h.leer_archivo(RUTA).replace("<html>", '<html lang="es">')
guion = [("escribir_archivo", {"ruta": RUTA, "texto": html_corregido}, "t1"),
         "Cambio aplicado; queda pendiente de revisión."]
agente = Agent(model=ModeloGuionado(guion), tools=[escribir_archivo],
               hooks=[PedirAprobacion()], callback_handler=None)

r = agente("Corrige el idioma de la página")
print("1) parada:", r.stop_reason, "| pide:", r.interrupts[0].name, r.interrupts[0].reason)
print("   hallazgos con el cambio sin aprobar:", len(h.revisar_html(RUTA)))

respuesta = {"interruptResponse": {"interruptId": r.interrupts[0].id, "response": "SI"}}
r = agente([respuesta])
print("2) parada:", r.stop_reason, "|", r)
resultados = [b["toolResult"] for m in agente.messages for b in m["content"] if "toolResult" in b]
print("   la herramienta le devolvió al agente:", resultados[-1]["content"])
print("   hallazgos tras la respuesta de Celia:", len(h.revisar_html(RUTA)))
```

```
# Windows (PowerShell)
python -X utf8 agente_pagina.py

# macOS y Linux
python3 agente_pagina.py
```

1. En la primera respuesta, el motivo de parada es `interrupt`, no `end_turn`. ¿Cuántos hallazgos quedan en la página mientras Celia no responde?
2. En la segunda, ¿cuántos hallazgos quedan después de aprobar? El guion corrigió solo uno de los tres defectos. Lee también la línea «la herramienta le devolvió al agente».
3. Cambia `"response": "SI"` por `"response": "NO"` y vuelve a correrlo. Mira lo que la herramienta le devolvió al agente y cuántos hallazgos quedan. El guion final dice «Cambio aplicado» aunque no se aplicó: un modelo real tendría que leer ese mensaje de rechazo y reaccionar.
4. Mira el identificador de la interrupción (`r.interrupts[0].id`). Se pasa de vuelta al reanudar: ¿qué crees que pasaría si se perdiera?

**Qué observar:** la aprobación no está en las instrucciones del agente («pide permiso antes de escribir»), que un modelo puede ignorar: está en un gancho de código que se ejecuta antes de la herramienta. El permiso lo da una pieza determinista y el modelo no puede saltársela. Esa es la regla del capítulo 3: lo que cuesta dinero o confianza no se deja al modelo.

Con un modelo real, el agente completo suma `leer_archivo` y `revisar_html` (las de `herramientas_empresa.py`, envueltas con `@tool` como arriba), un prompt que le pide repetir revisión y corrección hasta cero hallazgos, y un tope de turnos fijado fuera del modelo. Lo que no se ejecutó aquí, porque pide un modelo real, es que el agente efectivamente corrija los tres defectos: eso se mide en el capítulo 13.

La equivalencia con el diccionario del capítulo 2:

| Pieza (cap. 2) | En Strands |
|---|---|
| Modelo y proveedor | `strands.models` (`BedrockModel`, `LiteLLMModel`, `OpenAIModel`...) |
| Instrucciones y skills | `system_prompt`; las skills, con el plugin `AgentSkills` del SDK (el harness también las trae) |
| Herramienta | `@tool`, `Agent.as_tool`, herramientas MCP |
| Bucle del agente | el bucle de eventos del `Agent` |
| Estado, sesión y memoria | `agent.state` y `messages`; `session_manager`; almacenes de memoria opcionales (`strands.vended_memory_stores`); memoria de largo plazo en el harness |
| Ganchos y barreras | `HookProvider`, intervenciones (`interventions`); barreras de Bedrock en `BedrockModel` |
| Interrupción humana | `event.interrupt(...)` y `interruptResponse` |
| Trazas | telemetría con OpenTelemetry |

## Riesgos: versiones que cambian rápido, paridad entre lenguajes y piezas experimentales

- **Versiones que cambian rápido.** El SDK está en la versión 1.70 y el harness en la 0.8: dos números que se mueven a velocidades distintas. Fija versiones exactas en el archivo de dependencias y repite tus pruebas al actualizar. Un ejemplo de un cambio visible: el repositorio de herramientas comunitarias (`strands-agents/tools`) está archivado y el SDK trae ahora herramientas propias en `strands.vended_tools`.
- **Paridad entre lenguajes.** Python, TypeScript y Rust no tienen lo mismo. El proveedor de LiteLLM es solo de Python, el enjambre usa una herramienta en Python y un esquema de salida en TypeScript, y la versión de Rust se anuncia como vista previa. Si el equipo escribe en TypeScript, verifica cada pieza que necesitas.
- **Piezas experimentales.** `AgentConfig`, Decider, la política nativa del sistema de archivos de Box y Factory están marcadas como experimentales por el propio proyecto. Una pieza experimental puede cambiar sin aviso: no entra a una decisión de adopción.
- **Dos nombres para el mismo producto.** Entre «SDK», «Harness SDK» y «harness», y entre el harness de Strands y el de AgentCore, es fácil mezclar. Escribe en tus documentos el paquete exacto (`strands-agents`, `strands-harness`).
- **Lo que no trae.** Identidad de empleados, presupuesto por persona, catálogo de skills y recuperación de un proceso tras una caída. Eso es el capítulo 11.

### Pruébate

- **¿Qué significa que Strands sea «guiado por el modelo»?**
  Respuesta: Que el programador entrega objetivo, herramientas y límites, y el modelo decide qué herramienta llamar y cuándo parar. Ninguna línea de código fija el orden.
- **¿Cuál es la diferencia entre el SDK y el harness de Strands?**
  Respuesta: El SDK trae las piezas para construir tu propio agente; el harness es un agente ya armado, con herramientas de shell y archivos, sesiones, memoria y subagentes, que se configura.
- **¿Para qué sirve el decorador `@tool`?**
  Respuesta: Convierte una función en herramienta: genera el nombre, la descripción y el esquema que recibe el modelo a partir de la firma y la documentación de la función.
- **¿Por qué decimos que Strands y AgentCore son de capas distintas?**
  Respuesta: Strands es una biblioteca abierta que define el comportamiento del agente; AgentCore es un servicio administrado de AWS que define dónde y cómo corre. AgentCore admite agentes de otros frameworks, y Strands corre sin AWS.
- **¿Cómo se apunta Strands a la puerta de modelos de la empresa?**
  Respuesta: Con `LiteLLMModel`, usando el alias como `model_id` con prefijo `litellm_proxy/`, la dirección de la puerta en `api_base` y la clave virtual en `api_key`. El agente nunca ve la clave del proveedor.
- **¿Por qué la aprobación de Celia se programa como gancho y no como instrucción?**
  Respuesta: Porque una instrucción la puede ignorar el modelo y un gancho de código se ejecuta siempre antes de la herramienta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **ventana de contexto** y por qué el harness de Strands saca de ella los resultados de herramientas muy grandes?
   Pista: capítulo 5 de Cómo construir un arnés.
2. ¿Qué es la licencia **Apache-2.0** y qué le permite y le exige a una empresa que usa el software?
   Pista: busca «Apache License 2.0 explained».
3. ¿Cómo aísla un programa el sistema operativo (por ejemplo, Landlock en Linux o seatbelt en macOS) y por qué es distinto de un contenedor?
4. ¿Qué es el **caché de prompts** (*prompt caching*) y por qué un alias de proveedor puede impedir usarlo?
5. ¿Qué son `async` y `await` en Python, y qué es un generador asíncrono (un `yield` dentro de `async def`), como el método `stream` del modelo falso?
   Pista: busca «Python async generator».

### Para saber más

- [Strands Agents: sitio oficial](https://strandsagents.com/) · documentación, en inglés
- [Strands Harness SDK](https://github.com/strands-agents/harness-sdk) · repositorio, en inglés
- [Introducing Strands Factory](https://strandsagents.com/blog/introducing-strands-factory/) · artículo, en inglés
- [Strands Evals](https://strandsagents.com/evals/) · documentación, en inglés
- [LiteLLM en Strands](https://strandsagents.com/docs/user-guide/sdk/model-providers/litellm/) · documentación, en inglés
- [Amazon Bedrock AgentCore: qué es](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) · documentación de AWS, en inglés

La idea que se lleva este capítulo cabe en una línea.

**Un framework abierto define el comportamiento; el servicio administrado, dónde y cómo corre.**

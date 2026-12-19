---
titulo: "LangGraph y Deep Agents"
curso: "Frameworks de agentes"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# LangGraph y Deep Agents

*Cuando el proceso importa más que la improvisación, se dibuja: nodos, flechas y un estado compartido que se guarda después de cada paso. Este capítulo muestra cómo LangGraph convierte un proceso en un grafo que se puede pausar, esperar a una persona y retomar, y qué agrega Deep Agents por encima para tareas largas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html.

En el capítulo 5 vimos un framework que confía en el modelo para elegir el camino. LangGraph es el otro extremo del espectro del capítulo 3: **el camino lo escribe el programador** como un grafo, y el modelo trabaja dentro de los nodos que se lo piden. Su documentación lo describe como orquestación de bajo nivel para agentes de larga duración y con estado, y sus piezas centrales, los puntos de control y las interrupciones, sirven para que un proceso se pueda auditar, pausar y retomar.

> **En la práctica.** **Ficha de LangGraph y Deep Agents (fecha de corte: diciembre de 2026).**
>
> | Dato | Valor verificado |
> |---|---|
> | Qué es | LangGraph: framework y *runtime* (entorno de ejecución: lo que corre el agente y guarda su estado) de orquestación de bajo nivel para agentes de larga duración con estado, según su documentación. Deep Agents: un harness (*agent harness*, arnés: un agente ya armado) construido encima |
> | Versiones probadas aquí | `langgraph` 1.3.5, `langchain` 1.7.0, `deepagents` 0.7.53 (aún 0.x) |
> | Licencia | MIT (comprobada en los metadatos de los paquetes) |
> | Lenguajes | LangGraph: Python y JavaScript/TypeScript (`@langchain/langgraph`); Deep Agents: Python (el paquete probado aquí) |
> | Enlace oficial | [docs.langchain.com](https://docs.langchain.com/oss/python/langgraph/overview) |
>
> Es un ejemplo del mercado, no una recomendación. Las funciones y los nombres cambian rápido: comprueba la documentación antes de decidir.

## LangChain, LangGraph, Deep Agents y LangSmith: quién hace qué

Los cuatro nombres confunden porque pertenecen a la misma familia y se mezclan en los artículos. Cada uno es de una capa distinta (capítulo 1):

- **LangChain** es el **framework** (*framework*) de agentes: modelos y proveedores, herramientas, **middleware** (*middleware*: piezas de código que se intercalan antes o después de cada llamada al modelo o a una herramienta) y una función, `create_agent`, que arma el bucle de un agente.
- **LangGraph** es el **runtime** con modelo de grafo: el estado, los nodos y las aristas, los puntos de control (*checkpoints*), que guarda un **checkpointer** (*checkpointer*, guardador de puntos de control), y las interrupciones. Su documentación aclara que no requiere LangChain.
- **Deep Agents** es un **harness**: un agente ya armado, para tareas largas, con planificación opcional, archivos virtuales, subagentes y skills. Se apoya en LangChain y usa el runtime de LangGraph.
- **LangSmith** es una **plataforma**: trazas, evaluaciones, prompts y despliegue, sin ser dependencia de LangGraph.

*Diagrama: **Quién hace qué en la familia LangChain.** Arriba, Deep Agents (el harness); debajo, LangChain (el framework de agentes) y LangGraph (el runtime de grafos), de los que Deep Agents depende; a la derecha, LangSmith, la plataforma de observabilidad, que es un servicio aparte. Abajo, el mismo mapa con las cuatro capas del capítulo 1.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-diagrama-1))

En la práctica, se pueden usar por separado: un grafo de LangGraph sin ningún modelo (como en este capítulo), un agente de LangChain sin dibujar un grafo, o Deep Agents sin saber que debajo hay un grafo. Pero hay un dato que ordena todo: la función `create_deep_agent` devuelve un objeto de tipo `CompiledStateGraph`, un grafo de LangGraph. Todo lo que se aprende de grafos, puntos de control e interrupciones aplica también al harness.

## StateGraph: estado, nodos, aristas y condiciones

Un **grafo de estados** (*state graph*) se arma con tres cosas. Primero, el **estado** (*state*): un diccionario tipado que todos los nodos comparten. Segundo, los **nodos** (*nodes*): funciones que reciben el estado y devuelven un pedacito de actualización, no el estado entero. Tercero, las **aristas** (*edges*): las flechas que dicen qué nodo sigue, fijas o condicionales.

> **Imagínalo así.** Piensa en un formulario que pasa de escritorio en escritorio. Cada escritorio (nodo) lee lo que ya está escrito, agrega su sello y lo pasa. Una flecha fija dice «después de revisión, va a corrección»; una flecha condicional dice «si faltan sellos, vuelve a revisión; si no, sigue a aprobación». El formulario es el estado: lo único que viaja.

Con las dos tareas del curso, el grafo de la página de ayuda se dibuja así:

*Diagrama: **El grafo de la tarea de la página web.** Desde el inicio, el nodo «revisar» (código). Si hay hallazgos y quedan intentos, sigue «corregir», que escribe un borrador y vuelve a «revisar». Con cero hallazgos, el nodo «aprobación» se detiene y espera a Celia; si aprueba, «publicar» escribe el cambio y termina; si rechaza, termina sin publicar. Si se agotan los tres intentos, también termina. A la derecha, el estado compartido: la bitácora usa un **reductor** (*reducer*: la regla que combina las actualizaciones de una clave) que agrega en vez de sobrescribir.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-diagrama-2))

Tres ideas que conviene tener claras antes de escribir código:

1. **Los nodos devuelven actualizaciones, no el estado.** Si un nodo devuelve `{"hallazgos": [...]}`, LangGraph actualiza solo esa clave.
2. **El reductor decide cómo se combinan las actualizaciones.** Sin él, una clave se sobrescribe. Con `Annotated[list, operator.add]`, cada nodo agrega al final: así se arma una bitácora.
3. **Las condiciones son funciones de Python.** `add_conditional_edges` recibe una función que lee el estado y devuelve el nombre del siguiente nodo. El tope de reintentos de la figura está en esa función, es decir, en el código y no en las instrucciones de un modelo.

El grafo se **compila** (`compile()`) antes de usarse: ahí se revisa su estructura y se le entrega el checkpointer. El límite de pasos de una ejecución se controla con `recursion_limit`, que lanza una excepción al excederse (`GraphRecursionError`).

## Puntos de control y reanudación: seguir donde quedó

Un **punto de control** es una fotografía del estado del grafo que se guarda después de cada paso. Quien la guarda es el checkpointer. Todas las fotografías de una misma ejecución se agrupan en un **hilo** (*thread*), identificado por un `thread_id` que el programador elige. Con ese identificador se pueden hacer cuatro cosas: reanudar una ejecución cortada, esperar a una persona, mirar el historial de estados y volver a un punto anterior.

La documentación distingue los almacenes por su durabilidad: `InMemorySaver` guarda en la memoria del proceso y se pierde al reiniciarlo, y es para desarrollar y probar; `SqliteSaver` es un archivo local, y `PostgresSaver` es la opción que recomienda para producción. El modo de persistencia también se elige (`durability`: `"sync"`, `"async"` o `"exit"`), con un compromiso entre seguridad y velocidad.

*Diagrama: **Puntos de control en el tiempo.** Arriba, una primera ejecución del hilo «informe-1»: leer, calcular y avisar; se guarda un punto de control tras cada nodo. El nodo «avisar» envía el aviso a Celia y luego se cae el servicio de correo. Abajo, la reanudación con el mismo hilo: no repite «leer» ni «calcular», pero sí vuelve a correr «avisar» desde su primera línea, así que el aviso sale dos veces.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-diagrama-3))

El diagrama enseña la lección más importante del capítulo, y la fuente de errores más caros: **un punto de control guarda el estado, no lo que el nodo hizo en el mundo exterior**. Si un nodo envía un correo y se cae antes de terminar, al reanudar el nodo corre entero otra vez y el correo sale dos veces. Es un riesgo de los puntos de control, no un defecto de LangGraph. Cómo se evita (la **idempotencia**, *idempotency*) y la ejecución durable de procesos son del capítulo 11; aquí basta con la regla: **los efectos externos van en nodos propios y nunca antes de una pausa**.

Compruébalo moviendo dónde se corta la ejecución:

> **Laboratorio interactivo: Grafo con puntos de control: corta la ejecución en un nodo, reanúdala y mira qué se repite y qué no**
>
> Elige en qué nodo se corta y qué checkpointer hay. Mira qué nodos se repiten, cuántos avisos recibe Celia y cuántos puntos de control hay de dónde reanudar.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-lab-1

### Práctica (en la terminal): Corta un grafo a mitad, reanúdalo y cuenta cuántas veces corrió cada nodo

Es una demostración de los puntos de control y de su límite: al reanudar, el nodo que se cortó vuelve a correr desde su primera línea. No usa ningún modelo, clave ni red. Prepara una carpeta con su entorno virtual y guarda en ella `herramientas_empresa.py`, el archivo del capítulo 2 (esta práctica no lo importa, pero las siguientes sí).

```
# Windows (PowerShell)
mkdir fwag-langgraph
cd fwag-langgraph
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install langgraph

# macOS y Linux
mkdir fwag-langgraph
cd fwag-langgraph
python3 -m venv .venv
source .venv/bin/activate
python -m pip install langgraph
```

Si PowerShell no deja activar el entorno (la política de ejecución bloquea `Activate.ps1`), usa `.venv\Scripts\python` en lugar de `python` en los comandos siguientes.

Crea `corte_y_reanuda.py`:

```
import operator
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver

VECES = {"leer": 0, "calcular": 0, "avisar": 0}   # cuántas veces corrió cada nodo
FALLA = {"activa": True}                           # simula una caída dentro de «avisar»
AVISOS = []                                        # el efecto externo: avisos enviados

class Estado(TypedDict):
    cifras: dict
    bitacora: Annotated[list, operator.add]

def leer(estado: Estado):
    VECES["leer"] += 1
    return {"cifras": {"2026-10": 72.0, "2026-11": 66.0}, "bitacora": ["leer: cifras de dos meses"]}

def calcular(estado: Estado):
    VECES["calcular"] += 1
    c = estado["cifras"]
    return {"bitacora": [f"calcular: variación {round(c['2026-11'] - c['2026-10'], 1)} puntos"]}

def avisar(estado: Estado):
    VECES["avisar"] += 1
    AVISOS.append("aviso a Celia")                 # efecto externo, ANTES de la caída
    if FALLA["activa"]:
        raise RuntimeError("se cayó el servicio de correo")
    return {"bitacora": ["avisar: enviado"]}

g = StateGraph(Estado)
g.add_node("leer", leer)
g.add_node("calcular", calcular)
g.add_node("avisar", avisar)
g.add_edge(START, "leer")
g.add_edge("leer", "calcular")
g.add_edge("calcular", "avisar")
g.add_edge("avisar", END)
app = g.compile(checkpointer=InMemorySaver())

hilo = {"configurable": {"thread_id": "informe-1"}}
try:
    app.invoke({"cifras": {}, "bitacora": []}, hilo)
except RuntimeError as e:
    print("CAÍDA:", e)

print("guardado hasta:", app.get_state(hilo).values["bitacora"])
print("siguiente nodo:", app.get_state(hilo).next)

FALLA["activa"] = False
resultado = app.invoke(None, hilo)                 # None = «sigue donde quedó»
print("bitácora final:", resultado["bitacora"])
print("veces que corrió cada nodo:", VECES)
print("avisos enviados:", AVISOS)
```

```
# Windows (PowerShell)
python -X utf8 corte_y_reanuda.py

# macOS y Linux
python3 corte_y_reanuda.py
```

1. Mira lo que quedó guardado tras la caída: dos entradas de la bitácora y el siguiente nodo, `avisar`.
2. Mira cuántas veces corrió cada nodo. Debe decir `leer` 1, `calcular` 1 y `avisar` 2.
3. Mira cuántos avisos se enviaron. ¿Por qué dos, si el aviso «se envió» una sola vez con éxito?
4. Mueve `AVISOS.append(...)` después del `if FALLA["activa"]:` y vuelve a correrlo. ¿Cuántos avisos salen ahora? Solo cambió *cuándo* sale el aviso: si el correo se cayera justo después de enviarse, el riesgo seguiría ahí.

**Qué observar:** el punto de control evitó rehacer `leer` y `calcular`, pero no pudo deshacer el aviso que `avisar` ya había enviado antes de caerse. Es un riesgo, y cómo evitarlo es del capítulo 11, donde la «sesión persistente» no se confunde con un «proceso durable»: guardar el estado no es lo mismo que garantizar que cada efecto ocurra una sola vez. Con `InMemorySaver`, esto solo funciona mientras el proceso siga vivo; si el proceso muere, se pierde también el punto de control.

## Interrupciones: esperar a una persona

Una **interrupción** (*interrupt*) detiene el grafo en medio de un nodo, guarda su estado y devuelve el control a la aplicación con un mensaje. La ejecución queda **en pausa** sin ocupar el proceso: la persona puede responder a los cinco minutos o a los cinco días. Cuando responde, se invoca el grafo otra vez con el mismo hilo y un `Command(resume=...)`: el valor de la respuesta se convierte en lo que devuelve `interrupt()` dentro del nodo.

*Diagrama: **Interrupción y reanudación.** Cuatro participantes: la aplicación, el grafo, el checkpointer y Celia. La aplicación invoca el grafo (①); el nodo «aprobación» llama a `interrupt()` (②); el grafo guarda el estado (③) y devuelve la pregunta (④), que la aplicación muestra a Celia (⑤). Pasa el tiempo; el grafo no corre. Celia responde (⑥); la aplicación invoca de nuevo con el mismo hilo y `Command(resume=...)` (⑦); el grafo recupera el estado (⑧) y el nodo corre desde su inicio, donde `interrupt()` devuelve la respuesta (⑨).* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-diagrama-4))

Las reglas de la documentación oficial son el punto donde la mayoría se equivoca:

- **Se necesita un checkpointer y un `thread_id`.** Sin ellos no hay dónde guardar la pausa ni cómo reanudarla.
- **El nodo se repite desde su primera línea al reanudar.** Todo lo que esté antes de `interrupt()` corre dos veces: ahí no van los efectos externos. Se ponen después, o en un nodo aparte.
- **No se envuelve `interrupt()` en un `try/except` general.** La pausa funciona lanzando una excepción especial; un manejador amplio la traga.
- **El valor que se pasa a `interrupt()` debe poder serializarse** (JSON): nada de funciones ni objetos propios.
- **Los resultados se emparejan por orden.** No se saltan ni se reordenan interrupciones condicionalmente, y no se llama `interrupt()` en un `while True`; para volver a preguntar se usa una arista condicional.

El laboratorio de aprobación muestra qué se guarda y qué pasa si el servicio se reinicia mientras se espera:

> **Laboratorio interactivo: Aprobación humana: sube el monto de la compra y mira dónde se detiene el grafo y qué queda guardado**
>
> Mueve el monto y el umbral: la arista condicional decide si el grafo se detiene. Pulsa «Aprobar» o «Rechazar» para reanudarlo. Activa «el servicio se reinicia mientras se espera» y cambia de checkpointer para ver cuándo se pierde la espera.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-lab-2

### Práctica (en la terminal): Arma el grafo de la tarea de la página con una pausa para Celia

Usa el mismo entorno de la práctica anterior (con `herramientas_empresa.py` en la carpeta). Es el grafo de la figura: revisa, corrige un **borrador** (nunca el original), vuelve a revisar y, con cero hallazgos, se detiene a esperar la aprobación. Todo es código determinista, sin modelo: en un agente real, el nodo «corregir» llamaría a un modelo. Crea `grafo_pagina.py`:

```
import operator
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command
import herramientas_empresa as h

ORIGINAL = "ayuda/factura-nueva.html"
BORRADOR = "ayuda/factura-nueva.borrador.html"
CORRIDAS = {"revisar": 0, "publicar": 0}   # para ver qué se repite al reanudar

class Estado(TypedDict):
    ruta: str
    hallazgos: list
    intentos: int
    bitacora: Annotated[list, operator.add]   # el reductor agrega; sin él, sobrescribiría

def revisar(estado: Estado):
    CORRIDAS["revisar"] += 1
    hallazgos = h.revisar_html(estado["ruta"])
    return {"hallazgos": hallazgos, "bitacora": [f"revisar {estado['ruta']}: {len(hallazgos)} hallazgos"]}

def corregir(estado: Estado):
    # En un agente real aquí propondría el arreglo un modelo; en esta práctica es una regla fija.
    html = h.leer_archivo(estado["ruta"])
    html = html.replace("<html>", '<html lang="es">')
    html = html.replace('<img src="factura-ejemplo.png">',
                        '<img src="factura-ejemplo.png" alt="Ejemplo de factura nueva: el total a pagar aparece primero">')
    html = html.replace('<p><a href="formato-anterior.html">Compárala con el formato anterior</a></p>\n', "")
    h.escribir_archivo(BORRADOR, html)          # solo la copia; el original no se toca
    return {"ruta": BORRADOR, "intentos": estado["intentos"] + 1,
            "bitacora": ["corregir: borrador guardado"]}

def decidir(estado: Estado):
    if not estado["hallazgos"]:
        return "aprobacion"
    return "corregir" if estado["intentos"] < 3 else END   # tope de reintentos: lo fija el código

def aprobacion(estado: Estado):
    decision = interrupt({"pregunta": "¿Celia aprueba publicar la página corregida?",
                          "borrador": estado["ruta"]})
    return {"bitacora": [f"aprobacion: {decision}"]}

def despues_de_aprobar(estado: Estado):
    return "publicar" if estado["bitacora"][-1].endswith("True") else END

def publicar(estado: Estado):
    CORRIDAS["publicar"] += 1
    msg = h.escribir_archivo(ORIGINAL, h.leer_archivo(BORRADOR))
    return {"bitacora": [msg]}

g = StateGraph(Estado)
for nombre, f in [("revisar", revisar), ("corregir", corregir),
                  ("aprobacion", aprobacion), ("publicar", publicar)]:
    g.add_node(nombre, f)
g.add_edge(START, "revisar")
g.add_conditional_edges("revisar", decidir, ["corregir", "aprobacion", END])
g.add_edge("corregir", "revisar")
g.add_conditional_edges("aprobacion", despues_de_aprobar, ["publicar", END])
g.add_edge("publicar", END)
app = g.compile(checkpointer=InMemorySaver())

hilo = {"configurable": {"thread_id": "pagina-1"}}
r = app.invoke({"ruta": ORIGINAL, "hallazgos": [], "intentos": 0, "bitacora": []}, hilo)
print("PAUSA:", r["__interrupt__"][0].value)
print("siguiente nodo:", app.get_state(hilo).next)
print("original sin tocar:", len(h.revisar_html(ORIGINAL)), "hallazgos")
r = app.invoke(Command(resume=True), hilo)
print("\n".join(r["bitacora"]))
print("hallazgos del original ahora:", h.revisar_html(ORIGINAL))
print("corridas:", CORRIDAS)

print("pasos guardados:", [e.metadata.get("step") for e in app.get_state_history(hilo)][::-1])
```

```
# Windows (PowerShell)
python -X utf8 grafo_pagina.py

# macOS y Linux
python3 grafo_pagina.py
```

1. Mira la línea `PAUSA`: la pregunta para Celia sale de `interrupt()`. Mira también cuántos hallazgos tiene el **original** mientras espera: sigue con los tres.
2. Cuenta las corridas: `revisar` corrió dos veces (la página original y el borrador) y `publicar`, una.
3. Cambia `Command(resume=True)` por `Command(resume=False)` y vuelve a correrlo. ¿Qué dice la bitácora? ¿Cuántos hallazgos tiene ahora el original?
4. Sube `intentos < 3` a `intentos < 0` en `decidir` y mira cómo cambia el recorrido. ¿Dónde está el tope: en el código o en un prompt?

**Qué observar:** el grafo se detuvo antes de publicar por construcción, no porque alguien le haya pedido «ten cuidado» a un modelo. La aprobación es un nodo con una arista condicional; si Celia rechaza, `publicar` nunca corre. Compara con el gancho del capítulo 5: allá la pausa estaba en un punto de intervención antes de cada herramienta; aquí es un nodo del proceso.

## Deep Agents: planificación, archivos, skills y subagentes

LangGraph exige dibujar el proceso. Cuando la tarea es larga y abierta (investigar, programar, redactar un informe de muchas partes), dibujarlo todo es impráctico. Para eso existe **Deep Agents** (`pip install deepagents`): un harness que entrega, ya armados, los recursos que suelen necesitar los agentes de tareas largas.

- **Archivos virtuales** (*virtual filesystem*): herramientas `ls`, `read_file`, `write_file`, `edit_file`, `delete`, `glob` y `grep`. El agente guarda en archivos lo que no cabe en su contexto. Un `execute` de shell existe solo con un backend de aislamiento (*sandbox*).
- **Subagentes** (*subagents*): una herramienta `task` que lanza otro agente con su propio contexto aislado. Al agente principal solo le vuelve el resumen, no todas las llamadas intermedias. Un subagente `general-purpose` viene por omisión.
- **Skills**: carpetas con un archivo `SKILL.md`; el agente lee su encabezado al arrancar y el contenido completo solo cuando la tarea lo pide.
- **Memoria y permisos**, y **aprobación humana** con el parámetro `interrupt_on`, que exige un checkpointer.
- **Planificación** con una lista de tareas (`write_todos`): según la documentación, desde la versión 0.7 es **opcional** y se agrega con un middleware. En la versión 0.7.53 que se probó, la herramienta no aparece entre las del agente base.

*Diagrama: **Anatomía de un agente profundo.** `create_deep_agent(...)` arma un grafo de LangGraph. Dentro: el modelo y las instrucciones, las herramientas del equipo, los archivos virtuales, los subagentes con contexto aislado, las skills y la memoria, y la aprobación humana con `interrupt_on`. La planificación con lista de tareas es opcional. A la derecha, lo que hereda de LangGraph: ejecución durable, puntos de control, interrupciones y transmisión de eventos.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html#06-diagrama-5))

Un detalle de diseño que conecta con el capítulo 3: Deep Agents pone la autonomía **dentro** de cada nodo y el control **entre** nodos. El agente decide cómo usar sus archivos y subagentes, pero la aprobación, el checkpointer y los límites son piezas del grafo que lo envuelve. Eso es lo que la frase del capítulo resume.

### Práctica (en la terminal): Mira un agente profundo con un modelo falso y detén su escritura con `interrupt_on`

Esta práctica instala bastante más (`deepagents` trae LangChain y otras dependencias: unos cientos de megabytes). Usa un entorno aparte y guarda en la carpeta `herramientas_empresa.py`.

```
# Windows (PowerShell)
mkdir fwag-deepagents
cd fwag-deepagents
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install deepagents

# macOS y Linux
mkdir fwag-deepagents
cd fwag-deepagents
python3 -m venv .venv
source .venv/bin/activate
python -m pip install deepagents
```

Si PowerShell no deja activar el entorno (la política de ejecución bloquea `Activate.ps1`), usa `.venv\Scripts\python` en lugar de `python` en los comandos siguientes.

Crea `agente_profundo.py`. El «modelo» es un guion: revisa la página, intenta escribirla y cierra.

```
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.tools import tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command
from deepagents import create_deep_agent
import herramientas_empresa as h

RUTA = "ayuda/factura-nueva.html"

@tool
def revisar_html(ruta: str) -> list:
    """Hallazgos de una revisión simple: idioma, texto alternativo y enlaces rotos."""
    return h.revisar_html(ruta)

@tool
def escribir_archivo(ruta: str, texto: str) -> str:
    """Guarda el texto en la copia en memoria del sitio de ayuda."""
    return h.escribir_archivo(ruta, texto)

class ModeloGuionado(GenericFakeChatModel):
    """Modelo falso: responde el guion y acepta que le conecten herramientas."""

    def bind_tools(self, tools, **kwargs):
        return self

def llamada(nombre, args, ident):
    return AIMessage(content="", tool_calls=[{"name": nombre, "args": args, "id": ident}])

html = h.leer_archivo(RUTA).replace("<html>", '<html lang="es">')
guion = iter([llamada("revisar_html", {"ruta": RUTA}, "t1"),
              llamada("escribir_archivo", {"ruta": RUTA, "texto": html}, "t2"),
              AIMessage(content="Cambio aplicado.")])

agente = create_deep_agent(
    model=ModeloGuionado(messages=guion),
    tools=[revisar_html, escribir_archivo],
    system_prompt="Revisas y corriges la página de ayuda. Nunca publicas sin aprobación.",
    interrupt_on={"escribir_archivo": {"allowed_decisions": ["approve", "reject"]}},
    checkpointer=InMemorySaver(),          # obligatorio para poder pausar
)
print("¿es un grafo de LangGraph?", type(agente).__name__)

hilo = {"configurable": {"thread_id": "pagina-1"}}
r = agente.invoke({"messages": [{"role": "user", "content": "Corrige la página"}]}, hilo)
pedido = r["__interrupt__"][0].value["action_requests"][0]
print("PAUSA antes de:", pedido["name"], "| hallazgos hoy:", len(h.revisar_html(RUTA)))

r = agente.invoke(Command(resume={"decisions": [{"type": "approve"}]}), hilo)
print("tras aprobar:", r["messages"][-1].content, "| hallazgos:", len(h.revisar_html(RUTA)))
```

```
# Windows (PowerShell)
python -X utf8 agente_profundo.py

# macOS y Linux
python3 agente_profundo.py
```

1. Mira el tipo que imprime la primera línea: es un grafo de LangGraph.
2. Mira la línea `PAUSA`: el agente se detuvo **antes** de `escribir_archivo`. ¿Cuántos hallazgos tiene la página en ese momento?
3. Cambia `{"type": "approve"}` por `{"type": "reject", "message": "No se aprueba."}` y vuelve a correrlo. ¿Qué queda en la página?
4. Quita `"escribir_archivo"` de `interrupt_on` y ejecútalo otra vez. ¿Se detiene? El script falla en la línea de `PAUSA` con `KeyError: '__interrupt__'`: la corrida terminó sola, sin pausa, y la página quedó escrita sin que nadie la aprobara.

**Qué observar:** la aprobación de un agente profundo usa las mismas piezas que el grafo de la práctica anterior (un checkpointer, un hilo y `Command(resume=...)`), solo con otra forma de pedirla. Lo que el guion no demuestra es que un modelo real corrija bien la página: eso se mide con el banco de pruebas del capítulo 13.

## Las dos tareas del curso escritas con LangGraph

**Tarea 2: la página de ayuda.** Ya está arriba: es el grafo de la figura 2, ejecutado de verdad, con una pausa para Celia. Corrige como lo fijó el curso: pone `lang="es"`, agrega el texto alternativo de la imagen y quita el enlace roto (no crea la página que faltaba). Lo que en un agente real pondría un modelo es solo el nodo «corregir»; el resto (revisar, el tope de intentos, la aprobación y la publicación) es código.

**Tarea 1: el agente de indicadores.** Con LangGraph se escribe como tres nodos: uno de código reúne las cifras, uno con modelo las redacta y otro de código verifica que la explicación cite las cifras reales. Así las cifras nunca pasan por el modelo. Este ejemplo se ejecutó con un modelo falso; con uno real, el modelo sería el alias de la puerta de la empresa ficticia:

```
from typing_extensions import TypedDict
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langgraph.graph import StateGraph, START, END
import herramientas_empresa as h

# Con un modelo real: modelo = ChatOpenAI(model="enterprise-reasoning",
#     base_url="https://llm.empresa.ejemplo/v1", api_key=CLAVE_VIRTUAL)
modelo = GenericFakeChatModel(messages=iter([AIMessage(
    content="La tasa bajó de 72,0 a 66,0 %. Facturación cayó de 70,0 a 50,0 % tras el nuevo formato "
            "de la factura (2026-11-01); el resto subió de 72,7 a 74,0 %.")]))

class Estado(TypedDict):
    cifras: dict
    explicacion: str
    valida: bool

def reunir(estado: Estado):                      # código: las cifras no pasan por el modelo
    return {"cifras": {
        "octubre": h.leer_indicador("2026-10"), "noviembre": h.leer_indicador("2026-11"),
        "motivos": h.desglose_por_motivo("2026-11"), "cambios": h.cambios_del_mes("2026-11")}}

def redactar(estado: Estado):                    # el modelo solo redacta con esas cifras
    pedido = f"Explica por qué bajó la resolución en el primer contacto. Datos: {estado['cifras']}"
    return {"explicacion": modelo.invoke(pedido).content}

def verificar(estado: Estado):                   # código: ¿la explicación cita las cifras reales?
    texto = estado["explicacion"]
    return {"valida": "66,0" in texto and "50,0" in texto}

g = StateGraph(Estado)
g.add_node("reunir", reunir)
g.add_node("redactar", redactar)
g.add_node("verificar", verificar)
g.add_edge(START, "reunir")
g.add_edge("reunir", "redactar")
g.add_edge("redactar", "verificar")
g.add_edge("verificar", END)
app = g.compile()

r = app.invoke({})
print(r["explicacion"])
print("cifras verificadas:", r["valida"])
```

El modelo real se arma con `ChatOpenAI` (paquete `langchain-openai`), apuntando a la puerta de modelos como a cualquier servicio compatible con la API de OpenAI. Es un **ejemplo de referencia; necesita un modelo**: la verificación solo comprueba que las cifras estén en el texto, no que la explicación sea buena. Para un agente que escoge sus propias herramientas sin dibujar el grafo, LangChain ofrece `create_agent(model=..., tools=[...], system_prompt=...)`, que también se ejecutó con un modelo falso. La salida estructurada (`ExplicacionIndicador`) es del capítulo 7.

La equivalencia con el diccionario del capítulo 2:

| Pieza (cap. 2) | En LangGraph y Deep Agents |
|---|---|
| Modelo y proveedor | modelos de LangChain (`ChatOpenAI`, `init_chat_model`...) |
| Instrucciones | `system_prompt`; las skills, en Deep Agents (`SKILL.md`) |
| Herramienta | funciones con `@tool` de LangChain; las de archivos, de Deep Agents |
| Bucle del agente | `create_agent`; o un ciclo de aristas en un grafo |
| Estado, sesión y memoria | el estado del grafo; el hilo y sus puntos de control; el almacén de memoria (`store`) |
| Ganchos y barreras | middleware de LangChain; nodos de verificación en el grafo |
| Interrupción humana | `interrupt()` y `Command(resume=...)`; `interrupt_on` en Deep Agents |
| Trazas | LangSmith, o OpenTelemetry |

## Riesgos: curva de aprendizaje, grafos difíciles de mantener e idempotencia en los reintentos

- **Curva de aprendizaje.** El modelo mental (estado, reductores, aristas, hilos, puntos de control) es más largo que el de un agente que se llama como una función. Un equipo nuevo tarda en tenerlo claro.
- **Grafos difíciles de mantener.** Un grafo con veinte nodos y aristas condicionales cruzadas se vuelve un diagrama que nadie se atreve a tocar. Se mitiga con subgrafos, pruebas por nodo y la regla de no meter lógica de negocio en los prompts.
- **Idempotencia en los reintentos.** Es el riesgo del diagrama 3: el nodo vuelve a correr desde su inicio al reanudar. Los efectos externos no se protegen solos: cómo hacerlo es del capítulo 11.
- **El estado crece.** Los puntos de control se acumulan; la documentación sugiere podarlos con una tarea programada.
- **Dos mundos de nombres.** Entre LangChain, LangGraph y Deep Agents, un artículo puede mezclar capas. Anota en tus documentos el paquete exacto.
- **Deep Agents es 0.x.** El propio cambio de la planificación (de activa a opcional en 0.7) muestra que su contrato se mueve.
- **Una plataforma aparte.** LangSmith es un servicio de LangChain; revisa sus condiciones en su sitio antes de contar con él. LangGraph funciona sin él.

### Pruébate

- **¿Qué es un reductor en un grafo de estados?**
  Respuesta: Una regla que dice cómo se combinan las actualizaciones de una clave del estado. Sin reductor, la clave se sobrescribe; con `operator.add` sobre una lista, cada nodo agrega al final.
- **¿Qué guarda un punto de control y qué no?**
  Respuesta: Guarda el estado del grafo después de cada paso, dentro de un hilo. No guarda lo que el nodo hizo en el mundo exterior: si un nodo envió un correo y se cayó, el correo no se «deshace».
- **¿Por qué un efecto externo no debe ir antes de `interrupt()` en un nodo?**
  Respuesta: Porque al reanudar el nodo corre desde su primera línea: lo que esté antes de `interrupt()` se ejecuta dos veces.
- **¿Qué necesita una interrupción para poder reanudarse?**
  Respuesta: Un checkpointer y el mismo `thread_id`; se reanuda invocando con `Command(resume=...)`.
- **¿Qué pasa con un `InMemorySaver` si el proceso se reinicia mientras se espera la aprobación?**
  Respuesta: Se pierde el estado: no hay nada que reanudar. Para producción se usa un checkpointer durable, como el de Postgres.
- **¿Qué es Deep Agents respecto a LangGraph?**
  Respuesta: Un harness construido encima: `create_deep_agent` devuelve un grafo de LangGraph con archivos virtuales, subagentes, skills y aprobación humana ya armados.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **transacción** de base de datos y por qué importa que guardar un punto de control sea atómico (todo o nada)?
   Pista: busca «ACID transactions».
2. ¿Qué es un **grafo acíclico dirigido** (*DAG*) y en qué se diferencia de un grafo con ciclos como el de la tarea de la página?
3. ¿Cómo se serializa un estado en JSON y por qué un objeto con funciones no se puede guardar?
4. ¿Qué diferencia hay entre una base de datos SQLite y una PostgreSQL, y por qué PostgreSQL se recomienda cuando varios procesos escriben a la vez?
5. ¿Qué es el **estándar de skills** (`SKILL.md`) y quién lo mantiene?

### Para saber más

- [LangGraph: visión general](https://docs.langchain.com/oss/python/langgraph/overview) · documentación, en inglés
- [LangGraph: interrupciones](https://docs.langchain.com/oss/python/langgraph/interrupts) · documentación, en inglés
- [LangGraph: persistencia](https://docs.langchain.com/oss/python/langgraph/persistence) · documentación, en inglés
- [LangGraph: API de grafos](https://docs.langchain.com/oss/python/langgraph/graph-api) · documentación, en inglés
- [Deep Agents: visión general](https://docs.langchain.com/oss/python/deepagents/overview) · documentación, en inglés
- [Deep Agents: aprobación humana](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop) · documentación, en inglés

La idea que se lleva este capítulo cabe en una línea.

**El grafo pone el control; el agente pone la autonomía dentro de cada nodo.**

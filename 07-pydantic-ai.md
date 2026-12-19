---
titulo: "Pydantic AI: agentes con contratos tipados"
curso: "Frameworks de agentes"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pydantic AI: agentes con contratos tipados

*Un framework que trata al agente como un componente de software: recibe entradas con tipo, usa dependencias declaradas y entrega una salida validada, o la rechaza. Este capítulo recorre ese contrato, explica por qué un tipo correcto no es una cifra correcta y prueba el agente sin llamar a ningún modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html.

Los capítulos 5 y 6 mostraron dos maneras de organizar un agente: guiado por el modelo (Strands) y como grafo de estados (LangGraph). **Pydantic AI** parte de otra pregunta, más cercana a la de un equipo de backend: ¿qué entra, qué sale y quién garantiza que lo que sale tiene la forma y los datos correctos? Su respuesta es el mismo mecanismo que Python ya usa para validar datos, y por eso este capítulo se parece más a diseñar una API que a escribir un prompt.

> **En la práctica.** **Ficha de Pydantic AI (fecha de corte: diciembre de 2026).**
>
> | Dato | Valor verificado |
> |---|---|
> | Qué es | Framework (SDK, *Software Development Kit*, kit de desarrollo) de Python para agentes con entradas, dependencias y salidas tipadas; trae su harness (*agent harness*, arnés: un agente ya armado con capacidades listas) como paquete aparte |
> | Versiones probadas aquí | `pydantic-ai-slim` 2.82.0 (publicada el 16 de diciembre de 2026) con `pydantic` 2.14.4; `pydantic-ai-harness` 0.82.0, que la propia documentación llama versión 0.x (la API puede cambiar entre versiones menores) |
> | Licencia | MIT (en ambos repositorios) |
> | Lenguaje | Python 3.11 o superior |
> | Origen | El equipo de Pydantic, autor de la biblioteca de validación de datos del mismo nombre |
> | Enlace oficial | [pydantic.dev/docs/ai](https://pydantic.dev/docs/ai/overview/) y [github.com/pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) |
>
> El material de partida de este curso describía un «harness» de Pydantic AI. Existe: es el paquete `pydantic-ai-harness`, con capacidades listas como archivos, *shell*, memoria, skills, barreras y un agente de código llamado Coder. Su documentación no declara que esté listo para producción, y el índice de paquetes de Python lo clasifica como «alfa», así que aquí se menciona, no se recomienda.
>
> Es un ejemplo del mercado, no una recomendación. Los nombres y las versiones cambian rápido: comprueba la documentación antes de decidir.

## El contrato: salidas estructuradas con modelos de Pydantic

Un agente que explica por qué cayó un indicador puede contestar con un párrafo. Para una persona basta. Para un sistema que va a guardar el resultado, mostrarlo en un tablero o pasárselo a otro agente, un párrafo no sirve: hay que sacarle las cifras con otro programa, y ese programa se rompe cuando el modelo cambia de redacción.

> **Imagínalo así.** Piensa en un formulario de reclamo en ventanilla. La funcionaria puede escuchar al cliente contar su historia, pero lo que entra al sistema es el formulario: campos con nombre, números donde van números, una lista donde van varias causas. Si falta un campo o el monto no es un número, el sistema devuelve el formulario sin recibirlo. Un **contrato tipado** es ese formulario para la salida de un agente.

En Pydantic AI el formulario es una clase. Una **clase de Pydantic** (`BaseModel`) declara los campos y sus tipos; el agente recibe esa clase en `output_type` y su resultado deja de ser texto: es un objeto de esa clase. Esta es la salida que fijó el curso para la tarea del indicador, la que usarán todos los frameworks desde aquí:

```
class ExplicacionIndicador(BaseModel):
    indicador: str
    mes: str
    valor_anterior: float
    valor_actual: float
    variacion_pp: float            # variación en puntos porcentuales
    causas: list[str]
    evidencia: list[str]

agente = Agent("proveedor:modelo", output_type=ExplicacionIndicador)
resultado = agente.run_sync("¿Por qué bajó la resolución en noviembre?")
print(resultado.output.variacion_pp)     # un número, no un texto
```

Detrás de esas pocas líneas ocurre lo siguiente. Pydantic convierte la clase en un **esquema JSON** (*JSON Schema*, una descripción en texto de los campos y tipos permitidos) y se lo muestra al modelo. Por defecto lo presenta como una herramienta especial de salida: el modelo no «contesta», llama a una herramienta cuyos argumentos son los campos del formulario. Cuando llega la llamada, Pydantic valida los argumentos contra la clase. Si pasan, el programa recibe un objeto. Si no (falta un campo, un número llegó como texto), Pydantic le devuelve el error al modelo y le pide que lo corrija, hasta un número de intentos que se configura.

*Diagrama: **Anatomía de un agente Pydantic AI.** A la izquierda, lo que entra a una corrida: la pregunta y las dependencias (el mes de comparación y la fuente de las cifras). En el centro, el agente, con sus cuatro piezas: instrucciones, herramientas, el contrato de salida y el validador (la comprobación de la salida, que se explica en la sección 3). A la derecha, el modelo, que el agente conoce solo por su nombre. Las flechas de abajo dicen quién habla con quién: el agente pide, el modelo propone, el código ejecuta y valida. Todo lo que cruza hacia el programa llega con tipo.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-diagrama-1))

Pydantic AI ofrece tres maneras de pedirle al modelo la salida estructurada, según lo que cada proveedor soporte: por **herramienta de salida** (la opción por defecto), por **formato nativo de JSON** del proveedor (`NativeOutput`) o por **instrucciones con el esquema dentro** (`PromptedOutput`), que sirve con cualquier modelo pero es la menos fiable. Lo que no cambia es el contrato: lo escribes una vez, como clase, y funciona igual con cualquiera.

El mismo agente puede devolver varias formas. `output_type` acepta una lista de tipos o uniones, y así un agente puede responder con una `ExplicacionIndicador` o con una pregunta aclaratoria. La estructura general de las salidas, para cualquier proveedor y sin este framework, es tema del capítulo 5 de [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/05-salidas-estructuradas.html).

Este diseño tiene una consecuencia que conviene decir pronto. El contrato **escribe a la vista de todos** lo que el agente promete. Un revisor de código no tiene que adivinar qué devuelve el agente de indicadores: lee la clase. Un tablero puede importar la misma clase. Otro agente puede recibirla como entrada. Y como los contratos entre agentes son los mismos que entre servicios, un equipo de backend los revisa con las herramientas de siempre.

## Dependencias tipadas: lo que el agente recibe sin inventarlo

Un agente necesita más que la pregunta: necesita saber con qué mes comparar, de dónde sacar las cifras, qué cliente es el que consulta. Si todo eso viaja dentro del texto, el modelo puede equivocarse al copiarlo o inventarlo. Pydantic AI propone otra vía: las **dependencias** (*dependencies*), objetos que el programa le entrega al agente en cada corrida, fuera del texto.

Se declaran en dos pasos. Primero, el tipo, en el constructor: `Agent(…, deps_type=Deps)`. Ese tipo solo sirve a las herramientas de tipado estático (no se usa al ejecutar). Segundo, el objeto, al correr: `agente.run_sync(pregunta, deps=Deps(…))`. Dentro de una herramienta, un validador o unas instrucciones dinámicas, el objeto llega como `ctx.deps`, donde `ctx` es el **contexto de la corrida** (`RunContext`), un parámetro que el framework inyecta y que no aparece en el esquema que ve el modelo.

```
@dataclass
class Deps:
    anterior: str                    # el mes con el que se compara
    fuente: ModuleType = he          # de dónde salen las cifras

@agente.tool
def leer_indicador(ctx: RunContext[Deps], mes: str) -> dict:
    """Tasa de resolución en el primer contacto (%) de un mes, con formato AAAA-MM."""
    return ctx.deps.fuente.leer_indicador(mes)
```

La herramienta recibe dos cosas con orígenes muy distintos. `mes` lo decide el modelo: aparece en el esquema, y el modelo lo llena. `ctx.deps.fuente` lo decide el programa: el modelo no sabe que existe. Esa frontera es la utilidad práctica de las dependencias: **lo que el agente no debe poder cambiar no viaja por donde él escribe**. Un identificador de cliente, una conexión a la base de datos o la clave de un servicio entran por `deps`, y no por el prompt.

> **Imagínalo así.** Piensa en un cajero con una bandeja. Lo que dice el cliente («quiero retirar cien») lo escucha y lo interpreta. Pero la llave de la caja fuerte, el número de la sucursal y el límite del día no los dice el cliente: están en la bandeja del cajero, puestos por el banco. Las dependencias son esa bandeja.

Hay un segundo beneficio, menos visible, y es la prueba. Como la fuente de datos entra por `deps`, en una prueba se le pasa otra: un objeto falso con cifras elegidas. El mismo agente corre sin tocar el código. Pydantic AI además permite reemplazar dependencias de golpe con `agente.override(deps=…)`, aunque el agente se invoque desde otra parte de la aplicación. Esto es lo que hace práctica la sección 4.

Las herramientas llevan su esquema de dos fuentes: la firma de la función (los nombres y tipos de los argumentos) y su descripción en el *docstring* (el texto entre comillas triples que se escribe justo debajo de la línea `def`). Se registran con `@agente.tool` cuando necesitan el contexto de la corrida y con `@agente.tool_plain` cuando no lo necesitan. Pydantic AI valida los argumentos que propone el modelo antes de llamar a la función; si no cuadran, le devuelve el error al modelo, igual que con la salida. Y una herramienta puede levantar `ModelRetry` con un mensaje escrito para el modelo («No hay datos de ese mes; usa AAAA-MM»): es la idea del capítulo 2 de «los errores son datos», con nombre de clase.

## Validadores: lo que el tipo no garantiza (la cifra correcta)

Ahora la parte que más se malinterpreta. El contrato obliga a que `variacion_pp` sea un número. **No obliga a que sea el número correcto.** Un modelo puede devolver `variacion_pp = -5.0` cuando las tasas son 72,0 y 66,0, y el objeto será válido: el tipo cumple, la cifra está mal. Es el mismo error que un formulario bien llenado pero con el monto equivocado.

Pydantic AI da un lugar para esa comprobación: el **validador de salida** (*output validator*, `@agente.output_validator`). Es una función que recibe el objeto ya validado por el tipo y, con el contexto de la corrida, comprueba lo que el tipo no puede. Si algo está mal, levanta `ModelRetry` con un mensaje, y el framework se lo devuelve al modelo para que lo corrija. El presupuesto de correcciones es corto por defecto (una) y se sube con `retries={"output": 2}`. Si se agota, la corrida termina con un error (`OutputRetriesExceeded`) y no con un dato dudoso.

```
@agente.output_validator
def cifras_correctas(ctx: RunContext[Deps], salida: ExplicacionIndicador) -> ExplicacionIndicador:
    antes = ctx.deps.fuente.leer_indicador(ctx.deps.anterior)["tasa"]
    ahora = ctx.deps.fuente.leer_indicador(salida.mes)["tasa"]
    if (salida.valor_anterior, salida.valor_actual) != (antes, ahora):
        raise ModelRetry(f"Las tasas reales son {antes} y {ahora}; corrígelas.")
    if salida.variacion_pp != round(ahora - antes, 1):
        raise ModelRetry(f"La variación es {round(ahora - antes, 1)} puntos, no {salida.variacion_pp}.")
    return salida
```

Aquí se cumple una regla del capítulo 3: **las cifras las calcula el código, nunca el modelo**. El validador no pide al modelo que se esfuerce más en restar; vuelve a leer las tasas de la fuente y compara. Si el modelo acierta, el validador no cambia nada. Si falla, el mensaje de corrección ya trae la respuesta («la variación es −6,0 puntos»), y el segundo intento sale bien.

*Diagrama: **Una corrida con corrección.** Cuatro participantes: el programa, el agente, el modelo y el código (herramientas y validador), con el tiempo hacia abajo. El programa llama al agente (①); el modelo pide las dos tasas (②) y el código las devuelve (③); el modelo entrega la salida con la variación mal restada, −5,0 (④); el validador la rechaza con un mensaje (⑤); el modelo corrige a −6,0 (⑥); el validador la acepta (⑦) y el programa recibe el objeto (⑧). A la derecha, las tres llamadas al modelo que costó. Es la misma corrida que reproduce la práctica de la sección 4.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-diagrama-2))

Hay algo que el validador de las cifras **tampoco** atrapa, y es el límite de este enfoque. Si el modelo dice que la causa fue «el chat atiende hasta las 22:00» y la variación es la correcta, todo pasa: el tipo es válido, las cifras cuadran y la causa es falsa. Ese es el distractor de la tarea 1 (un cambio real que no explica la caída). Detectarlo exige otra cosa: una regla que compare las causas con los datos por motivo, una evaluación con casos de prueba (capítulo 13) o una persona que lea el resultado. El contrato reduce los errores que se pueden escribir como regla; los demás siguen ahí.

*Diagrama: **Tres comprobaciones, tres tipos de error.** Cada columna es una barrera por la que pasa la salida del agente, con tres respuestas posibles de ejemplo en las filas. El tipo atrapa lo que no tiene la forma (la variación llega como la palabra «seis»). El validador atrapa lo que tiene forma pero no coincide con la fuente (−5,0 cuando son −6,0). Lo que pasa las dos, una causa equivocada que parece razonable, solo lo detectan una evaluación o una persona. Marca verde: pasa; roja: se detiene.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-diagrama-3))

Pruébalo con el laboratorio. Cambia lo que «responde el modelo» y mira en qué barrera se detiene cada respuesta, cuántas correcciones se gastan y qué pasa cuando la respuesta es falsa pero bien formada.

> **Laboratorio interactivo: Valida la salida: cambia lo que responde el modelo y mira qué rechaza el contrato y qué pasa sin ser cierto**
>
> Elige una respuesta del modelo para la tarea del indicador, o edita sus campos a mano. Mira por cuáles de las tres barreras pasa: el tipo, el validador de cifras y la lectura de una persona. Sube o baja el número de correcciones permitidas y activa «el modelo corrige cuando se le dice» para ver cuándo la corrida termina con un resultado y cuándo con un error. Prueba la causa del chat de las 22:00: es la respuesta que ninguna barrera de código detiene.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-lab-1

## Modelos de prueba (*TestModel*): probar un agente sin llamar a un modelo real

Probar un agente con un modelo real es lento, cuesta dinero y no es repetible: el mismo texto puede dar respuestas distintas. Pydantic AI incluye dos **modelos de prueba** (*test models*) que reemplazan al modelo real y no usan red ni claves:

- **`TestModel`**: no razona. Llama a todas las herramientas del agente con argumentos generados a partir de sus esquemas y devuelve un texto o una salida que cumple el tipo. Sirve para comprobar que el agente está bien armado (las herramientas aceptan lo que su esquema promete, el contrato se puede producir). Se le puede dar la salida exacta con `custom_output_args` o el texto con `custom_output_text`, y se le puede pedir que no llame herramientas con `call_tools=[]`.
- **`FunctionModel`**: es una función que escribes tú y que hace de modelo. Recibe los mensajes y la información del agente, y devuelve la respuesta que quieras: una llamada a una herramienta, un error, una salida mal formada. Sirve para ensayar los casos difíciles, como «el modelo se equivoca una vez y corrige».

*Diagrama: **El mismo agente con tres modelos.** En el centro, el agente de indicadores, que no cambia. Arriba, `TestModel`, que genera datos válidos sin pensar. En medio, `FunctionModel`, que sigue el guion que escribe el equipo. Abajo, el modelo real, al que se llega por la puerta de modelos con un alias. A la izquierda, el interruptor `ALLOW_MODEL_REQUESTS = False`, que hace fallar cualquier prueba que intente llamar a un modelo real por accidente. Con `agente.override(model=…)` se cambia de modelo sin tocar el código que invoca al agente.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-diagrama-4))

Dos detalles evitan sustos. Primero, **un modelo de prueba no prueba la calidad del razonamiento**: que `TestModel` acepte tu agente no dice que un modelo real vaya a explicar bien la caída. Esa pregunta se contesta con evaluaciones (capítulo 13 y [Evaluar](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html)). Segundo, el interruptor `models.ALLOW_MODEL_REQUESTS = False` conviene en toda suite de pruebas: si alguien olvida el modelo de prueba, la prueba falla en lugar de gastar dinero o de pegarle a un servicio real.

La práctica corre el agente de indicadores de punta a punta con ambos modelos, sin red. Necesitas Python 3.11 o superior (el curso se probó con 3.12) y el archivo `herramientas_empresa.py` del capítulo 2, guardado en la misma carpeta que los scripts. Es la práctica del capítulo con más archivos: cópialos tal cual.

### Práctica (en la terminal): Prueba el agente de indicadores con TestModel y FunctionModel, sin clave

Vas a crear un entorno virtual, instalar Pydantic AI y correr el mismo agente con modelos de prueba. No usa red ni claves, y no escribe nada fuera de la carpeta. Primero crea una carpeta de trabajo, entra en ella y guarda ahí `herramientas_empresa.py`. Después, el entorno:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
python -m pip install pydantic-ai-slim

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pydantic-ai-slim
```

Si PowerShell no deja activar el entorno, usa `.venv\Scripts\python` en lugar de `python` en los comandos siguientes. Guarda este archivo como `indicador.py`: es el agente, con su contrato, sus dependencias, sus herramientas y su validador.

```
# indicador.py: la tarea 1 con Pydantic AI (el contrato, las dependencias, las herramientas y el validador)
import os
os.environ.setdefault("PYDANTIC_AI_NO_BANNER", "1")         # sin el recuadro de bienvenida
os.environ.setdefault("PYDANTIC_AI_NO_VERSION_CHECK", "1")  # y sin buscar versiones nuevas

from dataclasses import dataclass
from types import ModuleType
from pydantic import BaseModel
from pydantic_ai import Agent, ModelRetry, RunContext

import herramientas_empresa as he                           # el archivo del capítulo 2

class ExplicacionIndicador(BaseModel):                      # el contrato de salida
    indicador: str
    mes: str
    valor_anterior: float
    valor_actual: float
    variacion_pp: float
    causas: list[str]
    evidencia: list[str]

@dataclass
class Deps:                                                 # lo que el agente recibe, no inventa
    anterior: str                                           # el mes con el que se compara
    fuente: ModuleType = he                                 # de dónde salen las cifras

agente = Agent(
    "test",                                                 # aquí iría el alias real de la puerta de modelos
    deps_type=Deps,
    output_type=ExplicacionIndicador,
    instructions="Explica por qué cambió la resolución en el primer contacto. Las cifras salen de las herramientas.",
    retries={"output": 2},                                  # cuántas correcciones se le permiten al modelo
)

@agente.tool
def leer_indicador(ctx: RunContext[Deps], mes: str) -> dict:
    """Tasa de resolución en el primer contacto (%) de un mes, con formato AAAA-MM."""
    try:
        return ctx.deps.fuente.leer_indicador(mes)
    except KeyError:                                        # el error vuelve al modelo como dato
        raise ModelRetry(f"No hay datos de «{mes}»; usa AAAA-MM, por ejemplo 2026-10.")

@agente.tool
def desglose_por_motivo(ctx: RunContext[Deps], mes: str) -> list:
    """La misma tasa separada por motivo, con formato AAAA-MM."""
    try:
        return ctx.deps.fuente.desglose_por_motivo(mes)
    except KeyError:
        raise ModelRetry(f"No hay datos de «{mes}»; usa AAAA-MM, por ejemplo 2026-10.")

@agente.tool
def cambios_del_mes(ctx: RunContext[Deps], mes: str) -> list:
    """Cambios registrados en el mes (productos, procesos, horarios), con formato AAAA-MM."""
    return ctx.deps.fuente.cambios_del_mes(mes)

@agente.output_validator
def cifras_correctas(ctx: RunContext[Deps], salida: ExplicacionIndicador) -> ExplicacionIndicador:
    """El tipo dice «número»; solo la fuente sabe cuál es el número correcto."""
    try:
        antes = ctx.deps.fuente.leer_indicador(ctx.deps.anterior)["tasa"]
        ahora = ctx.deps.fuente.leer_indicador(salida.mes)["tasa"]
    except KeyError:
        raise ModelRetry(f"No hay datos de «{salida.mes}»; usa AAAA-MM, por ejemplo 2026-11.")
    if (salida.valor_anterior, salida.valor_actual) != (antes, ahora):
        raise ModelRetry(f"Las tasas reales son {antes} y {ahora}; corrígelas.")
    if salida.variacion_pp != round(ahora - antes, 1):
        raise ModelRetry(f"La variación es {round(ahora - antes, 1)} puntos, no {salida.variacion_pp}.")
    return salida
```

Y este, `probar.py`, que corre el agente con cuatro modelos de prueba distintos:

```
# probar.py: el mismo agente con modelos de prueba, sin red y sin claves
from types import SimpleNamespace
from pydantic_ai import models
from pydantic_ai.messages import ModelMessage, ModelResponse, ToolCallPart
from pydantic_ai.models.function import AgentInfo, FunctionModel
from pydantic_ai.models.test import TestModel

from indicador import agente, Deps

models.ALLOW_MODEL_REQUESTS = False          # si algo intentara llamar a un modelo real, falla

CORRECTA = {"indicador": "resolución en el primer contacto", "mes": "2026-11",
            "valor_anterior": 72.0, "valor_actual": 66.0, "variacion_pp": -6.0,
            "causas": ["los contactos de facturación subieron 40 % y su tasa cayó de 70 a 50 %"],
            "evidencia": ["2026-11-01: nuevo formato de la factura"]}
PREGUNTA = "¿Por qué bajó la resolución en el primer contacto en noviembre?"

# 1. TestModel: no razona; genera datos que cumplen el tipo
print("— 1. TestModel con los valores que él inventa")
try:
    agente.run_sync(PREGUNTA, deps=Deps(anterior="2026-10"), model=TestModel(call_tools=[]))
except Exception as e:
    print("  rechazado:", type(e).__name__)

# 2. TestModel con una salida elegida por nosotros
for nombre, salida in [("variación mal restada", {**CORRECTA, "variacion_pp": -5.0}), ("salida correcta", CORRECTA)]:
    try:
        r = agente.run_sync(PREGUNTA, deps=Deps(anterior="2026-10"),
                            model=TestModel(call_tools=[], custom_output_args=salida))
        print(f"— 2. {nombre}: aceptada, variación {r.output.variacion_pp}")
    except Exception as e:
        print(f"— 2. {nombre}: rechazada ({type(e).__name__})")

# 3. FunctionModel: un modelo escrito por nosotros, que se equivoca y luego corrige
llamadas = []

def modelo_que_corrige(mensajes: list[ModelMessage], info: AgentInfo) -> ModelResponse:
    llamadas.append(len(llamadas) + 1)
    n = llamadas[-1]
    ultima = mensajes[-1].parts[0]
    print(f"  llamada {n} al modelo; lo último que recibe: {type(ultima).__name__}")
    if n == 1:                                           # pide las dos tasas
        return ModelResponse(parts=[ToolCallPart("leer_indicador", {"mes": "2026-10"}),
                                    ToolCallPart("leer_indicador", {"mes": "2026-11"})])
    if n == 2:                                           # entrega la salida con la resta mal hecha
        return ModelResponse(parts=[ToolCallPart(info.output_tools[0].name, {**CORRECTA, "variacion_pp": -5.0})])
    print("  el validador le dijo:", ultima.content)    # n == 3: llegó el reintento; corrige
    return ModelResponse(parts=[ToolCallPart(info.output_tools[0].name, CORRECTA)])

print("— 3. FunctionModel que se equivoca y corrige")
r = agente.run_sync(PREGUNTA, deps=Deps(anterior="2026-10"), model=FunctionModel(modelo_que_corrige))
print("  resultado:", r.output.variacion_pp, "| llamadas al modelo:", len(llamadas))

# 4. Otra fuente de datos: la misma salida correcta ya no cuadra
otra = SimpleNamespace(leer_indicador=lambda mes: {"tasa": 70.0 if mes == "2026-10" else 68.0})
print("— 4. Las mismas cifras con otra fuente de datos")
try:
    agente.run_sync(PREGUNTA, deps=Deps(anterior="2026-10", fuente=otra),
                    model=TestModel(call_tools=[], custom_output_args=CORRECTA))
except Exception as e:
    print("  rechazado:", type(e).__name__)
```

Córrelo desde la carpeta de trabajo:

```
# Windows
python -X utf8 probar.py

# macOS y Linux
python probar.py
```

1. Mira la sección 1: `TestModel` inventó valores que cumplen el tipo (ceros y textos como «a»), y el validador los rechazó hasta agotar las correcciones. Anota el nombre del error.
2. En la sección 2, la salida con −5,0 se rechaza y la de −6,0 se acepta. Cambia `-5.0` por `-6.0` y vuelve a correr: ¿qué pasa con la primera?
3. En la sección 3, cuenta las llamadas al modelo y lee el mensaje que el validador le devolvió. El `FunctionModel` es quien decidió equivocarse; el validador no sabe de él.
4. En la sección 4, la salida correcta se rechaza porque la fuente cambió. Abre `indicador.py` y localiza la línea que lo hace posible: el agente nunca habló con `herramientas_empresa` directamente.
5. Para ver el contrato que recibe el modelo, agrega al final de `probar.py` estas líneas y vuelve a correrlo: `import json` y `print(json.dumps(agente.output_json_schema(), ensure_ascii=False, indent=1))`.

**Qué observar:** el agente se probó cuatro veces sin un solo mensaje a un modelo real, y el validador atrapó la cifra mal restada aunque el tipo era correcto. En la sección 1, lo que falla no es el agente: es que `TestModel` no sabe leer. Un modelo de prueba comprueba el armado del agente, no la calidad del razonamiento.

## Ejecución durable con Temporal, DBOS o Restate

Un agente de la tarea 2 puede esperar horas a que Celia apruebe un cambio. Un agente que investiga puede tardar minutos y hacer decenas de llamadas. Si el proceso se cae en la mitad (por un despliegue, un reinicio o una falla de red), una corrida normal se pierde y se repite desde el principio: se vuelven a pagar los tokens y, peor, se vuelven a ejecutar las acciones que ya se habían hecho.

La **ejecución durable** (*durable execution*) resuelve eso con un **motor de ejecución** (*workflow engine*) que anota en un **diario** (*journal*) cada paso que da la corrida: cada llamada al modelo y cada herramienta. Si el proceso muere, otro lo retoma: los pasos ya hechos se **reproducen desde el diario** sin volver a ejecutarse, y la corrida sigue donde se quedó. Pydantic AI no trae su propio motor: se integra con motores existentes. Su documentación oficial lista diez motores. Temporal, DBOS, Prefect, Restate y AWS Lambda están mantenidos en conjunto por el equipo de Pydantic y el de cada proveedor; Hatchet, Absurd, pgtask, Azure Durable Task y Apache Airflow completan la lista (la tabla recoge tres de ellos; los demás siguen el mismo esquema).

*Diagrama: **Cómo se conecta Pydantic AI a un motor durable.** A la izquierda, el agente, que declara una capacidad de durabilidad. En el centro, el motor (Temporal, DBOS, Prefect o Restate), que ejecuta la corrida y escribe en su diario cada llamada al modelo y cada herramienta. Abajo, la secuencia de una caída: la corrida hace los pasos 1 y 2 (verdes), el proceso se cae durante el paso 3 (rojo) y otro proceso reproduce 1 y 2 desde el diario sin repetirlos, reintenta el 3 y sigue. A la derecha, lo que el motor no resuelve por sí solo: las herramientas con efecto en sistemas reales.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-diagrama-5))

| Motor | Cómo se conecta (según la documentación) | Dónde se guarda el diario |
|---|---|---|
| Temporal | capacidad `TemporalDurability`; la envoltura anterior, `TemporalAgent`, está obsoleta y se retirará en la versión 3 | el servidor de Temporal |
| DBOS | capacidad `DBOSDurability`; la envoltura `DBOSAgent` también está obsoleta | una base de datos (SQLite en el ejemplo; la documentación recomienda Postgres para producción) |
| Restate | clase `RestateAgent`, que viene en el paquete de Restate | el servidor de Restate, que va delante de la aplicación |

Las páginas de cada integración traen las mismas advertencias, y vale la pena conocerlas antes de elegir:

- **Solo es durable dentro del motor.** Una corrida es durable cuando `agent.run()` se ejecuta dentro de un flujo del motor; fuera de él es una corrida normal.
- **Lo que cruza al motor debe poder serializarse.** Las dependencias, los parámetros del modelo y los resultados se guardan en el diario. Eso exige que `deps` sea convertible a datos (una conexión abierta no lo es) y que su tamaño sea moderado (en Temporal, cerca de 2 MB por mensaje).
- **Los nombres identifican los pasos.** El `name` del agente y los identificadores de sus conjuntos de herramientas no deben cambiar con corridas en vuelo.
- **Las herramientas con efectos se pueden repetir.** Si el proceso se cae después de ejecutar una herramienta y antes de anotar su resultado, el motor la repite. La documentación de DBOS y de Restate lo dice con todas las letras: las acciones con efectos se hacen con una clave de idempotencia.

Esa última advertencia es el corazón de un tema que este capítulo solo nombra: **qué pasa cuando un efecto se repite**. Cómo se diseña una escritura que se pueda repetir sin duplicar, la diferencia entre una sesión que se guarda y un proceso que se retoma, y qué motor elegir son del capítulo 11. La operación confiable con Temporal en la empresa ficticia está en [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html).

### Práctica (en el navegador): Compara tres integraciones durables en la documentación de Pydantic AI

Vas a leer documentación pública, sin crear cuentas ni instalar nada. Abre la [página general de ejecución durable](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) y las de [Temporal](https://pydantic.dev/docs/ai/capabilities/durable_execution/temporal/), [DBOS](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/) y [Restate](https://pydantic.dev/docs/ai/capabilities/durable_execution/restate/).

1. En la página general, anota qué dice sobre la diferencia entre «durabilidad» y «guardar una conversación».
2. En cada una de las tres páginas, busca qué pasa con una herramienta que escribe en un sistema externo si la corrida se recupera. ¿Qué recomienda hacer?
3. Busca dónde se guarda el diario en cada motor y qué debe estar en marcha además de tu aplicación (un servidor, una base de datos).
4. Busca qué dice sobre esperar una aprobación humana durante horas.

**Qué observar:** los tres motores resuelven lo mismo (retomar donde se cayó) pero con piezas distintas, y los tres piden lo mismo al programador: que las acciones con efecto se puedan repetir sin duplicarse. Eso es la idempotencia, que el capítulo 11 desarrolla. Los nombres de clases pueden cambiar entre versiones; la fecha de corte de este capítulo es diciembre de 2026.

## Las dos tareas del curso escritas con Pydantic AI

Adrián Cuéllar, el desarrollador de backend del piloto, escribe las dos tareas en Python. Con Pydantic AI quedan así.

**Tarea 1: el agente de indicadores** (alias `enterprise-reasoning`). Celia pregunta por qué bajó la resolución en el primer contacto en noviembre. El agente usa tres herramientas de `herramientas_empresa.py`, entrega una `ExplicacionIndicador` y el validador comprueba las cifras. El código completo es el de `indicador.py` de la práctica. En producción, el modelo se declara contra la puerta de modelos, y no con una clave de proveedor:

```
# Ejemplo de referencia; necesita un modelo real (la puerta de modelos de la empresa ficticia)
from pydantic_ai.models.openai import OpenAIChatModel
from pydantic_ai.providers.litellm import LiteLLMProvider   # pip install "pydantic-ai-slim[openai]"

modelo = OpenAIChatModel(
    "enterprise-reasoning",                                  # el alias; el agente no conoce al proveedor
    provider=LiteLLMProvider(api_base="https://llm.empresa.ejemplo/v1",
                             api_key=clave_virtual_del_empleado),
)
agente = Agent(modelo, deps_type=Deps, output_type=ExplicacionIndicador, instructions=INSTRUCCIONES)
# ...y las tres herramientas, registradas con @agente.tool como en indicador.py
resultado = await agente.run("¿Por qué bajó la resolución en el primer contacto en noviembre?",
                             deps=Deps(anterior="2026-10"))
```

`LiteLLMProvider` habla con un proxy de LiteLLM por el protocolo compatible con OpenAI, sin necesitar el paquete `litellm`. La clave que recibe es la **clave virtual** que la puerta entrega por empleado, no una clave de proveedor ([puerta de modelos](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html)). Lo que se ejecutó en esta máquina es la parte sin modelo real: las herramientas, el contrato y el validador, con los modelos de prueba.

**Tarea 2: el agente de la página de ayuda** (alias `enterprise-code`). Revisa `ayuda/factura-nueva.html`, corrige sus tres defectos (pone `lang="es"`, escribe el texto alternativo de la imagen y quita el enlace roto a `formato-anterior.html`, sin inventar esa página), vuelve a revisar hasta cero hallazgos y **deja el cambio para aprobación de Celia**: no publica solo. Aquí Pydantic AI aporta una pieza que no necesitó la tarea 1, la **aprobación diferida** (*deferred tools*): una herramienta marcada con `requires_approval=True` no se ejecuta. La corrida termina entregando un objeto `DeferredToolRequests` con las llamadas que esperan, y el programa la reanuda cuando una persona decide.

```
agente = Agent("test", output_type=[InformeRevision, DeferredToolRequests], instructions=...)
agente.tool_plain(he.leer_archivo)        # las mismas funciones del archivo común
agente.tool_plain(he.revisar_html)
agente.tool_plain(he.escribir_archivo)

@agente.tool_plain(requires_approval=True)   # el agente no puede ejecutarla sin una persona
def publicar_pagina(ruta: str) -> str:
    """Publica la página corregida (simulado)."""
    return f"{ruta} publicada"

r = agente.run_sync("Revisa y corrige ayuda/factura-nueva.html")          # se detiene al pedir publicar
pedido = r.output.approvals[0]                                              # lo que espera aprobación
resultados = DeferredToolResults()
resultados.approvals[pedido.tool_call_id] = True                            # Celia aprobó
r = agente.run_sync(message_history=r.all_messages(), deferred_tool_results=resultados)
```

El cambio se corrige en la copia en memoria del sitio; lo que espera a Celia es el paso de publicar. La fábrica completa de sitios, con esta misma tarea de punta a punta, es de [Fábricas de software](https://aaramirez.github.io/fabricas-de-software/12-static-web-factory.html).

*Diagrama: **Aprobación diferida de la tarea 2.** El programa llama al agente (①); el modelo lee, revisa, corrige y vuelve a revisar con las herramientas libres (②); luego pide publicar (③). Como la herramienta exige aprobación, la corrida no la ejecuta: termina con una lista de pedidos pendientes (④) que el programa le muestra a Celia (⑤). Ella decide (⑥) y el programa reanuda con su decisión y el historial (⑦); solo entonces se ejecuta la publicación y el agente entrega el informe (⑧). A la derecha, el estado: entre ④ y ⑦ el agente no está corriendo; lo único que hay es el historial guardado.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-diagrama-6))

### Práctica (en la terminal): Corre la tarea 2 con aprobación humana y un modelo de guion

Vas a correr el agente de la página con un `FunctionModel` que sigue un guion fijo (leer, revisar, corregir, volver a revisar, pedir publicar, informar), sin red ni claves. Usa el mismo entorno virtual y el mismo `herramientas_empresa.py`. Guarda este archivo como `pagina.py`:

```
# pagina.py: la tarea 2 con Pydantic AI, con aprobación humana y sin modelo real
import os
os.environ.setdefault("PYDANTIC_AI_NO_BANNER", "1")
os.environ.setdefault("PYDANTIC_AI_NO_VERSION_CHECK", "1")
from pydantic import BaseModel
from pydantic_ai import Agent, DeferredToolRequests, DeferredToolResults
from pydantic_ai.messages import ModelMessage, ModelResponse, ToolCallPart, ToolReturnPart
from pydantic_ai.models.function import AgentInfo, FunctionModel

import herramientas_empresa as he

RUTA = "ayuda/factura-nueva.html"

class InformeRevision(BaseModel):
    hallazgos_iniciales: list[str]
    hallazgos_finales: list[str]
    estado: str                                  # «publicada» solo después de la aprobación

agente = Agent("test", output_type=[InformeRevision, DeferredToolRequests],
               instructions="Revisa la página, corrige los hallazgos, vuelve a revisar y pide aprobación para publicar.")
agente.tool_plain(he.leer_archivo)               # las mismas funciones del archivo común
agente.tool_plain(he.revisar_html)
agente.tool_plain(he.escribir_archivo)

@agente.tool_plain(requires_approval=True)       # el agente no puede ejecutarla sin una persona
def publicar_pagina(ruta: str) -> str:
    """Publica la página corregida (simulado)."""
    return f"{ruta} publicada"

def guion(mensajes: list[ModelMessage], info: AgentInfo) -> ModelResponse:
    """Modelo falso: sigue el guion leer, revisar, corregir, revisar, pedir publicar, informar."""
    paso = sum(isinstance(m, ModelResponse) for m in mensajes)
    if paso == 0:
        return ModelResponse(parts=[ToolCallPart("leer_archivo", {"ruta": RUTA})])
    if paso == 1:
        return ModelResponse(parts=[ToolCallPart("revisar_html", {"ruta": RUTA})])
    if paso == 2:
        corregido = (he.SITIO[RUTA].replace("<html>", '<html lang="es">')
                     .replace('<img src="factura-ejemplo.png">', '<img src="factura-ejemplo.png" alt="Ejemplo de factura nueva: el total a pagar aparece primero">')
                     .replace('<p><a href="formato-anterior.html">Compárala con el formato anterior</a></p>\n', ""))   # quita el enlace roto
        return ModelResponse(parts=[ToolCallPart("escribir_archivo", {"ruta": RUTA, "texto": corregido})])
    if paso == 3:
        return ModelResponse(parts=[ToolCallPart("revisar_html", {"ruta": RUTA})])
    if paso == 4:
        return ModelResponse(parts=[ToolCallPart("publicar_pagina", {"ruta": RUTA})])
    informe = {"hallazgos_iniciales": ["lang", "alt", "enlace roto"], "hallazgos_finales": [], "estado": "publicada"}
    return ModelResponse(parts=[ToolCallPart(info.output_tools[0].name, informe)])

if __name__ == "__main__":
    modelo = FunctionModel(guion)
    r = agente.run_sync("Revisa y corrige ayuda/factura-nueva.html", model=modelo)
    print("1) el agente se detuvo:", type(r.output).__name__)
    pedido = r.output.approvals[0]
    print("   pide aprobar:", pedido.tool_name, pedido.args)
    print("   hallazgos tras corregir:", he.revisar_html(RUTA))
    # aquí Celia revisa el cambio; si aprueba:
    resultados = DeferredToolResults()
    resultados.approvals[pedido.tool_call_id] = True
    r = agente.run_sync(message_history=r.all_messages(), deferred_tool_results=resultados, model=modelo)
    for m in r.all_messages():                   # qué le llegó al modelo de la herramienta que esperaba aprobación
        for parte in m.parts:
            if isinstance(parte, ToolReturnPart) and parte.tool_name == "publicar_pagina":
                print("   lo que recibió el modelo de publicar_pagina:", parte.content)
    print("2) tras la decisión de Celia:", r.output)
```

```
# Windows
python -X utf8 pagina.py

# macOS y Linux
python pagina.py
```

1. Anota qué imprime la línea «1)»: la corrida terminó, pero no con un `InformeRevision`. ¿Con qué tipo terminó y qué herramienta espera?
2. Cambia `resultados.approvals[pedido.tool_call_id] = True` por `ToolDenied("No autorizado")` (agrega `ToolDenied` a la importación de `pydantic_ai`) y vuelve a correr. Mira la línea «lo que recibió el modelo»: es el mensaje de la negativa. El guion no sabe qué hacer ante ella y declara el informe `publicada` de todos modos; un modelo real tendría que leer ese mensaje y desistir.
3. Comenta la línea `requires_approval=True` y vuelve a correr. El script falla en la línea de `approvals`: la corrida no se detuvo, terminó sola con el informe y la página quedó «publicada» sin que nadie la aprobara.

**Qué observar:** el límite «nunca publica solo» no depende de que el modelo se porte bien: está en el código, en un decorador. Mientras la corrida espera, no hay ningún proceso del agente en marcha; hay un historial de mensajes que se puede guardar y reanudar horas después. Guardar ese historial es fácil; garantizar que la publicación no se repita si la reanudación se ejecuta dos veces es idempotencia, y es del capítulo 11.

La tabla de equivalencias con el diccionario del capítulo 2 resume dónde vive cada pieza del bucle en Pydantic AI:

| Pieza común (capítulo 2) | En Pydantic AI |
|---|---|
| Modelo y proveedor | `Agent("proveedor:modelo")`, o un modelo con su proveedor (`OpenAIChatModel` con `LiteLLMProvider` para la puerta de la empresa) |
| Instrucciones y skills | `instructions=` (también `system_prompt=`), instrucciones dinámicas con `@agente.instructions`; skills como capacidad del harness |
| Herramienta con esquema | `@agente.tool` (con contexto) y `@agente.tool_plain`; el esquema sale de la firma y el *docstring* |
| El bucle | `agente.run()`, `run_sync()`, `run_stream()` y `iter()` (paso a paso); límites con `UsageLimits` |
| Estado, sesión y memoria | `deps` para lo que entra; `message_history=` y `ConversationStore` (con `conversation_id`) para la conversación; la memoria de largo plazo es una capacidad del harness |
| Ganchos y barreras | capacidades (`capabilities=`) y `Hooks`; `@agente.output_validator`; la aprobación con `requires_approval=True` |
| Trazas | OpenTelemetry (`Agent.instrument_all()`); Logfire es opcional y sirve cualquier otro destino compatible |
| Salida tipada | `output_type=` con una clase de Pydantic |

## Riesgos: exige buen diseño de contratos y no trae plataforma administrativa

Pydantic AI es un buen ejemplo de qué se gana y qué no al elegir un framework que pone el contrato en el centro. Estos son sus riesgos, en orden de importancia.

**Un contrato mal diseñado es una trampa.** El framework hace cumplir lo que escribes. Si `variacion_pp` es `float` y nadie escribió el validador, el sistema da por buena una cifra errada con total corrección de tipos. Si el contrato tiene veinte campos, el modelo pasa sus reintentos corrigiendo formas y no contenido. Diseñar contratos es trabajo de arquitectura: requiere saber qué datos son la fuente de verdad y qué reglas de negocio hay que codificar. Un equipo sin esa disciplina obtiene salidas bonitas y falsas.

**Puede ser demasiado para un agente conversacional sencillo.** Un asistente que responde preguntas frecuentes no necesita un contrato de siete campos. La barrera de entrada del framework (tipos, dependencias, validadores) paga cuando hay un sistema que consume la salida. Cuando solo hay una persona leyendo, estorba.

**No es una plataforma.** El framework resuelve el agente; no trae identidad por empleado, catálogo de agentes, permisos por herramienta, presupuesto por grupo ni un portal. Todo eso queda del lado de la empresa (capítulo 11, y [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html)). La plataforma de observabilidad de Pydantic, Logfire, es opcional y comercial; la instrumentación con OpenTelemetry funciona con cualquier destino compatible.

**Piezas jóvenes y versiones que cambian.** La línea 2.x es reciente y ya tiene envolturas obsoletas (`TemporalAgent`, `DBOSAgent`) que se retiran en la 3. El harness es versión 0.x y la documentación avisa que su API puede cambiar entre versiones menores. Se fija la versión y se lee el registro de cambios en cada actualización. Hay además piezas que no se pueden combinar: la documentación de ejecución durable advierte que algunas capacidades (por ejemplo las de navegador) no se pueden reproducir desde un diario.

**La durabilidad es una integración, no un regalo.** Elegir Temporal, DBOS o Restate es elegir también un servicio que operar. Que Pydantic AI «se integre» con ellos no ahorra esa decisión.

> **En la práctica.** Un equipo de backend que ya usa FastAPI y Pydantic para sus servicios encuentra en este framework casi lo que ya sabe: el agente es otra función con tipos, los validadores son pruebas de negocio escritas en código y las pruebas corren en la **integración continua** (*continuous integration*: el servicio que ejecuta las pruebas solo, con cada cambio) sin gastar un token. En cambio, un equipo sin experiencia en Python suele sentir las anotaciones de tipo como un ritual. La matriz del capítulo 12 le da a Pydantic AI una de las puntuaciones iniciales más altas del curso, y la lección de ese capítulo aplica aquí: son valoraciones de opinión, no mediciones, que la prueba de concepto del capítulo 13 debe reemplazar.

Para ver cómo se encadenan los contratos entre varios agentes y por qué una etapa que entrega «otra forma» rompe a la siguiente, usa el laboratorio.

> **Laboratorio interactivo: Cadena de contratos: sigue un requerimiento hasta el release y mira qué falla si una etapa entrega otra forma**
>
> Una cadena de cuatro etapas, cada una con su contrato de salida: requerimiento, diseño, cambio con sus pruebas y release. Elige una etapa y estropea su salida de una de cuatro maneras: falta un campo, el tipo es otro, el campo cambió de nombre o la forma es perfecta pero el dato es falso. Mira dónde se detiene la cadena, cuánto trabajo se pierde y qué defecto llega hasta el release sin que ningún contrato lo vea.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/07-pydantic-ai.html#07-lab-2

La idea que se lleva este capítulo cabe en una línea.

**El tipo garantiza la forma; la verificación contra la fuente garantiza la verdad.**

### Pruébate

- **¿Qué recibe el modelo cuando un agente de Pydantic AI tiene `output_type=ExplicacionIndicador`?**
  Respuesta: Un esquema JSON generado a partir de la clase, normalmente presentado como una herramienta especial de salida. Cuando el modelo la llama, Pydantic valida los argumentos y, si pasan, entrega un objeto de esa clase.
- **¿Qué diferencia hay entre `mes` y `ctx.deps.fuente` dentro de una herramienta?**
  Respuesta: `mes` lo decide el modelo y aparece en el esquema de la herramienta; `ctx.deps.fuente` lo decide el programa, llega por las dependencias y el modelo no lo ve ni lo puede cambiar.
- **Un modelo devuelve `variacion_pp = -5.0` cuando las tasas son 72,0 y 66,0. ¿Lo atrapa el tipo? ¿Qué lo atrapa?**
  Respuesta: El tipo no: `-5.0` es un número válido. Lo atrapa un validador de salida que vuelve a leer las tasas de la fuente y compara, levantando `ModelRetry` con un mensaje para el modelo.
- **¿Qué ocurre cuando un validador agota el presupuesto de correcciones?**
  Respuesta: La corrida termina con un error (`OutputRetriesExceeded`), no con un dato dudoso. El programa decide qué hacer: reintentar, escalar a una persona o fallar.
- **¿Qué prueba `TestModel` y qué no?**
  Respuesta: Prueba que el agente está bien armado: que las herramientas y el contrato aceptan datos generados desde sus esquemas. No prueba la calidad del razonamiento de un modelo real; para eso hacen falta evaluaciones.
- **¿Qué hace que una herramienta con `requires_approval=True` no pueda ejecutarse sola?**
  Respuesta: La corrida termina con un `DeferredToolRequests` en lugar de ejecutarla. El programa la reanuda con las decisiones de la persona; mientras tanto no hay ninguna corrida activa.
- **¿Por qué una corrida durable puede repetir una herramienta con efecto en un sistema real?**
  Respuesta: Si el proceso se cae después de ejecutarla y antes de anotar el resultado en el diario, el motor la vuelve a ejecutar al recuperar. Por eso las acciones con efecto necesitan una clave de idempotencia (capítulo 11).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es JSON Schema y qué restricciones permite expresar además del tipo de cada campo?
   Pista: busca «JSON Schema validation keywords».
2. ¿Por qué el código de un flujo de Temporal debe ser determinista, y qué pasa si no lo es cuando el motor reproduce el diario?
   Pista: busca «Temporal workflow determinism replay».
3. ¿Qué es la semántica de entrega «al menos una vez» (*at-least-once*) y cómo se diferencia de «exactamente una vez»?
4. ¿Qué son las anotaciones de tipo de Python y cómo las usan herramientas como `pyright` o `mypy` para detectar errores sin ejecutar el código?
   Pista: busca «Python type hints static type checking».
5. ¿Cómo se ejecuta una función normal (no `async`) dentro de un programa asíncrono sin bloquearlo?
   Pista: busca «asyncio run_in_executor».

### Para saber más

- [Pydantic AI: visión general](https://pydantic.dev/docs/ai/overview/) · documentación oficial, en inglés
- [Pydantic AI: salidas estructuradas](https://pydantic.dev/docs/ai/core-concepts/output/) · documentación, en inglés
- [Pydantic AI: probar agentes](https://pydantic.dev/docs/ai/guides/testing/) · documentación, en inglés
- [Pydantic AI: herramientas diferidas y aprobación](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/) · documentación, en inglés
- [Pydantic AI: ejecución durable](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) · documentación, en inglés
- [Pydantic AI Harness](https://pydantic.dev/docs/ai/harness/) · documentación, en inglés

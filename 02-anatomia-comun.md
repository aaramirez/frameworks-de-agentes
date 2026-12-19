---
titulo: "Lo que todos los frameworks tienen en común"
curso: "Frameworks de agentes"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lo que todos los frameworks tienen en común

*Detrás de nombres distintos, todos los frameworks de agentes repiten las mismas piezas: un modelo, unas instrucciones, herramientas con esquema, un bucle, un estado, ganchos para intervenir y trazas para ver qué pasó. Este capítulo las define una vez y deja un diccionario para traducir entre frameworks.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html.

## El modelo y el proveedor: por qué ningún agente debería conocer la clave original

Un agente empieza por un **modelo de lenguaje** (*LLM*, *large language model*): el servicio que recibe texto y devuelve texto, o la propuesta de usar una herramienta. Todos los frameworks lo reciben como un parámetro del agente, con un nombre que depende del producto (`model`, `llm`, `client`), y todos lo llaman a través de un **proveedor** (*provider*): la empresa que lo aloja, con su dirección de red, su formato de petición y su clave.

La pregunta de arquitectura no es qué modelo usar, sino **quién conoce la clave del proveedor**. Si cada agente guarda la clave, cada agente nuevo es una clave más que rotar, vigilar y perder. La empresa ficticia lo resolvió antes de elegir framework: pone una **puerta de modelos** (*model gateway*) delante de todos los proveedores. La puerta tiene una sola dirección, `https://llm.empresa.ejemplo/v1`, habla el formato de la **API** de OpenAI (*Application Programming Interface*, interfaz de programación: la forma en que un programa le pide algo a otro; casi todos los frameworks entienden ese formato) y ofrece tres **alias** (*aliases*), nombres estables que la empresa reasigna cuando cambia de modelo:

| Alias | Para qué se usa | Quién lo usa en este curso |
|---|---|---|
| `enterprise-fast` | Tareas simples, resúmenes, clasificación | Pruebas rápidas y agentes de atención |
| `enterprise-code` | Agentes que programan o editan | `agente-pagina-ayuda` |
| `enterprise-reasoning` | Análisis y razonamiento | `agente-indicadores` |

El agente no recibe la clave del proveedor: recibe una **clave virtual** de la puerta, que identifica a la persona o al servicio, lleva su presupuesto y se puede revocar al instante. Cuando el modelo de razonamiento cambia de proveedor, el código de los agentes no cambia, porque el alias es el mismo. Cómo se construye esa puerta (LiteLLM, claves virtuales, presupuestos) se cuenta en el curso [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html); aquí basta saber que **cualquier framework que acepte una dirección base y un nombre de modelo puede usarla**.

> **Imagínalo así.** Un empleado que paga con la tarjeta de la empresa no conoce el número de la cuenta del banco: usa una tarjeta propia, con tope, que el área de finanzas puede cancelar sin cambiar la cuenta. La puerta de modelos es esa tarjeta: el agente tiene su clave virtual, no la cuenta del proveedor.

*Diagrama: **El modelo llega por una puerta, no por una clave.** A la izquierda, tres agentes escritos con frameworks distintos. Todos llaman a la misma dirección con un alias. La puerta de modelos valida la clave virtual, aplica el presupuesto, registra el uso (los **tokens** de la llamada, es decir, la unidad de texto en que el modelo cuenta lo que lee y escribe y por la que se cobra, y su costo) y reenvía la petición al proveedor que hoy respalda ese alias. A la derecha, dos proveedores: cambiar uno por otro es un cambio en la puerta, no en los agentes.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-1))

El recorrido de una sola llamada, de ida y de vuelta, es un proceso con orden. La figura siguiente lo sigue con un agente, la puerta y un proveedor.

*Diagrama: **Una llamada al modelo por la puerta, paso a paso.** Tres participantes y el tiempo hacia abajo. El agente envía su petición con la clave virtual (①); la puerta valida la clave y el presupuesto (②), reenvía la petición al proveedor que hoy respalda el alias (③) y recibe el texto con los tokens usados (④); anota tokens y costo (⑤) y devuelve la respuesta al agente (⑥). A la derecha, las tres fases: entrada, modelo y salida.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-2))

Hay una consecuencia para la elección del framework: uno que **solo** funcione con su proveedor propio compite en desventaja, porque obliga a saltarse la puerta. Los ocho frameworks del curso aceptan varios proveedores, aunque con distinta paridad: las funciones más nuevas de un proveedor suelen llegar primero a su propio SDK (capítulo 10).

## Instrucciones de sistema (*system prompt*) y skills: identidad y procedimientos

Las **instrucciones de sistema** (*system prompt*) son el texto fijo que el agente recibe antes de cualquier pedido: quién es, para quién trabaja, qué tono usa, qué no hace. Cada framework las llama distinto: `system_prompt` en Strands y LangChain; `instructions` en el OpenAI Agents SDK, Microsoft Agent Framework, Pydantic AI (que también acepta `system_prompt`) y Mastra; `instruction` (en singular) en Google ADK (*Agent Development Kit*, kit de desarrollo de agentes); y en CrewAI se reparten en tres campos, `role`, `goal` y `backstory`.

Las del `agente-indicadores` caben en pocas líneas:

```
Eres el analista de indicadores del centro de atención de la empresa.
Responde en español, para una supervisora que no es técnica.
Nunca calcules porcentajes de cabeza: consulta las herramientas.
Explica el motivo del cambio con cifras de antes y después, y di qué descartaste.
Si una herramienta falla o no hay datos, dilo; no inventes cifras.
```

Fíjate en que la tercera línea es una **sugerencia**, no un control: un modelo puede ignorarla. Que las cifras las calcule el código es una regla que se cumple porque la herramienta devuelve el porcentaje ya calculado (el capítulo 3 trata esa división). Las instrucciones dicen cómo ser; los controles se escriben en el código.

Las instrucciones sirven para la identidad. Los **procedimientos** largos («cómo revisar una página de ayuda», «cómo conciliar una factura») no caben bien allí, porque ocupan espacio en cada llamada aunque la tarea sea otra. Para eso existen los **skills** (*skills*, habilidades): paquetes con un nombre, una descripción corta y las instrucciones completas, que el agente **carga a demanda** cuando el pedido las necesita. La descripción corta siempre está a la vista; el procedimiento entero solo se lee si hace falta. Varios frameworks ya los traen: Strands tiene un plugin `AgentSkills`, Deep Agents carga skills a demanda, y Microsoft Agent Framework y Google ADK incluyen módulos de skills en sus paquetes. Cómo se publican, versionan y aprueban los skills de toda la empresa es trabajo de la plataforma ([capítulo 9 del curso de plataforma](https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html)).

> **Imagínalo así.** Las instrucciones de sistema son el cargo de un empleado: «analista de indicadores, escribe para supervisores». Los skills son los manuales de procedimiento en el estante: el empleado conoce los títulos y abre el manual completo solo cuando la tarea lo pide.

## Herramientas (*tools*): la función, su descripción y su esquema

Una **herramienta** (*tool*) es una función de código que el agente puede pedir que se ejecute. El modelo nunca ve el código de la función: ve una **especificación** con tres partes. El **nombre** (`leer_indicador`), la **descripción** (el texto con que el modelo decide si la necesita) y el **esquema** (*schema*) de los argumentos, casi siempre un **JSON Schema** (*JSON Schema*, un formato estándar para describir la forma de unos datos: qué campos existen, de qué tipo y cuáles son obligatorios).

Los frameworks se diferencian en cómo construyen esa especificación. Casi todos la generan a partir de la función de Python: el **nombre** sale del nombre de la función, la **descripción** del texto entre comillas triples que la abre (*docstring*) y el **esquema** de las anotaciones de tipo de los parámetros. Por eso escribir bien el docstring no es documentación para humanos: es lo que el modelo lee para elegir.

*Diagrama: **Una función, tres partes, una especificación.** A la izquierda, la función de Python tal como la escribe un desarrollador. Las flechas muestran de dónde saca el framework cada parte: el nombre del nombre, la descripción del docstring, el esquema de las anotaciones de tipo. A la derecha, la especificación que ve el modelo; el código nunca viaja. Abajo, el camino de regreso: el modelo escribe una llamada con argumentos, el framework los valida contra el esquema y recién entonces ejecuta la función.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-3))

La empresa ficticia tiene seis herramientas simuladas para sus dos tareas: tres leen el indicador del centro de atención y tres leen, revisan y escriben una página de ayuda. Viven en un solo archivo, `herramientas_empresa.py`, **sin red y sin disco**: los datos y el «sitio» son diccionarios en memoria. Es el archivo común del curso: desde el capítulo 5, cada práctica lo guarda junto a su script («el archivo del capítulo 2») y envuelve **estas mismas funciones** como herramientas de su framework. Así los frameworks se comparan con las mismas herramientas y los mismos datos.

Este es el archivo completo. Guárdalo con ese nombre exacto, en una carpeta de trabajo nueva:

```
"""Herramientas simuladas de la empresa ficticia (curso «Frameworks de agentes», capítulo 2).

Todo vive en memoria: nada se conecta a un sistema real ni escribe en el disco.
Cada framework del curso envuelve estas mismas funciones como herramientas.
"""

# Tarea 1: el indicador de resolución en el primer contacto del centro de atención.
CONTACTOS = {  # mes -> motivo -> (contactos, resueltos en el primer contacto)
    "2026-10": {"facturacion": (10000, 7000), "otros": (30000, 21800)},
    "2026-11": {"facturacion": (14000, 7000), "otros": (28000, 20720)},
}
CAMBIOS = {
    "2026-10": ["2026-10-20: nueva versión de la app de clientes"],
    "2026-11": [
        "2026-11-01: nuevo formato de la factura",
        "2026-11-15: el chat atiende hasta las 22:00",
    ],
}

def _tasa(resueltos, contactos):
    return round(100 * resueltos / contactos, 1)

def leer_indicador(mes: str) -> dict:
    """Tasa de resolución en el primer contacto (%) de un mes, con sus totales."""
    contactos = sum(c for c, _ in CONTACTOS[mes].values())
    resueltos = sum(r for _, r in CONTACTOS[mes].values())
    return {"mes": mes, "contactos": contactos, "resueltos": resueltos,
            "tasa": _tasa(resueltos, contactos)}

def desglose_por_motivo(mes: str) -> list:
    """La misma tasa, separada por motivo de contacto."""
    return [{"motivo": m, "contactos": c, "resueltos": r, "tasa": _tasa(r, c)}
            for m, (c, r) in CONTACTOS[mes].items()]

def cambios_del_mes(mes: str) -> list:
    """Cambios registrados en el mes (productos, procesos, horarios)."""
    return CAMBIOS.get(mes, [])

# Tarea 2: la página de ayuda sobre la factura nueva, con tres defectos.
SITIO = {
    "ayuda/factura-nueva.html": (
        "<!DOCTYPE html>\n<html>\n<head><meta charset=\"utf-8\">"
        "<title>Tu factura nueva</title></head>\n<body>\n"
        "<h1>Tu factura nueva</h1>\n"
        "<img src=\"factura-ejemplo.png\">\n"
        "<p>Desde noviembre la factura muestra primero el total a pagar.</p>\n"
        "<p><a href=\"formato-anterior.html\">Compárala con el formato anterior</a></p>\n"
        "</body>\n</html>\n"
    ),
    "ayuda/factura-ejemplo.png": "(imagen)",
    "ayuda/index.html": "<!DOCTYPE html>\n<html lang=\"es\"><body><h1>Ayuda</h1></body></html>\n",
}

def leer_archivo(ruta: str) -> str:
    """Devuelve el texto de un archivo del sitio de ayuda."""
    return SITIO[ruta]

def revisar_html(ruta: str) -> list:
    """Hallazgos de una revisión simple: idioma, texto alternativo y enlaces rotos."""
    import re
    html, hallazgos = SITIO[ruta], []
    if not re.search(r"<html[^>]*\blang=", html):
        hallazgos.append("falta el atributo lang en <html>")
    for img in re.findall(r"<img\b[^>]*>", html):
        if "alt=" not in img:
            hallazgos.append(f"imagen sin texto alternativo: {img}")
    carpeta = ruta.rsplit("/", 1)[0]
    for destino in re.findall(r"href=\"([^\"#:]+)\"", html):
        if f"{carpeta}/{destino}" not in SITIO:
            hallazgos.append(f"enlace roto: {destino}")
    return hallazgos

def escribir_archivo(ruta: str, texto: str) -> str:
    """Guarda el texto en la copia en memoria del sitio (nunca en el disco)."""
    SITIO[ruta] = texto
    return f"guardado {ruta} ({len(texto)} caracteres)"

if __name__ == "__main__":
    print(leer_indicador("2026-10"), leer_indicador("2026-11"))
    print(desglose_por_motivo("2026-11"))
    print(cambios_del_mes("2026-11"))
    print(revisar_html("ayuda/factura-nueva.html"))
```

Mira cómo está escrito, porque cada decisión se repite en los frameworks. Las funciones de la tarea 1 **calculan** la tasa con `_tasa`: el modelo nunca divide. Las de la tarea 2 devuelven **hallazgos** como una lista de textos, fáciles de leer para un modelo y fáciles de comparar con una lista vacía. `escribir_archivo` es la única que cambia algo, y lo cambia solo en la copia en memoria. Y un mes que no existe, como `"2026-12"`, produce un error de Python: lo que hace cada framework con ese error es parte de lo que se compara.

### Práctica (en la terminal): Ejecuta las herramientas de la empresa ficticia

Vas a guardar el archivo anterior y correrlo. No necesita instalar nada más que Python 3 (el curso se probó con Python 3.12) y no se conecta a ninguna red. Crea una carpeta de trabajo, guarda allí `herramientas_empresa.py` y ejecútalo desde esa carpeta:

```
# Windows
python herramientas_empresa.py

# macOS y Linux
python3 herramientas_empresa.py
```

Si en Windows ves signos raros en lugar de las tildes, vuelve a correrlo con `python -X utf8 herramientas_empresa.py`. Después, abre un intérprete (`python` o `python3`) en la misma carpeta y prueba las funciones una por una:

```
import herramientas_empresa as he
he.leer_indicador("2026-11")
he.desglose_por_motivo("2026-10")
he.cambios_del_mes("2026-12")
he.leer_indicador("2026-12")
```

1. Compara la salida con la tabla del capítulo 1: las tasas son 72,0 y 66,0, el desglose de noviembre da 50,0 para facturación y 74,0 para el resto, hay dos cambios en noviembre y tres hallazgos en la página.
2. `cambios_del_mes("2026-12")` devuelve una lista vacía y `leer_indicador("2026-12")` lanza un `KeyError`. Anota la diferencia: una función devuelve «no hay nada» y otra falla.
3. Llama a `he.escribir_archivo("ayuda/prueba.html", "<p>hola</p>")` y luego a `he.leer_archivo("ayuda/prueba.html")`. Cierra el intérprete y vuelve a abrirlo: ¿sigue ahí el archivo?

**Qué observar:** las cifras salen de funciones, no de un modelo. El archivo guardado desaparece al cerrar el intérprete porque «el sitio» es un diccionario en memoria. Y el `KeyError` del paso 2 es justo el tipo de falla que un agente tiene que recibir como dato y no como un choque (la sección del bucle, más abajo).

Ahora mira lo que un framework hace por ti con cada una. Esta segunda práctica construye, solo con la biblioteca estándar de Python, la especificación que vería el modelo.

### Práctica (en la terminal): Construye la especificación de una herramienta a partir de su función

Guarda este script como `esquema.py` en la misma carpeta que `herramientas_empresa.py`. Usa `inspect`, que lee la firma y el docstring de una función, y no instala nada:

```
# esquema.py: lo que ve el modelo de una herramienta, construido solo con la biblioteca estándar
import inspect
import json
import sys

import herramientas_empresa as he

sys.stdout.reconfigure(encoding="utf-8")  # que Windows muestre bien las tildes

TIPOS = {str: "string", int: "integer", float: "number", bool: "boolean"}

def especificacion(funcion):
    """Nombre + descripción + esquema JSON de los argumentos, a partir de la firma de la función."""
    parametros = inspect.signature(funcion).parameters
    return {
        "name": funcion.__name__,
        "description": inspect.getdoc(funcion),
        "input_schema": {
            "type": "object",
            "properties": {n: {"type": TIPOS.get(p.annotation, "string")} for n, p in parametros.items()},
            "required": list(parametros),
        },
    }

for f in (he.leer_indicador, he.desglose_por_motivo, he.cambios_del_mes,
          he.leer_archivo, he.revisar_html, he.escribir_archivo):
    print(json.dumps(especificacion(f), ensure_ascii=False))
```

Córrelo:

```
# Windows
python esquema.py

# macOS y Linux
python3 esquema.py
```

1. Busca `leer_indicador` en la salida. Identifica de dónde salió el `name`, el `description` y el `input_schema`.
2. Cambia el docstring de `leer_indicador` en `herramientas_empresa.py` por «Hace cosas con meses» y vuelve a correr `esquema.py`. ¿Qué entendería un modelo que solo lee la descripción?
3. Mira `escribir_archivo`: tiene dos parámetros y los dos son obligatorios (`required`).
4. Restaura el docstring original.

**Qué observar:** el modelo nunca recibe el código: recibe esta especificación. Un docstring vago es una herramienta que el modelo usará mal o no usará nunca. Los frameworks reales hacen lo mismo, con esquemas más completos (tipos anidados, valores permitidos, descripciones por parámetro); el formato de salida de aquí se parece al de la API de Anthropic y otros proveedores lo escriben con otros nombres de campo.

Tres reglas de las herramientas se repiten en todos los frameworks. **Una herramienta, una cosa**: `leer_indicador` y `desglose_por_motivo` son dos funciones porque el modelo elige mejor entre pocas herramientas claras que con una que hace de todo. **Los errores son datos**: si la herramienta falla, el framework captura la excepción y se la devuelve al modelo como resultado para que corrija. **Lo que cambia algo afuera se distingue de lo que solo lee**: `escribir_archivo` merece un control (la sección de ganchos) que `leer_indicador` no necesita. En el curso [Cómo construir un arnés](https://aaramirez.github.io/arneses/03-herramientas.html) está el contrato completo de una herramienta; y la forma estándar de publicar herramientas para cualquier agente, MCP, se ve en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/10-mcp.html). En la empresa ficticia, las herramientas de producción llegan por la puerta MCP (`https://mcp.empresa.ejemplo/mcp`), con permisos por grupo; las de este archivo son sus simulacros.

## El bucle del agente (*agent loop*) en un diagrama: pensar, llamar, observar, repetir

Con modelo, instrucciones y herramientas, falta quien las conecte: el **bucle del agente** (*agent loop*). Es el mismo en todos los frameworks, aunque algunos lo escondan dentro de una sola llamada como `run` o `invoke`:

1. **Pensar.** El framework arma lo que ve el modelo (instrucciones, definiciones de herramientas, historia) y lo llama.
2. **Llamar.** Si el modelo responde con una o varias **llamadas a herramienta**, el framework las valida y las ejecuta.
3. **Observar.** Los resultados (o los errores) se agregan a la historia como observaciones.
4. **Repetir.** Se vuelve al paso 1, hasta que el modelo responde sin pedir herramientas o un límite (turnos, tiempo, dinero) lo detiene.

Un detalle explica por qué los frameworks se parecen tanto: **el modelo no recuerda nada entre turnos**. Cada vuelta del bucle reenvía la historia completa, y la historia crece. Por eso el costo de un agente crece más rápido que el número de herramientas que usa. Cómo se escribe el bucle línea por línea, con sus estados y sus condiciones de parada, está en el curso [Cómo construir un arnés](https://aaramirez.github.io/arneses/02-el-bucle.html); aquí interesa reconocerlo.

*Diagrama: **El bucle del agente con las llamadas reales de la tarea 1.** Tres participantes: el agente (el bucle), el modelo y las herramientas. El pedido de Celia entra; en el primer turno el modelo pide dos veces `leer_indicador`, una por mes; en el segundo pide el desglose por motivo de cada mes; en el tercero, los cambios de noviembre; en el cuarto responde sin pedir herramientas y el bucle termina. Cada flecha de regreso lleva resultados reales, calculados por las funciones del archivo común.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-4))

Recorre el bucle paso a paso. El «modelo» es un guion fijo, pero las herramientas devuelven los resultados reales del archivo común. Quita una herramienta y mira qué hace el agente cuando le falta lo que necesita.

> **Laboratorio interactivo: Bucle simulado: elige la pregunta y las herramientas disponibles y sigue al agente paso a paso**
>
> Elige una pregunta y activa o desactiva herramientas. Avanza con «Siguiente» y mira cada llamada, cada resultado y la conversación que crece. Prueba la pregunta de Celia sin `desglose_por_motivo` o sin `cambios_del_mes` y compara qué responde el agente.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-lab-1

La práctica siguiente lleva el mismo bucle a Python, con las funciones reales.

### Práctica (en la terminal): Corre un bucle de agente simulado que llama a las herramientas reales

Vas a escribir un bucle de unas cincuenta líneas con un «modelo» que sigue un guion, y que ejecuta las funciones de `herramientas_empresa.py`. No usa red ni claves. Guarda este script como `bucle_empresa.py` junto al archivo común:

```
# bucle_empresa.py: un bucle de agente con un modelo simulado que llama a las funciones reales
import json
import sys

import herramientas_empresa as he

sys.stdout.reconfigure(encoding="utf-8")  # que Windows muestre bien las tildes

HERRAMIENTAS = {f.__name__: f for f in (
    he.leer_indicador, he.desglose_por_motivo, he.cambios_del_mes,
    he.leer_archivo, he.revisar_html, he.escribir_archivo)}

def llamada(id_, herramienta, **argumentos):
    return {"tipo": "llamada", "id": id_, "herramienta": herramienta, "argumentos": argumentos}

# El guion hace de modelo: lo que «respondería» en cada turno.
GUION = [
    [llamada("t1", "leer_indicador", mes="2026-10"), llamada("t2", "leer_indicador", mes="2026-11")],
    [llamada("t3", "desglose_por_motivo", mes="2026-10"), llamada("t4", "desglose_por_motivo", mes="2026-11")],
    [llamada("t5", "cambios_del_mes", mes="2026-11")],
    "La tasa bajó 6 puntos (72,0 % a 66,0 %). Facturación pasó de 10.000 a 14.000 contactos y "
    "su tasa cayó de 70,0 % a 50,0 % tras el nuevo formato de la factura del 1 de noviembre. "
    "El resto mejoró (72,7 % a 74,0 %). El cambio del chat no explica la caída.",
]

def modelo(mensajes):
    """Devuelve la respuesta del turno: una lista de llamadas o el texto final."""
    turno = sum(1 for m in mensajes if m["rol"] == "asistente")
    return GUION[turno]

def ejecutar(ll):
    try:
        salida = HERRAMIENTAS[ll["herramienta"]](**ll["argumentos"])
        return {"tipo": "resultado", "id": ll["id"], "contenido": salida, "esError": False}
    except Exception as e:  # el error no tumba al agente: vuelve como dato
        return {"tipo": "resultado", "id": ll["id"], "contenido": f"{type(e).__name__}: {e}", "esError": True}

def correr(pregunta, max_turnos=6):
    mensajes = [{"rol": "usuario", "contenido": pregunta}]
    for turno in range(1, max_turnos + 1):
        respuesta = modelo(mensajes)
        mensajes.append({"rol": "asistente", "contenido": respuesta})
        if isinstance(respuesta, str):
            print(f"turno {turno} · respuesta final")
            return respuesta
        for ll in respuesta:
            print(f"turno {turno} · llamada {ll['id']}: {ll['herramienta']}({json.dumps(ll['argumentos'])})")
        resultados = [ejecutar(ll) for ll in respuesta]
        for r in resultados:
            print(f"          resultado {r['id']} · esError={r['esError']} · {json.dumps(r['contenido'], ensure_ascii=False)}")
        mensajes.append({"rol": "usuario", "contenido": resultados})
    return f"CORTADO por el arnés: más de {max_turnos} turnos"

print(correr("¿Por qué bajó la resolución en el primer contacto en noviembre?"))
```

Córrelo:

```
# Windows
python bucle_empresa.py

# macOS y Linux
python3 bucle_empresa.py
```

1. Verifica los cuatro turnos: dos llamadas a `leer_indicador`, dos a `desglose_por_motivo`, una a `cambios_del_mes` y la respuesta final. Los resultados vuelven con el mismo `id` de la llamada que responden.
2. Cambia `mes="2026-11"` por `mes="2026-12"` en la primera llamada (`t2`) y vuelve a correrlo. ¿Qué devuelve `ejecutar`? La función falla con un `KeyError`, pero el bucle no se cae: el error vuelve con `esError=True`. Un modelo real leería ese resultado y corregiría el mes; este guion, no.
3. Cambia la última línea del script para que diga `print(correr("¿Por qué bajó la resolución en el primer contacto en noviembre?", max_turnos=2))`. ¿Qué devuelve el bucle y por qué la respuesta final nunca llega?
4. Agrega una tercera llamada al primer turno (la primera lista de `GUION`) con `llamada("t6", "revisar_html", ruta="ayuda/factura-nueva.html")` y mira cómo cada resultado vuelve con su `id`.

**Qué observar:** el bucle completo cabe en una pantalla y no tiene inteligencia: la inteligencia está en el modelo (aquí, un guion) y el bucle solo aplica reglas fijas. El límite de turnos lo pone el código, no el modelo. Y todos los frameworks de este curso hacen esto por dentro, con más piezas alrededor.

## Estado, sesión y memoria: tres cosas que no son lo mismo

La palabra «memoria» se usa para tres cosas muy distintas, y confundirlas es la fuente de muchos errores de diseño. Lo claro está en preguntar **cuánto dura** cada una.

- **Estado** (*state*): lo que el agente lleva **dentro de una ejecución**: la lista de mensajes de esta corrida, los resultados de las herramientas, un contador, un dato que una herramienta dejó para la siguiente. Nace con la ejecución y muere con ella.
- **Sesión** (*session*): lo que se guarda de **una conversación** para continuarla después: el historial de mensajes y algunos datos. Si Celia pregunta «¿y en diciembre?» al día siguiente, la sesión permite que el agente sepa que hablaban de la resolución en el primer contacto.
- **Memoria** (*memory*, de largo plazo): lo que se recuerda **entre conversaciones distintas**: «Celia prefiere las variaciones en puntos porcentuales», «Celia pide siempre la tabla separada por motivo». Se escribe a propósito y se consulta cuando hace falta.

> **Imagínalo así.** El estado es la hoja de borrador que usas mientras resuelves un problema: se tira al terminar. La sesión es el cuaderno de una reunión: lo abres de nuevo la semana siguiente para seguir donde quedaron. La memoria es lo que sabes de tu cliente después de años de atenderlo, sin abrir ningún cuaderno.

*Diagrama: **Tres cosas que se llaman «memoria», ordenadas por cuánto duran.** Una línea de tiempo con tres bandas. El estado vive en una sola ejecución (la hoja de borrador). La sesión cruza varias ejecuciones de la misma conversación (el cuaderno de la reunión). La memoria de largo plazo cruza conversaciones, y a veces personas (el conocimiento del cliente). Cada banda dice qué guarda, quién la escribe y un ejemplo de la empresa ficticia.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-5))

Cada framework tiene su propio nombre para cada nivel (el diccionario del final de este capítulo los junta), pero la forma es la misma: un objeto que guarda el historial, un identificador de conversación para recuperarlo y un lugar de almacenamiento que puede ser memoria, un archivo, una base de datos o un servicio. Dos advertencias le sirven a cualquier decisión.

La primera: **una sesión que se guarda no es lo mismo que un proceso que se puede reanudar sin repetir efectos.** La sesión recuerda lo que se dijo; no sabe si la herramienta que escribe en un sistema ya se ejecutó. Garantizar eso es tema del capítulo 11.

La segunda: **más historia no es mejor.** Cada mensaje guardado cuesta tokens en cada turno futuro. Por eso los frameworks traen estrategias para **resumir** o recortar la historia cuando crece. Cómo se compacta un contexto sin perder lo importante, y cómo se diseña la memoria, está en [Cómo construir un arnés (estado y eventos)](https://aaramirez.github.io/arneses/06-estado-y-eventos.html) y [(memoria y habilidades)](https://aaramirez.github.io/arneses/14-memoria-y-habilidades.html).

## Ganchos (*hooks*), middleware y barreras (*guardrails*): dónde se interviene

Un agente que solo se puede configurar con instrucciones es un agente que solo se puede pedir por favor. Para **intervenir** con código hay tres mecanismos que se parecen y se nombran distinto:

- **Ganchos** (*hooks*) o **callbacks**: funciones que el framework llama en momentos fijos (antes de llamar al modelo, después de una herramienta) y que pueden mirar, modificar o frenar lo que pasa.
- **Middleware** (*middleware*, capa intermedia): una función que **envuelve** una llamada (al agente, al modelo o a una herramienta) y decide si la deja pasar, la cambia o la reemplaza, como los filtros de un servidor web.
- **Barreras** (*guardrails*): controles de entrada y de salida que revisan lo que entra al agente (un pedido malicioso) y lo que sale (datos que no deben salir) y pueden detener la ejecución.

Son tres formas de lo mismo: **un punto del bucle donde el código manda**. La figura los ubica.

*Diagrama: **Dónde se interviene en el bucle.** El bucle, de izquierda a derecha, con sus pasos (entrada, llamada al modelo, decisión de herramienta, ejecución, salida). Arriba, seis puntos de intervención numerados: entrada, antes del modelo, después del modelo, antes de la herramienta, después de la herramienta y salida. Abajo, ejemplos de la empresa ficticia en cada punto: una barrera de entrada que rechaza instrucciones ocultas, un límite de llamadas, un permiso que exige aprobación de Celia antes de `escribir_archivo`, y una barrera de salida que impide mostrar datos de un cliente.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-6))

Hay una regla que los frameworks no imponen y la empresa sí: **lo que importa no se deja al modelo.** Una instrucción como «no escribas fuera de `ayuda/`» es una sugerencia; el gancho que **rechaza** una escritura fuera de esa carpeta es un control. Si se puede romper con palabras, es una instrucción; si se rompe solo cambiando el código, es un control. El capítulo 3 traza la frontera entre ambos (fórmulas, autorizaciones, montos y escrituras) y el curso [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/18-seguridad.html) trata a fondo la inyección de instrucciones.

Un ejemplo de cada punto, en la tarea 2:

| Punto | Qué hace aquí | Mecanismo típico |
|---|---|---|
| Antes de la herramienta | Si `escribir_archivo` apunta fuera de `ayuda/`, rechaza la llamada y devuelve el motivo | Gancho o middleware de herramienta |
| Antes de la herramienta | Si es `escribir_archivo`, pausa y pide aprobación a Celia | Gancho con interrupción o aprobación humana |
| Después del modelo | Cuenta las llamadas y corta si supera el límite | Gancho o middleware de modelo |
| Entrada | Revisa que el pedido no traiga instrucciones ocultas | Barrera de entrada |
| Salida | Impide que la respuesta incluya datos personales de un cliente | Barrera de salida |

Los nombres cambian bastante entre frameworks (hay ganchos por evento, middleware en capas, retrollamadas por componente y procesadores), y por eso el diccionario del final de este capítulo los junta. Para sentir un gancho sin instalar nada, en la práctica del bucle de la sección anterior puedes agregar, justo antes de `ejecutar`, un `if` que rechace una escritura fuera de `ayuda/`: es un gancho de «antes de la herramienta», escrito a mano.

## Trazas (*tracing*) y OpenTelemetry: ver qué hizo el agente

Un agente que corrió y dio una respuesta incorrecta es difícil de explicar: ¿qué herramientas llamó?, ¿con qué argumentos?, ¿cuántos tokens gastó?, ¿cuánto tardó cada paso? La **traza** (*trace*) es el registro estructurado de una ejecución: un árbol de **tramos** (*spans*), donde cada tramo es un paso con inicio, duración, atributos y un resultado. Una traza de la tarea 1 tiene un tramo raíz para toda la ejecución, tramos hijos para cada llamada al modelo y para cada herramienta, y en cada uno los datos que importan: el alias del modelo, los tokens de entrada y de salida, el nombre de la herramienta, los argumentos, el error si lo hubo.

*Diagrama: **La traza de la tarea 1 como árbol de tramos.** El tramo raíz, `invoke_agent agente-indicadores`, cubre toda la ejecución. Debajo, cuatro turnos: cada uno tiene un tramo de llamada al modelo y uno o dos tramos de herramienta. A la derecha, una barra de tiempo por tramo (las herramientas simuladas son casi instantáneas; el modelo, no) y los atributos que guarda cada uno. Con esto, Matías Ochoa calcula el costo de la ejecución y Rubén Aldana reconstruye por qué el agente respondió lo que respondió.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-diagrama-7))

El estándar abierto para estos datos es **OpenTelemetry** (*OpenTelemetry*, abreviado OTel): un conjunto de especificaciones, bibliotecas y formatos para producir y enviar trazas, métricas y registros que cualquier herramienta de observabilidad entiende. Para la IA generativa, la comunidad de OpenTelemetry mantiene **convenciones semánticas** (*semantic conventions*): nombres comunes para las operaciones (por ejemplo, invocar a un agente, ejecutar una herramienta) y para los atributos (modelo, tokens, nombre de la herramienta). Esas convenciones, en el momento de escribir este capítulo, están marcadas con estado «en desarrollo» (*development*): los nombres pueden cambiar. Los frameworks que las siguen lo dicen, y vale la pena fijar la versión.

Por qué importa para la empresa ficticia: Matías mira el **costo por éxito**, que sale de los tokens de cada tramo (capítulo 13); Irene Castaño necesita saber qué herramienta tocó qué sistema, y para quién; y cuando Celia pregunte por qué el agente dio esa respuesta, Rubén tiene que poder reconstruir la decisión. Es la tarea T15 de la prueba de concepto. Un agente sin trazas es una caja negra; con ellas, se vuelve auditable.

Casi todos los frameworks del curso emiten trazas, con nombres propios: Strands usa OpenTelemetry, Microsoft Agent Framework trae funciones para activarlo, Google ADK tiene su paquete de telemetría y Pydantic AI se instrumenta con OpenTelemetry (su plataforma Logfire está construida sobre él). El OpenAI Agents SDK trae su propio sistema de trazas, con un destino por defecto, y permite desactivarlo o enviar los tramos a otros procesadores. LangChain y LangGraph se observan con LangSmith, el servicio comercial de LangChain. Las convenciones están publicadas en el [repositorio de convenciones semánticas de IA generativa](https://github.com/open-telemetry/semantic-conventions-genai); como siguen «en desarrollo», dos frameworks pueden usar nombres de atributos distintos, y antes de comparar sus trazas conviene comprobar qué versión sigue cada uno. Dónde se guardan las trazas, y quién puede leerlas, es decisión de plataforma ([observabilidad y FinOps](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html)); evaluar lo que el agente hizo a partir de ellas se verá en el capítulo 13.

## El diccionario: cómo se llama cada pieza en cada framework

Ahora se pueden traducir. Las tres tablas dan el nombre de cada pieza en cada uno de los ocho frameworks del curso, tal como aparece en su código publicado y su documentación oficial en diciembre de 2026. **Fecha de corte: diciembre de 2026.** Versiones verificadas en el código de los paquetes: Strands Agents 1.70, LangChain 1.7 y LangGraph 1.3, Microsoft Agent Framework 1.29 (Python), Google ADK 2.17, OpenAI Agents SDK 0.28, Pydantic AI 2.82, CrewAI 1.15 y Mastra 1.91 (`@mastra/core`). Son nombres de Python salvo Mastra (TypeScript). Los capítulos 5 a 10 los usan y los explican uno por uno.

**Tabla 1. Definir y ejecutar un agente**

| Framework | Agente y modelo | Instrucciones | Herramienta | Ejecutar |
|---|---|---|---|---|
| Strands Agents | `Agent(model=…)` | `system_prompt=` | `@tool` | `agent("…")` |
| LangChain y LangGraph | `create_agent(model=…)` | `system_prompt=` | `@tool` | `agent.invoke({…})` |
| Microsoft Agent Framework | `Agent(client=…)` | `instructions=` | `@tool` | `agent.run("…")` |
| Google ADK | `LlmAgent(model=…)` (también `Agent`) | `instruction=` | funciones de Python en `tools=[…]` | `Runner.run_async(…)` |
| OpenAI Agents SDK | `Agent(model=…)` | `instructions=` | `@function_tool` | `Runner.run(…)` o `Runner.run_sync(…)` |
| Pydantic AI | `Agent("proveedor:modelo")` | `instructions=` (también `system_prompt=`) | `@agent.tool` y `@agent.tool_plain` | `agent.run(…)` o `agent.run_sync(…)` |
| CrewAI | `Agent(role=…, goal=…, backstory=…, llm=…)` | `role`, `goal` y `backstory` | `@tool` o `BaseTool` | `crew.kickoff()` (con `Task` y `Crew`) |
| Mastra | `new Agent({ model })` | `instructions` | `createTool(…)` | `agent.generate(…)` o `agent.stream(…)` |

**Tabla 2. Estado, sesión y memoria**

| Framework | Sesión (una conversación) | Memoria de largo plazo |
|---|---|---|
| Strands Agents | `session_manager=` (por ejemplo `FileSessionManager`, `S3SessionManager`) y `state=` | almacenes de memoria opcionales (`strands.vended_memory_stores`) |
| LangChain y LangGraph | `checkpointer=` (por ejemplo `InMemorySaver`) con un `thread_id` | `store=` (`BaseStore`, por ejemplo `InMemoryStore`) |
| Microsoft Agent Framework | `AgentSession` (con `agent.create_session()`) y `HistoryProvider` | `ContextProvider` |
| Google ADK | `Session` y `State` de un `SessionService` (por ejemplo `InMemorySessionService`) | `MemoryService` (por ejemplo `InMemoryMemoryService`) |
| OpenAI Agents SDK | `Session` (por ejemplo `SQLiteSession`), pasada a `Runner` con `session=` | sin pieza propia en el paquete |
| Pydantic AI | `message_history=` y `ConversationStore` (con `conversation_id`) | sin pieza propia en el paquete |
| CrewAI | estado del `Flow` | `memory=True` en `Crew` (clase `Memory`) |
| Mastra | `Memory` de `@mastra/memory`, con `thread` | `Memory` (con `resource`; memoria de trabajo y recuperación semántica) |

**Tabla 3. Ganchos, barreras y trazas**

| Framework | Ganchos y middleware | Barreras | Trazas |
|---|---|---|---|
| Strands Agents | `hooks=[…]` con `HookProvider` y eventos como `BeforeToolCallEvent` | Bedrock Guardrails (`guardrail_id` en `BedrockModel`) y ganchos | OpenTelemetry (`StrandsTelemetry`) |
| LangChain y LangGraph | `middleware=[…]` con `AgentMiddleware`, `wrap_tool_call`, `wrap_model_call` | `PIIMiddleware` y `HumanInTheLoopMiddleware` | LangSmith |
| Microsoft Agent Framework | `AgentMiddleware`, `FunctionMiddleware` y `ChatMiddleware` | middleware | OpenTelemetry (`enable_instrumentation`) |
| Google ADK | retrollamadas como `before_model_callback` y `before_tool_callback`, y `BasePlugin` | retrollamadas y plugins | OpenTelemetry (`google.adk.telemetry`) |
| OpenAI Agents SDK | `RunHooks` y `AgentHooks` | `@input_guardrail` y `@output_guardrail` | trazas propias (`trace`, `set_tracing_disabled`) |
| Pydantic AI | capacidades (`capabilities`) y `Hooks` | `@agent.output_validator` | OpenTelemetry (`Agent.instrument_all()`); plataforma Logfire |
| CrewAI | `@before_tool_call`, `@before_llm_call` y sus pares «after» | `guardrail=` en `Task` y en `Agent` | `tracing=True` en `Crew` |
| Mastra | procesadores (`inputProcessors`, `outputProcessors`) | procesadores (por ejemplo `PromptInjectionDetector`, `PIIDetector`) | observabilidad (*tracing*) |

Cómo leer el diccionario. Primero, que **la misma pieza aparece en las ocho filas**: eso es lo que hace comparables a los frameworks. Segundo, que a veces la pieza es otra cosa con el mismo nombre: `memory` en CrewAI no es el `store` de LangGraph. Tercero, que una celda como «sin pieza propia en el paquete» no significa «imposible»: se arma con una herramienta y una base de datos, solo que no viene hecha (capítulo 11). Y cuarto, que **los nombres envejecen**: estas tablas llevan fecha de corte porque cada versión puede renombrar una clase.

> **Laboratorio interactivo: Diccionario entre frameworks: elige una pieza y mira su nombre y su forma en cada uno**
>
> Elige una pieza del agente y mira cómo se llama y cómo se escribe en cada framework. Resalta uno para compararlo con los demás. Las celdas punteadas son piezas que el paquete no trae como componente propio.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/02-anatomia-comun.html#02-lab-2

> **En la práctica.** Cuando Adrián Cuéllar escribe la versión de la tarea 1 en el cuarto framework, no empieza de cero: copia el mismo archivo `herramientas_empresa.py`, las mismas instrucciones y el mismo alias de modelo, y solo cambia las líneas que el diccionario dice que cambian. Si en algún framework tiene que reescribir también la lógica de las herramientas, esa es una señal para el capítulo 14: la lógica no debería depender del framework, solo su envoltura.

La idea que se lleva este capítulo cabe en una línea.

**Los nombres cambian; el bucle, las herramientas y el estado son los mismos.**

### Pruébate

- **¿Por qué un agente de la empresa no debería conocer la clave del proveedor del modelo?**
  Respuesta: Porque cada agente con una clave es una clave más que rotar, vigilar y perder. Con una puerta de modelos, el agente recibe una clave virtual con presupuesto, revocable al instante, y llama a un alias estable.
- **¿Qué ve el modelo de una herramienta y qué nunca ve?**
  Respuesta: Ve una especificación: nombre, descripción y esquema de los argumentos. Nunca ve el código de la función.
- **¿De dónde sacan la mayoría de los frameworks de Python la descripción y el esquema de una herramienta?**
  Respuesta: De la función misma: la descripción, del docstring; el esquema, de las anotaciones de tipo de sus parámetros.
- **¿En qué se diferencian el estado, la sesión y la memoria?**
  Respuesta: Por cuánto duran: el estado vive en una ejecución, la sesión sigue una conversación entre ejecuciones y la memoria cruza conversaciones.
- **¿Por qué «no escribas fuera de ayuda/» en las instrucciones no es un control?**
  Respuesta: Porque un modelo puede ignorarlo o ser convencido de lo contrario. Un gancho que rechaza la llamada cuando la ruta está fuera de `ayuda/` sí es un control, porque se cumple aunque el modelo quiera lo contrario.
- **¿Qué es una traza y qué guarda un tramo?**
  Respuesta: La traza es el registro estructurado de una ejecución: un árbol de tramos. Cada tramo es un paso (una llamada al modelo, una herramienta) con su duración, atributos como los tokens o los argumentos, y su resultado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ventana de contexto de un modelo y qué pasa cuando la historia de una conversación no cabe?
   Pista: busca «context window LLM».
2. ¿Qué tipos de datos y restricciones puede expresar un JSON Schema para los argumentos de una herramienta?
   Pista: mira json-schema.org, la sección de validación.
3. ¿Qué es OTLP y cómo viaja una traza desde un agente hasta una herramienta de observabilidad?
   Pista: busca «OpenTelemetry OTLP protocol».
4. ¿Cómo se cuentan los tokens de un texto y por qué una palabra no es siempre un token?
   Pista: busca «LLM tokenizer».
5. ¿Qué es el *tool calling* nativo de un proveedor de modelos y en qué se parece a las herramientas de un framework?
   Pista: busca «function calling LLM API».

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
- [Convenciones semánticas de OpenTelemetry para IA generativa](https://github.com/open-telemetry/semantic-conventions-genai) · especificación, en inglés
- [OpenAI Agents SDK: agentes](https://openai.github.io/openai-agents-python/agents/) · documentación, en inglés
- [Pydantic AI: agentes](https://ai.pydantic.dev/agents/) · documentación, en inglés
- [Google ADK: retrollamadas](https://google.github.io/adk-docs/callbacks/) · documentación, en inglés
- [Cómo construir un arnés: el bucle](https://aaramirez.github.io/arneses/02-el-bucle.html) · curso hermano

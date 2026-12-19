---
titulo: "Dos filosofías: decide el modelo o decide el grafo"
curso: "Frameworks de agentes"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Dos filosofías: decide el modelo o decide el grafo

*Casi todo framework de agentes parte de una apuesta: o el modelo elige el camino con las herramientas que le diste, o el código dibuja el camino y el modelo solo trabaja en algunos pasos. Este capítulo pone las dos apuestas frente a la misma pregunta de Celia, mide qué gana y qué pierde cada una, y dice qué cosas no se le dejan nunca al modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html.

## Guiado por el modelo: objetivo, herramientas y límites; el modelo decide el camino

En el capítulo 1 separaste las cuatro capas (framework, *harness*, *runtime* y plataforma) y en el capítulo 2 viste las piezas que todos los frameworks comparten: modelo, instrucciones, herramientas, bucle, estado y trazas. Ahora viene la pregunta que más divide a los frameworks: **¿quién decide qué paso sigue?**

Retoma la tarea 1 del curso. Celia Bastidas, la supervisora del centro de atención de la empresa ficticia, pregunta: «¿Por qué bajó la resolución en el primer contacto en noviembre?». El **indicador de resolución en el primer contacto** (*first contact resolution*, FCR) es el porcentaje de contactos que se resuelven sin que la persona vuelva a llamar. Las cifras de ejemplo: 72,0 % en octubre y 66,0 % en noviembre.

La primera filosofía se llama **guiada por el modelo** (*model-driven*). Le das al modelo tres cosas y lo dejas decidir:

1. **Un objetivo**: «explica por qué cambió el indicador».
2. **Herramientas**: `leer_indicador`, `desglose_por_motivo` y `cambios_del_mes`, las funciones del archivo `herramientas_empresa.py` del capítulo 2.
3. **Límites**: cuántos pasos, cuántos segundos y cuánto dinero puede gastar.

Con eso, el modelo mira octubre y noviembre, nota que la caída es de 6 puntos, decide pedir el desglose por motivo, ve que facturación cayó de 70 % a 50 %, consulta los cambios del mes y recién entonces responde. **Nadie escribió ese orden.** Lo eligió el modelo durante la conversación.

> **Imagínalo así.** Piensa en un analista experimentado al que le dices: «Averigua qué pasó con la resolución en noviembre. Tienes acceso a estos tres sistemas y un día». No le entregas un procedimiento: confías en su criterio para decidir qué abrir primero y cuándo ya sabe lo suficiente. Funciona muy bien con alguien capaz, y funciona mal si el analista se distrae, si se salta una revisión o si nadie mira cómo llegó a su conclusión.

*Diagrama: **Un agente guiado por el modelo en la tarea del indicador.** A la izquierda, lo que fija el código: el objetivo, las herramientas permitidas, los límites y el formato de la salida. En el centro, el modelo, que decide qué mirar y cuándo parar. A la derecha, las tres herramientas, que llama y observa. Abajo, un recorrido posible de cinco pasos: es solo uno de muchos; otra ejecución podría saltarse el desglose y el código no lo impediría.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-diagrama-1))

La ventaja es evidente: se escribe poco código y el agente se adapta. Si mañana Celia pregunta por otro indicador, el mismo agente sirve sin programar un flujo nuevo. Frameworks como Strands lo describen así: un agente al que le pasas herramientas y el modelo conduce el bucle. En el capítulo 5 verás cómo se escribe.

La desventaja también es evidente y tiene nombre: **la ejecución no es previsible**. El camino cambia de una vez a otra, y un modelo puede saltarse un paso que a ti te parecía obligatorio.

### Práctica (en el navegador): Lee cómo distinguen «flujo» y «agente» dos fuentes públicas

Abre [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) y la página [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents) de la documentación de LangGraph. No necesitas cuenta.

1. En la primera, busca la frase que define *workflows* y la que define *agents*. Cópialas en tus notas.
2. En la segunda, busca cómo describe un flujo (*workflow*) y cómo un agente. ¿Coinciden las dos definiciones?
3. Anota los cinco patrones de flujo que lista cada fuente (encadenar, enrutar, paralelizar, orquestador-trabajadores, evaluador-optimizador). ¿Cuál se parece más a la tarea 2, la de revisar y corregir una página?
4. Busca en cualquiera de las dos qué recomiendan antes de adoptar un agente.

**Qué observar:** ambas fuentes trazan la misma línea: un flujo sigue caminos decididos por el código, y un agente decide sus propios pasos. Es la distinción que organiza todo el capítulo. Las páginas de documentación cambian de redacción con el tiempo.

## Grafo explícito: estados, nodos, transiciones y condiciones escritas en código

La segunda filosofía pone el camino en el código. Un **grafo explícito** (*explicit graph*) es un diagrama que el programador escribe: **nodos** (*nodes*, los pasos), **transiciones** (*transitions*, las flechas que dicen qué paso sigue) y **condiciones** (*conditions*, reglas del tipo «si pasa X, ve a este nodo, si no, a aquel»). Entre nodo y nodo viaja un **estado** (*state*), un conjunto de datos que cada paso va completando.

Para la tarea 1, el grafo tiene seis nodos: leer octubre y noviembre, desglosar por motivo y listar los cambios, calcular la variación, redactar las causas, validar y entregar. Solo uno usa el modelo: el de redactar. Los demás son código común. Después de «calcular» siempre viene «redactar»: no hay forma de saltarse el desglose.

*Diagrama: **El mismo problema como grafo explícito.** Seis nodos en fila: cinco de código (ladrillo) y uno con el modelo (violeta). Cada flecha es una transición escrita por el programador. Si la validación falla, el flujo vuelve a «Redactar» hasta dos veces; si pasa, entrega a Celia, y si se agotan los reintentos entrega con un aviso de revisión humana (el script de la práctica lo cuenta con un contador). El modelo no puede cambiar este recorrido.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-diagrama-2))

> **Imagínalo así.** Piensa en una línea de montaje. Cada puesto hace una operación, la pieza pasa al siguiente en un orden que decidió el ingeniero de procesos, y hay un puesto de control al final. Un operario puede ser muy hábil en su puesto, pero no decide en qué orden se arma el producto. Es lo contrario del analista libre: menos adaptable y mucho más fácil de supervisar.

Un grafo se puede dibujar, probar nodo por nodo, repetir y auditar: sabes qué pasó en cada paso y por qué. Su costo es la rigidez: cada pregunta nueva exige un grafo nuevo o un cambio en el que existe, y un caso que el diseñador no previó simplemente no cabe. LangGraph es el ejemplo más conocido de framework centrado en grafos de estados (capítulo 6), y la documentación de Strands también ofrece una clase de grafo (`GraphBuilder`) para cuando se quiere esa estructura (capítulo 5).

Compara las dos filosofías con código. El script siguiente resuelve la pregunta de Celia de las dos maneras, con un «modelo» simulado: no usa red, ni claves, ni instala nada. Guarda junto a él el archivo `herramientas_empresa.py` del capítulo 2.

### Práctica (en la terminal): La misma pregunta de Celia, guiada y como grafo

Necesitas Python 3 y el archivo `herramientas_empresa.py` del capítulo 2 en la misma carpeta. Crea `dos_filosofias.py` con este contenido:

```
# dos_filosofias.py: la misma pregunta de Celia, resuelta de dos maneras (sin red y sin claves)
import sys
import herramientas_empresa as he

sys.stdout.reconfigure(encoding="utf-8")
SALTA_EL_DESGLOSE = "salta" in sys.argv   # simula un modelo que decide no mirar por motivo

# ---------- Manera 1: guiado por el modelo ----------
# El "modelo" es un guion: cada turno propone la siguiente llamada o contesta.
def modelo(historia):
    hechas = [h["llamada"] for h in historia]
    if ("leer_indicador", "2026-10") not in hechas:
        return ("leer_indicador", "2026-10")
    if ("leer_indicador", "2026-11") not in hechas:
        return ("leer_indicador", "2026-11")
    if not SALTA_EL_DESGLOSE and ("desglose_por_motivo", "2026-11") not in hechas:
        return ("desglose_por_motivo", "2026-11")
    if ("cambios_del_mes", "2026-11") not in hechas:
        return ("cambios_del_mes", "2026-11")
    return ("responder", None)

def guiado():
    herramientas = {"leer_indicador": he.leer_indicador,
                    "desglose_por_motivo": he.desglose_por_motivo,
                    "cambios_del_mes": he.cambios_del_mes}
    historia = []
    while True:
        accion, mes = modelo(historia)
        if accion == "responder":
            break
        historia.append({"llamada": (accion, mes), "resultado": herramientas[accion](mes)})
        print("  el modelo eligió:", accion, mes)
    visto = {h["llamada"][0] for h in historia}
    if "desglose_por_motivo" in visto:
        return "La resolución bajó de 72,0 a 66,0 %; facturación cayó a 50,0 % tras el formato nuevo."
    return "La resolución bajó de 72,0 a 66,0 %. Posiblemente por el cambio de horario del chat."

# ---------- Manera 2: grafo explícito ----------
# Los nodos y las transiciones están escritos en código; el modelo solo redactaría en un nodo.
def n_leer(e):
    e["oct"], e["nov"] = he.leer_indicador("2026-10"), he.leer_indicador("2026-11")
    return "desglosar"

def n_desglosar(e):
    e["desglose"] = he.desglose_por_motivo("2026-11")
    e["cambios"] = he.cambios_del_mes("2026-11")
    return "calcular"

def n_calcular(e):   # la cuenta la hace el código, nunca el modelo
    e["variacion_pp"] = round(e["nov"]["tasa"] - e["oct"]["tasa"], 1)
    e["peor"] = min(e["desglose"], key=lambda f: f["tasa"])["motivo"]
    return "redactar"

def n_redactar(e):   # aquí iría la llamada al modelo; usamos una plantilla
    e["texto"] = (f"La resolución varió {e['variacion_pp']} puntos. El motivo con la tasa más baja "
                  f"es {e['peor']}; cambios del mes: {'; '.join(e['cambios'])}.")
    return "validar"

def n_validar(e):    # una regla fija revisa lo que escribió el modelo
    if e["peor"] in e["texto"]:
        return "entregar"
    e["intentos"] = e.get("intentos", 0) + 1     # el tope de reintentos lo pone el código
    return "redactar" if e["intentos"] <= 2 else "entregar"

def n_entregar(e):
    if e["peor"] not in e["texto"]:
        e["texto"] += " (sin validar: requiere revisión de una persona)"
    return "fin"

NODOS = {"leer": n_leer, "desglosar": n_desglosar, "calcular": n_calcular,
         "redactar": n_redactar, "validar": n_validar, "entregar": n_entregar}

def grafo():
    estado, nodo = {}, "leer"
    while nodo != "fin":
        print("  nodo:", nodo)
        nodo = NODOS[nodo](estado)
    return estado["texto"]

print("MANERA 1, guiado por el modelo")
print(" ", guiado(), "\n")
print("MANERA 2, grafo explícito")
print(" ", grafo())
```

Córrelo de las dos maneras:

```
# Windows
python dos_filosofias.py
python dos_filosofias.py salta

# macOS y Linux
python3 dos_filosofias.py
python3 dos_filosofias.py salta
```

1. En la primera corrida, cuenta cuántas llamadas hizo el «modelo» y en qué orden. Es el recorrido del diagrama.
2. En la segunda (`salta`), el «modelo» decide no pedir el desglose, aunque sí consulta los cambios del mes. ¿Qué responde la manera 1? ¿Detectó algo el código?
3. Compara con la manera 2 en las dos corridas. ¿Cambió su recorrido o su respuesta?
4. En la salida de la manera 2, mira qué cambios lista. Uno de ellos no explica la caída (el horario del chat). ¿Quién decide hoy cuál es la causa y cuál el distractor?

**Qué observar:** el modelo guiado adaptó su camino y, al saltarse el desglose, vio el cambio de horario del chat pero no tenía cómo medir su efecto: atribuyó la caída a la causa equivocada con una respuesta plausible, y nada avisó. El grafo repitió siempre el mismo recorrido y calculó la variación con código. Fíjate también en lo que el grafo no resuelve: separar la causa real del distractor sigue siendo un trabajo abierto, y es el que se le deja al modelo en el nodo de redactar.

## El espectro: de un solo agente libre a un flujo fijo con un modelo en un paso

Las dos filosofías no son una elección de todo o nada: son los extremos de un espectro. Se puede ir cediendo control al código de a poco.

*Diagrama: **Cinco niveles de autonomía.** De izquierda a derecha, el modelo decide cada vez más: 1) flujo fijo sin modelo; 2) flujo con un modelo en un paso; 3) fases que el código une, con agentes dentro; 4) un agente guiado con barreras; 5) un agente libre, sin barreras. Los puntos de abajo muestran cómo baja la previsibilidad y sube la flexibilidad. Las tarjetas ubican las dos tareas del curso: la página de ayuda en el nivel 3 y el indicador en el nivel 4.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-diagrama-3))

Dos tareas, dos lugares distintos:

- **Tarea 1, el indicador** (nivel 4): la pregunta es abierta, nadie sabe de antemano qué causa se va a encontrar y por eso conviene un agente que explore. Pero la cuenta de la variación no es abierta: la calcula el código antes de armar la salida estructurada (capítulo 7).
- **Tarea 2, la página de ayuda** (nivel 3): revisar, corregir y volver a revisar hasta cero hallazgos tiene forma de proceso, con un ciclo claro y una aprobación al final. Un agente corrige dentro de una fase; el código une las fases.

Mueve el control y mira qué cambia con la tarea del indicador. Las cifras de costo son ilustrativas: parten de que cada llamada reenvía toda la historia, a los precios del alias `enterprise-reasoning` de la empresa ficticia (5 USD de entrada y 25 de salida por millón de **tokens**, la unidad de texto en que el modelo cuenta lo que lee y escribe, y por la que se cobra).

> **Laboratorio interactivo: El deslizador de autonomía: cuánto decide el modelo en la tarea del indicador**
>
> Mueve el deslizador del nivel 1 al 5 y mira el costo, la **latencia** (*latency*, el tiempo que pasa hasta tener la respuesta) y los riesgos que aparecen o desaparecen. Después activa la pregunta que nadie previó y compara qué niveles la pueden responder.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-lab-1

Tres cosas que notarás: el costo y la latencia suben con la libertad; los riesgos (saltarse un paso, hacer mal la cuenta) aparecen en el nivel 4 y se agravan en el 5; y los niveles bajos no responden la pregunta nueva. Ningún punto del espectro es «el correcto»: cada uno compra algo y lo paga con otra cosa.

## Qué nunca se deja al modelo: fórmulas, autorizaciones, montos y escrituras en sistemas

Hay un criterio que sirve en cualquier nivel: **el modelo propone, el código decide** lo que cuesta dinero o confianza si sale mal. En concreto, no se le deja al modelo:

- **Las cuentas.** Un modelo puede equivocarse en una suma o una división con varios dígitos, y lo hace con la misma seguridad con la que acierta. La variación de 66,0 − 72,0 la calcula el código.
- **Las autorizaciones.** Quién puede aprobar qué es una regla, no una opinión. Si «más de 5.000 USD lo aprueba la directora» vive en una instrucción de texto, un correo o un documento bien armado puede convencer al modelo de lo contrario. Esa **inyección de instrucciones** (*prompt injection*) tiene su propio curso: [Aplicaciones con IA, capítulo 18](https://aaramirez.github.io/aplicaciones-con-ia/18-seguridad.html).
- **Los montos.** Totales, descuentos, impuestos y saldos salen del código o de un sistema.
- **Las escrituras en sistemas y las acciones externas.** Publicar una página, emitir una orden o enviar un correo al proveedor son hechos que no se retiran. El modelo prepara el contenido; el código lo ejecuta cuando están cumplidas las condiciones.
- **Los límites.** El tope de pasos, tiempo y gasto no se negocia en una conversación.

*Diagrama: **Lo que se propone y lo que se decide.** A la izquierda, en violeta, lo que el modelo puede hacer: interpretar la pregunta, elegir qué mirar, redactar, sugerir una causa y proponer un texto. A la derecha, en ladrillo, lo que decide el código: la cuenta, los totales, quién aprueba, las escrituras y los límites. Toda propuesta cruza una barrera donde el código verifica, calcula y autoriza.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-diagrama-4))

Pon a prueba el criterio con un caso nuevo y ficticio de la empresa: una compra de kits de instalación. Son 50 kits a 120 USD, más 180 USD de envío, con un presupuesto disponible de 9.500 USD; toda compra de más de 5.000 USD la aprueba la directora de operaciones. Reparte los ocho pasos entre el agente y el código.

> **Laboratorio interactivo: ¿Modelo o código? Reparte los pasos de una compra y mira qué controles quedan**
>
> Elige para cada paso quién lo hace. Mira qué controles se conservan y cuáles se pierden, y qué pasa si entregas todo al código o todo al agente.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-lab-2

Observa que el agente hace bien los pasos abiertos (buscar, comparar, redactar) y el código se queda con las cifras, la aprobación y las escrituras. Y fíjate en la lección contraria: si le das todo al código, los controles quedan perfectos pero el flujo se vuelve rígido y no encuentra proveedores nuevos. El juicio está en el reparto. Cuando una persona debe aprobar a mitad del flujo, el código espera su respuesta antes de seguir: cómo se construye esa pausa está en [Cómo construir un arnés, capítulo 9](https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html) y los frameworks la traen con distintos nombres (capítulo 6).

## Autonomía dentro de cada fase, control entre fases

La mayoría de los sistemas reales no están en un extremo: **mezclan las dos filosofías**. Dividen el trabajo en fases y deciden cuánta libertad tiene cada una. Es el nivel 3 del espectro y suele ser el más útil para tareas con forma de proceso.

La tarea 2 lo muestra. El agente de la página de ayuda revisa la página, corrige y vuelve a revisar hasta que no queden hallazgos, y deja el cambio para que Celia lo apruebe. Cinco fases, cuatro compuertas:

- **Revisar y corregir** son del agente: tiene autonomía, porque redactar un texto alternativo para una imagen es trabajo abierto.
- **Verificar** es código: ejecuta la revisión (`revisar_html`) y exige cero hallazgos. Si quedan, el flujo vuelve a corregir.
- **Aprobar** es una persona: Celia. Ningún agente puede darla por ella.
- **Publicar** es código y solo actúa si existe la aprobación.

*Diagrama: **La tarea 2 en cinco fases con compuertas.** Revisar y corregir las hace un agente con autonomía alta; verificar y publicar son código; aprobar es una persona. Las barras gruesas son compuertas entre fases: formato válido, solo cambios permitidos, cero hallazgos y aprobación de Celia. Abajo, cuánta autonomía tiene el modelo en cada fase. La flecha de arriba es el ciclo: si quedan hallazgos, vuelve a corregir.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/03-dos-filosofias.html#03-diagrama-5))

La idea es simple y poderosa: **libertad dentro de cada fase, control entre fases**. El agente puede explorar y equivocarse dentro de su fase; el código revisa lo que sale antes de que pase a la siguiente. Así una falla del modelo queda contenida en una fase en vez de propagarse hasta una escritura en un sistema. La fábrica completa de sitios, con esta misma idea llevada más lejos, se cuenta en [Fábricas de software, capítulo 12](https://aaramirez.github.io/fabricas-de-software/12-static-web-factory.html).

Los frameworks lo reconocen. La documentación de LangGraph, de Strands y de CrewAI ofrece algo para cada lado: una estructura de flujo (grafo, *workflow*, *Flow*) y agentes que se usan dentro. CrewAI lo dice con claridad: recomienda comenzar por un *Flow* para una aplicación de producción y usar un *Crew* (un equipo de agentes) dentro de un paso cuando hace falta.

> **En la práctica.** **Cómo lo plantean algunas documentaciones públicas** (fecha de corte: diciembre de 2026; los frameworks son ejemplos del mercado, no recomendaciones).
>
> | Fuente | Qué ofrece | Enlace |
> |---|---|---|
> | Anthropic, *Building effective agents* | Define flujos (caminos fijos en el código) y agentes (el modelo dirige); lista cinco patrones de flujo | [artículo](https://www.anthropic.com/engineering/building-effective-agents) |
> | LangGraph | Grafos de estados con `StateGraph`, nodos, aristas y aristas condicionales; también agentes | [documentación](https://docs.langchain.com/oss/python/langgraph/workflows-agents) |
> | Strands Agents | Agentes que usan herramientas; flujo en tu código, `GraphBuilder` y `Swarm` | [documentación](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/multi-agent/multi-agent-patterns/) |
> | CrewAI | *Flows* para controlar el proceso y *Crews* para equipos de agentes | [documentación](https://docs.crewai.com/en/introduction) |
>
> La conclusión práctica es la misma en todas: no se trata de elegir un bando, sino de decidir dónde va cada pieza.

## El costo de cada lado: tokens, latencia, mantenimiento y auditoría

Cada filosofía cobra en una moneda distinta.

**Tokens y dinero.** Un agente guiado hace varias llamadas, y cada una reenvía toda la historia, así que el costo crece más que proporcionalmente. Anthropic reporta, en su [artículo sobre un sistema de investigación con varios agentes](https://www.anthropic.com/engineering/multi-agent-research-system), que los agentes usan alrededor de cuatro veces más tokens que una conversación simple. En un grafo, los pasos de código no gastan tokens: en el laboratorio, el nivel 2 cuesta unos 0,017 USD y el nivel 5 unos 0,22, trece veces más, por la misma pregunta.

**Latencia.** Cada llamada al modelo tarda segundos. Cuantos más turnos, más espera. Un grafo puede además paralelizar ramas.

**Mantenimiento.** Aquí el cuadro se invierte. Un grafo pide más código: cada cambio en el proceso es un cambio en el diagrama. Un agente guiado se adapta con solo cambiar las instrucciones o agregar una herramienta, pero sus instrucciones se vuelven un lugar frágil que hay que probar con casos (capítulo 13).

**Auditoría.** Un grafo se explica solo: la traza es el diagrama recorrido. Un agente guiado deja una traza distinta cada vez, y quien audite tiene que reconstruir por qué el modelo eligió ese camino. Cuando una decisión debe poder defenderse ante un tercero, esto pesa mucho.

|  | Costo en tokens | Latencia | Mantenimiento | Auditoría |
|---|---|---|---|---|
| Grafo explícito | bajo (el código no gasta tokens) | baja, con ramas paralelas | más código por cada cambio | el recorrido está escrito |
| Guiado por el modelo | alto y creciente | alta | pocas líneas, pero hay que probar las instrucciones | trazas distintas cada vez |

Por eso la empresa ficticia termina usando **los dos**: un agente guiado donde el problema es abierto, y un grafo donde el proceso es conocido, el error cuesta dinero o confianza, o alguien tendrá que explicar lo que pasó. En el capítulo 4 verás qué pasa cuando, además, hay varios agentes que colaboran, y en el capítulo 11, cómo se cubre lo que ningún framework trae.

La idea que se lleva este capítulo cabe en una línea, y los siguientes la usan para mirar cada framework.

**Autonomía donde el problema es abierto; código donde el error cuesta dinero o confianza.**

### Pruébate

- **¿Qué define a un agente «guiado por el modelo»?**
  Respuesta: Que el modelo decide el camino: recibe un objetivo, herramientas y límites, y elige qué llamar, en qué orden y cuándo parar. El programador no escribe las transiciones.
- **¿Qué es un grafo explícito y qué parte la decide el modelo?**
  Respuesta: Un conjunto de nodos y transiciones escritas en el código. El modelo solo trabaja dentro de algunos nodos, como redactar; las transiciones y condiciones las decide el programador.
- **En el script del capítulo, ¿qué respondió la manera guiada cuando el «modelo» se saltó el desglose, y qué muestra eso?**
  Respuesta: Dio una respuesta plausible pero equivocada (atribuyó la caída al horario del chat) sin que nada avisara. Muestra que un paso omitido por el modelo no se detecta si el código no lo exige.
- **Menciona tres cosas que nunca se le dejan al modelo.**
  Respuesta: Las cuentas, las autorizaciones, los montos, las escrituras en sistemas y los límites de pasos, tiempo y gasto (cualquiera de tres).
- **¿Qué significa «libertad dentro de cada fase, control entre fases»?**
  Respuesta: Que un agente puede explorar y equivocarse dentro de su fase, pero el código revisa lo que sale antes de pasar a la siguiente, así una falla queda contenida.
- **¿Por qué un agente libre cuesta más tokens que un flujo con un modelo en un paso?**
  Respuesta: Porque hace más llamadas y cada una reenvía toda la historia; en el flujo, el código hace las lecturas sin gastar tokens.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la temperatura de un modelo de lenguaje y por qué dos ejecuciones con la misma pregunta pueden seguir caminos distintos?
   Pista: busca «LLM temperature sampling».
2. ¿Qué diferencia hay entre un grafo acíclico dirigido (DAG) y un grafo que admite ciclos, y por qué importa para un ciclo de corrección?
   Pista: busca «directed acyclic graph vs cyclic graph».
3. ¿Por qué los modelos de lenguaje suelen equivocarse en la aritmética de varios dígitos aunque expliquen bien los conceptos?
   Pista: busca «LLM arithmetic tokenization».
4. ¿Qué es una compuerta (*gate*) en un proceso de integración continua y en qué se parece a las compuertas de este capítulo?
   Pista: busca «quality gate CI/CD».
5. ¿Qué es una máquina de estados finita y qué tiene que ver con un grafo de estados?
   Pista: busca «finite state machine».

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · artículo de Anthropic, en inglés
- [Workflows and agents (LangGraph)](https://docs.langchain.com/oss/python/langgraph/workflows-agents) · documentación, en inglés
- [Multi-agent patterns (Strands Agents)](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/multi-agent/multi-agent-patterns/) · documentación, en inglés
- [Introduction (CrewAI)](https://docs.crewai.com/en/introduction) · documentación, en inglés
- [Cómo construir un arnés: el bucle](https://aaramirez.github.io/arneses/02-el-bucle.html) · otro curso de esta biblioteca

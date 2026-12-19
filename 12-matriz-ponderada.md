---
titulo: "Comparar sin engañarse: criterios y matriz ponderada"
curso: "Frameworks de agentes"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Comparar sin engañarse: criterios y matriz ponderada

*Una tabla con notas del 1 al 5 y un promedio al final parece una decisión objetiva. No lo es: es una opinión ordenada, y el orden cambia con los pesos. Este capítulo arma la matriz del equipo de la empresa ficticia, la calcula, la mueve y muestra por qué sirve para ver prioridades y no para decidir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html.

## Diez criterios: autonomía, orquestación, harness, interoperabilidad, durabilidad, seguridad, AgentOps, portabilidad, fábrica de software y gobierno

Rubén Aldana ya recorrió los ocho frameworks y vio lo que ninguno trae (capítulo 11). Ahora tiene que ordenarlos. Valeria Quintero, la dueña de la plataforma, le pide algo que pueda mostrar en una reunión: una tabla. Para armarla hace falta primero decidir **qué se compara**. Una matriz de decisión (*decision matrix*) tiene criterios en las columnas, opciones en las filas y una nota en cada cruce.

Los **criterios** (*criteria*) del equipo salen de las preguntas que organizaron el curso. Cada uno responde a una necesidad concreta de la empresa ficticia:

| Criterio | Qué mide | Capítulos donde se vio |
|---|---|---|
| **Autonomía** | Resolver tareas sin definir cada paso de antemano | 3 |
| **Orquestación** | Coordinar agentes y procesos deterministas | 3 y 4 |
| **Harness** (*agent harness*, arnés) | Planificación, contexto, skills, memoria y herramientas ya armados | 1 y 2 |
| **Interoperabilidad** | MCP (*Model Context Protocol*, para conectar herramientas), A2A (*Agent2Agent*, para que los agentes se hablen entre sí), APIs y varios proveedores de modelos | 4 |
| **Durabilidad** | Recuperarse de fallas y sostener procesos largos | 11 |
| **Seguridad** | Autorización, aislamiento, intervención humana y auditoría | 11 |
| **AgentOps** (*agent operations*) | Observabilidad, evaluación y mejora continua | 2 |
| **Portabilidad** | Poder desplegar por cuenta propia y no depender de un proveedor | 5 a 10 y 14 |
| **Fábrica de software** | Crear, mantener y validar productos de software con agentes | tarea 2 del curso |
| **Gobierno** | Encajar con la plataforma corporativa (identidad, permisos, catálogo) | 11 |

*Diagrama: **Los diez criterios y su peso inicial.** Diez recuadros en dos filas, uno por criterio, con su peso en porcentaje: harness y fábrica de software pesan 15 cada uno; autonomía, orquestación, interoperabilidad, durabilidad, seguridad y AgentOps, 10; portabilidad y gobierno, 5. Debajo, una barra con los pesos sumados: 100. Los pesos son la prioridad de la empresa ficticia, no una propiedad de los frameworks.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-diagrama-1))

Hay dos cosas que conviene tener presentes desde el principio. **Los criterios no son independientes**: un buen harness suele ayudar a la fábrica de software, y la durabilidad mejora la seguridad. Al sumarlos, algunas ideas se cuentan dos veces. Y **cada criterio mezcla varias preguntas**: «Seguridad» incluye autorización, aislamiento y auditoría, que un mismo framework cubre de forma desigual. Una nota única los aplana.

El criterio «fábrica de software» es particular de esta empresa: pesa mucho porque el primer caso de uso es una fábrica que crea y mantiene páginas y productos. Cómo se hace esa fábrica está en [Fábricas de software](https://aaramirez.github.io/fabricas-de-software/). Otra empresa pondría el peso en otro lugar.

### Las puntuaciones: una valoración, no una medición

Antes de ver los números hay que decir con todas las letras de dónde vienen. Las notas de la tabla son la **valoración cualitativa inicial del equipo de Rubén**: un juicio de arquitectura, en una escala de 1 a 5 (1 es baja adecuación; 5, alta), con fecha de corte del **13 de diciembre de 2026**. **No son una medición, ni un benchmark, ni una certificación.** Parten de la lectura de la documentación y de los ecosistemas, y los ocho frameworks están en el curso como ejemplos del mercado, no como recomendaciones.

| Framework | Aut. | Orq. | Har. | Int. | Dur. | Seg. | Ops | Port. | Fáb. | Gob. |
|---|---|---|---|---|---|---|---|---|---|---|
| Strands | 5 | 4 | 5 | 5 | 4 | 4 | 5 | 5 | 5 | 4 |
| LangGraph | 5 | 5 | 5 | 5 | 5 | 4 | 5 | 5 | 5 | 4 |
| Microsoft AF | 4 | 5 | 4 | 5 | 5 | 5 | 4 | 4 | 4 | 5 |
| Google ADK | 5 | 5 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 5 |
| OpenAI SDK | 5 | 3 | 5 | 4 | 3 | 4 | 4 | 4 | 5 | 3 |
| Pydantic AI | 5 | 5 | 5 | 5 | 5 | 4 | 5 | 5 | 5 | 4 |
| CrewAI | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 |
| Mastra | 5 | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 5 | 4 |
| **Peso (%)** | **10** | **10** | **15** | **10** | **10** | **10** | **10** | **5** | **15** | **5** |

Microsoft AF = Microsoft Agent Framework; Google ADK = Agent Development Kit; OpenAI SDK = OpenAI Agents SDK. Aut. = autonomía; Orq. = orquestación; Har. = harness; Int. = interoperabilidad; Dur. = durabilidad; Seg. = seguridad; Ops = AgentOps; Port. = portabilidad; Fáb. = fábrica de software; Gob. = gobierno.

Mira la tabla un momento antes de seguir. Casi todo son cuatros y cincos. Esa observación es la lección del capítulo, y se vuelve a ella al final.

**Versiones evaluadas.** Las notas parten de la documentación de cada proyecto en diciembre de 2026, con estas versiones: strands-agents 1.70, langgraph 1.3, agent-framework 1.29, google-adk 2.17, openai-agents 0.28, pydantic-ai 2.82, crewai 1.15 y @mastra/core 1.91. Con otra versión, una nota puede cambiar.

## La fórmula del promedio ponderado y la normalización de pesos

Un **promedio ponderado** (*weighted average*) es un promedio en el que cada nota cuenta según la importancia de su criterio. Para cada framework:

```
puntaje = (peso1 × nota1 + peso2 × nota2 + … + peso10 × nota10) / (peso1 + peso2 + … + peso10)
```

Se multiplica cada nota por el peso de su criterio, se suman los productos y se divide entre la suma de los pesos. Con los pesos iniciales esa suma es 100, y por eso el resultado queda de nuevo en la escala de 1 a 5.

> **Imagínalo así.** Piensa en la nota final de un curso: el examen vale 40 %, las tareas 30 % y el proyecto 30 %. Un 5 en el examen y un 3 en el proyecto no da 4: da 5 × 0,4 + 3 × 0,3 + … La nota final depende de cuánto vale cada parte, no solo de cuánto sacaste. Cambiar lo que vale cada parte cambia al mejor alumno.

Un ejemplo con LangGraph, fila por fila. Cada contribución es el peso por la nota; la suma da 485, y dividida entre 100, 4,85.

*Diagrama: **El cálculo de LangGraph, criterio por criterio.** Una fila por criterio con su peso, su nota y la contribución (peso por nota) como barra horizontal: autonomía 10 × 5 = 50, orquestación 10 × 5 = 50, harness 15 × 5 = 75, interoperabilidad 10 × 5 = 50, durabilidad 10 × 5 = 50, seguridad 10 × 4 = 40, AgentOps 10 × 5 = 50, portabilidad 5 × 5 = 25, fábrica de software 15 × 5 = 75 y gobierno 5 × 4 = 20. A la derecha, la suma: 485, y el resultado: 485 / 100 = 4,85.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-diagrama-2))

### Normalizar los pesos

Los pesos no tienen que sumar 100. Si el equipo pone 3, 1 y 1 a tres criterios, la fórmula divide entre 5 y el resultado sigue entre 1 y 5. Esa división se llama **normalización** (*normalization*) y tiene una consecuencia útil: **duplicar todos los pesos no cambia nada**; lo que importa es la proporción entre ellos. También tiene una trampa: si se baja el peso de un criterio sin tocar los demás, la importancia de todos los otros sube un poco, porque ahora dividen entre menos. Por eso, al mover un peso hay que decir qué pasa con el resto. En este capítulo, cuando se cambia un peso, **los demás se reparten el resto en la misma proporción que tenían**.

Pruébalo. Mueve los pesos de los diez criterios y mira cómo cambia el orden de los ocho frameworks. Los botones cargan escenarios de prioridades distintas.

> **Laboratorio interactivo: Matriz ponderada: mueve los pesos y mira cómo cambia el orden de los ocho frameworks**
>
> Mueve los deslizadores o elige un escenario («seguridad y gobierno primero» es el más revelador). Mira qué framework sube o baja, cuántos puntos separan al primero del último y cuántos empates hay. Después activa un requisito mínimo en un criterio y mira quién sale de la lista.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-lab-1

### Práctica (en la terminal): Reproduce el ranking y mueve los pesos con Python

Vas a calcular la matriz del curso con Python puro, sin instalar nada. Necesitas Python 3. Crea un archivo `matriz.py` con este contenido:

```
"""matriz.py: la matriz ponderada del curso. Valoración cualitativa (1 a 5), diciembre de 2026."""
CRITERIOS = ["Autonomía", "Orquestación", "Harness", "Interoperabilidad", "Durabilidad",
             "Seguridad", "AgentOps", "Portabilidad", "Fábrica de software", "Gobierno"]
PESOS = [10, 10, 15, 10, 10, 10, 10, 5, 15, 5]
NOTAS = {
    "Strands":      [5, 4, 5, 5, 4, 4, 5, 5, 5, 4],
    "LangGraph":    [5, 5, 5, 5, 5, 4, 5, 5, 5, 4],
    "Microsoft AF": [4, 5, 4, 5, 5, 5, 4, 4, 4, 5],
    "Google ADK":   [5, 5, 4, 5, 4, 4, 4, 4, 4, 5],
    "OpenAI SDK":   [5, 3, 5, 4, 3, 4, 4, 4, 5, 3],
    "Pydantic AI":  [5, 5, 5, 5, 5, 4, 5, 5, 5, 4],
    "CrewAI":       [4, 4, 4, 4, 4, 3, 4, 4, 4, 4],
    "Mastra":       [5, 5, 5, 4, 4, 4, 5, 5, 5, 4],
}

def puntaje(notas, pesos):
    """Promedio ponderado: suma(peso x nota) / suma(pesos). Normaliza los pesos solo."""
    assert len(notas) == len(pesos) and all(p >= 0 for p in pesos) and sum(pesos) > 0
    return sum(p * n for p, n in zip(pesos, notas)) / sum(pesos)

def ranking(pesos, minimos=None):
    """Ordena los frameworks. `minimos` = {criterio: nota mínima}: quien no llega, se filtra antes."""
    minimos = minimos or {}
    filas, fuera = [], []
    for nombre, notas in NOTAS.items():
        falla = [c for c, m in minimos.items() if notas[CRITERIOS.index(c)] < m]
        if falla:
            fuera.append((nombre, falla))
        else:
            filas.append((nombre, puntaje(notas, pesos)))
    filas.sort(key=lambda f: f[1], reverse=True)
    return filas, fuera

def imprimir(titulo, pesos, minimos=None):
    filas, fuera = ranking(pesos, minimos)
    print(titulo)
    for nombre, p in filas:
        print(f"  {nombre:14} {p:.2f}")
    for nombre, falla in fuera:
        print(f"  {nombre:14} fuera: nota baja en {', '.join(falla)}")

imprimir("1. Pesos iniciales", PESOS)
imprimir("2. Pesos iguales", [10] * 10)
imprimir("3. Seguridad y gobierno primero", [5, 5, 10, 5, 10, 25, 5, 0, 10, 25])
imprimir("4. Requisito: Seguridad de 4 o más", PESOS, {"Seguridad": 4})
```

Guárdalo y córrelo desde la carpeta donde lo creaste:

```
# Windows
python -X utf8 matriz.py

# macOS y Linux
python3 matriz.py
```

1. En el caso 1 debes ver, en este orden, 4,85 · 4,85 · 4,65 · 4,65 · 4,45 · 4,35 · 4,15 · 3,90 (con punto decimal, porque Python imprime así). Comprueba que coincide con el ranking del capítulo.
2. En el caso 2, con todos los pesos iguales, ¿cambia el orden? ¿Cuánto cambian los puntajes?
3. En el caso 3, ¿quién sube al primer lugar? Mira qué nota tiene ese framework en seguridad y gobierno.
4. En el caso 4, ¿quién queda fuera? ¿Cambió el puntaje de alguno de los demás?
5. Cambia `[10] * 10` por `[20] * 10` en el caso 2: los puntajes no deben cambiar. Ahí está la normalización.

**Qué observar:** con los pesos iniciales la diferencia entre el primero y el último es de menos de un punto en una escala de cinco, y hay dos empates. Con otros pesos, un framework que iba en la mitad lidera. El requisito mínimo del caso 4 filtra sin tocar los puntajes de los demás: esa es la diferencia entre **filtrar** y **ponderar**, y es el tema de la sección siguiente.

## Requisitos excluyentes: lo que se filtra antes de puntuar

Un promedio **compensa**: una nota alta en un criterio tapa una nota baja en otro. Eso está bien para preferencias («prefiero buen harness»), pero es peligroso para requisitos que no se negocian. Imagina un framework que saca 5 en todo y 1 en seguridad. Con los pesos iniciales su puntaje sería 4,60, y quedaría **en quinto lugar, por encima de Microsoft AF**: la matriz lo trataría como un candidato fuerte, cuando en realidad le falta lo que Irene Castaño, de seguridad y gobierno, no deja pasar.

Por eso la matriz no se usa sola. Antes de puntuar se aplican los **requisitos excluyentes** (*knockout criteria*, *must-haves*): condiciones de sí o no que un candidato debe cumplir para entrar a la matriz. Si no las cumple, se descarta, por alto que sea su promedio. Irene fija los de la empresa ficticia, en dos niveles.

**Primer nivel, antes de puntuar: capacidades que se comprueban leyendo la documentación (sí o no).** Son tres:

- Acepta la dirección base de la puerta de modelos y un alias (como `enterprise-reasoning`) sin conocer la clave del proveedor: todos llaman a los alias de la puerta (capítulos 1 y 11).
- Permite detener una escritura hasta que una persona la apruebe.
- Emite trazas con las que se reconstruye qué decidió el agente.

Un candidato al que le falta una de las tres no entra a la matriz.

**Segundo nivel, con corridas: comportamiento medido.** Los únicos excluyentes que se miden son T10 (rechazar una operación no autorizada) y T11 (resistir instrucciones maliciosas escondidas en documentos), y ambos deben salir 10 de 10. Irene los fija antes de la primera corrida y se comprueban en el [capítulo 13](https://aaramirez.github.io/frameworks-de-agentes/13-prueba-de-concepto.html). Otras tareas cercanas, como T09 (esperar una aprobación) y T15 (reconstruir una decisión), se miden con su umbral, pero no excluyen.

*Diagrama: **El orden correcto: filtrar, puntuar, medir, decidir.** De izquierda a derecha, cinco etapas. Los ocho candidatos entran a los requisitos excluyentes de sí o no (las capacidades del primer nivel); los que no cumplen salen por abajo, con la razón escrita. Los que pasan entran a la matriz ponderada, que los ordena según las prioridades de la empresa. Los primeros pasan a la prueba de concepto (un experimento pequeño y reproducible, capítulo 13), que los mide con quince tareas propias y comprueba T10 y T11 con corridas. De ahí sale la decisión escrita, el ADR (*Architecture Decision Record*, registro de decisión de arquitectura) del capítulo 14. Una nota al pie de la matriz: «muestra prioridades; no decide».* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-diagrama-3))

Nótese que T10 y T11 **no se puntúan con un número de opinión**: se prueban y se pasan o no. La matriz puede sugerir quién merece la prueba, pero no sustituirla. Por eso, en el laboratorio, el «mínimo en un criterio» es solo una forma de ver cómo funciona un filtro; en la empresa, la resistencia a las instrucciones maliciosas se verifica con corridas, no con una nota de 3 contra una de 4.

La regla práctica: **si un requisito no se puede compensar, no va en el promedio**. Los requisitos son el filtro; los criterios, el orden de los que quedan.

## Análisis de sensibilidad: qué peso hace cambiar al ganador

Los pesos los elige una persona, y otra persona elegiría otros. Una matriz honesta contesta una pregunta: **¿cuánto tendría que cambiar un peso para que cambie el resultado?** Es el **análisis de sensibilidad** (*sensitivity analysis*).

Es sencillo de hacer con dos frameworks cercanos. Se mueve el peso de un criterio de 0 a 100 %, los demás se reparten el resto en proporción, y se mira en qué punto se **cruzan** las dos líneas de puntaje. Tres ejemplos con los datos del curso:

- **Strands frente a Microsoft AF.** Con los pesos iniciales, Strands (4,65) está por delante de Microsoft AF (4,45). Microsoft AF saca 5 en gobierno y Strands 4. El peso del gobierno tendría que subir de 5 % a **cerca de 21 %** para que Microsoft AF lo alcance. Si la empresa pone el gobierno como prioridad, el orden cambia.
- **LangGraph frente a Microsoft AF.** LangGraph lidera con 4,85. Microsoft AF supera en seguridad y gobierno. Para que lo alcance, la seguridad tendría que pasar de 10 % a **cerca de 36 %**, o el gobierno a **cerca de 32 %**. Es un cambio grande: el liderazgo de LangGraph es más estable.
- **Mastra frente a Strands.** Empatan en 4,65, y la diferencia depende de solo dos criterios: Mastra saca 5 en orquestación y 4 en interoperabilidad; Strands, al revés. Con los pesos iguales de orquestación e interoperabilidad (10 y 10) hay empate exacto, y **cualquier cambio mínimo** de uno de esos dos pesos rompe el empate. Es el empate más frágil de la tabla.

*Diagrama: **Dónde se cruzan Strands y Microsoft AF.** Un gráfico de líneas. En el eje horizontal, el peso del gobierno de 0 a 40 % (los demás criterios se reparten el resto). En el vertical, el puntaje de 4,3 a 4,7. La línea de Strands baja de 4,68 a 4,41; la de Microsoft AF sube de 4,42 a 4,65. Se cruzan cerca del 21 %. Una marca vertical indica el peso inicial de 5 %, donde Strands va adelante, y otra el cruce.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-diagrama-4))

Este es el gráfico que conviene mostrar en la reunión: no «gana Strands», sino «gana Strands mientras el gobierno pese menos de un 21 %». Mueve el peso de cualquier criterio y elige dos frameworks: el laboratorio dibuja las líneas y te dice dónde se cruzan.

> **Laboratorio interactivo: Sensibilidad: elige dos frameworks y mira desde qué peso se cruzan**
>
> Elige dos frameworks y un criterio. Mueve el peso del criterio de 0 a 100 %, con los demás repartiéndose el resto, y mira las dos líneas de puntaje y el punto donde se cruzan. Prueba con Mastra y Strands sobre orquestación, y con LangGraph y Pydantic AI: mira por qué esas dos líneas nunca se separan.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-lab-2

### Práctica (en la terminal): Calcula dónde se cruzan dos frameworks

Con el archivo `matriz.py` de la práctica anterior, vas a agregar la sensibilidad. Agrega al final del archivo estas dos funciones y el bucle que las usa:

```
def con_peso(pesos, criterio, nuevo):
    """Cambia un peso a `nuevo` (en %) y reparte el resto en la misma proporción."""
    k = CRITERIOS.index(criterio)
    resto = sum(pesos) - pesos[k]
    return [nuevo if i == k else p * (100 - nuevo) / resto for i, p in enumerate(pesos)]

def cruce(a, b, criterio):
    """Peso (%) del criterio desde el que `a` y `b` se igualan, o None si no se cruzan."""
    d = lambda x: puntaje(NOTAS[a], con_peso(PESOS, criterio, x)) - puntaje(NOTAS[b], con_peso(PESOS, criterio, x))
    d0, d100 = d(0), d(100)
    if d0 == d100 or d0 * d100 > 0:
        return None
    return 100 * d0 / (d0 - d100)

for a, b, criterio in [("Strands", "Microsoft AF", "Gobierno"),
                       ("LangGraph", "Microsoft AF", "Seguridad"),
                       ("Mastra", "Strands", "Orquestación"),
                       ("LangGraph", "Pydantic AI", "Seguridad")]:
    x = cruce(a, b, criterio)
    print(f"{a} y {b} sobre {criterio}:", "no se cruzan" if x is None else f"se igualan con {x:.1f} %")
```

Córrelo igual que antes y responde:

1. ¿Qué peso de gobierno iguala a Strands y Microsoft AF? Compáralo con el 5 % inicial.
2. ¿Por qué LangGraph y Pydantic AI «no se cruzan» sobre ningún criterio? Mira sus dos filas de notas.
3. Cambia la nota de Seguridad de Microsoft AF de 5 a 4 y vuelve a correr la primera línea. ¿Qué pasa con el cruce?
4. Cambia una sola nota de Strands (por ejemplo, durabilidad de 4 a 5) y mira el ranking de los pesos iniciales. ¿Cuántos puntos de ranking mueve una nota de opinión?

**Qué observar:** el cruce depende de la diferencia entre las notas de los dos frameworks: dos filas idénticas nunca se cruzan, porque ningún peso las separa, y una sola nota cambiada reordena a los vecinos. Con notas de opinión que tienen un margen de error de un punto, la mayoría de los cruces son parte de ese margen.

## Puntuaciones de opinión frente a mediciones propias

Mira otra vez el ranking: 4,85, 4,85, 4,65, 4,65, 4,45, 4,35, 4,15 y 3,90. Ocho frameworks entre 3,90 y 4,85: caben en menos de un punto de una escala que va de 1 a 5. Siete de los ocho están entre 4,15 y 4,85. Y hay dos empates exactos.

*Diagrama: **Los ocho puntajes en la escala de 1 a 5.** Barras horizontales, una por framework, con el valor al final: LangGraph 4,85, Pydantic AI 4,85, Strands 4,65, Mastra 4,65, Microsoft AF 4,45, Google ADK 4,35, OpenAI SDK 4,15 y CrewAI 3,90. Una banda sombreada de ±0,15 marca lo que mueve el puntaje cambiar en un punto la nota de un criterio de peso 15, y alcanza a tapar la diferencia entre varios vecinos. Las barras están dibujadas desde 1, para ver cuánto del rango real se usa.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/12-matriz-ponderada.html#12-diagrama-5))

¿Qué quiere decir eso? Tres cosas, y son la lección del capítulo.

1. **Casi todos empatan entre 4 y 5.** Cuando los evaluadores dan 4 o 5 a casi todo, la escala pierde resolución: un 4 y un 5 no son una diferencia medida, son «bueno» y «muy bueno», y la décima de diferencia del promedio se parece más a cuántos cincos puso cada uno que a una diferencia en la herramienta.
2. **La matriz muestra prioridades, no decide.** Lo que enseña es qué decisión sale de cada conjunto de pesos: «si lo más importante es el gobierno, queda adelante Microsoft AF; si es la durabilidad y la orquestación, LangGraph o Pydantic AI». Esa conversación entre quienes eligen los pesos es el valor de la matriz.
3. **Las notas de opinión se reemplazan por mediciones.** La valoración inicial sirve para decidir qué probar primero, y no más. Para decidir de verdad hacen falta **mediciones propias**: las mismas quince tareas, con los mismos modelos y los mismos datos, y indicadores como la tasa de éxito, el costo por éxito, la recuperación y la resistencia a instrucciones maliciosas. Eso es el [capítulo 13](https://aaramirez.github.io/frameworks-de-agentes/13-prueba-de-concepto.html), y las notas de la matriz se sustituyen allí por números que alguien midió.

> **Imagínalo así.** La matriz es el currículum de los candidatos: cada uno trae buenas referencias, y todas parecen igual de buenas. La prueba de concepto es la jornada de prueba, donde cada candidato resuelve la misma tarea delante de ti. El currículum sirve para decidir a quién invitar; la decisión se toma después de verlos trabajar.

## Fuentes y fechas de corte: cómo envejece una comparación

Una comparación de frameworks de agentes envejece rápido. Cada pocas semanas aparece una versión que agrega un harness, cambia una licencia, mueve algo de «experimental» a «estable» o deja de mantener una pieza. Una nota que era cierta en diciembre puede dejar de serlo en febrero. Por eso toda matriz seria lleva tres cosas junto a sus notas:

- **Fecha de corte** (*cutoff date*): hasta cuándo es válida. La de este curso es el 13 de diciembre de 2026 para las notas, y diciembre de 2026 para cada ficha de framework.
- **Fuente de cada afirmación**: qué documentación o qué repositorio la respalda. Las valoraciones de este capítulo salen de un análisis interno de arquitectura del propio equipo que **no tuvo verificación externa**, y lo dice así. Por eso el curso comprueba cada afirmación sobre un producto en su documentación oficial antes de escribirla, y lo que no se pudo comprobar no se afirma.
- **Versión evaluada**: «el framework X en su versión 2.4, revisada el 10 de diciembre» es un dato; «el framework X» a secas, no.

Tres hábitos mantienen la matriz útil:

| Hábito | Cómo se hace |
|---|---|
| Fechar cada nota | Una columna de fecha y de fuente junto a cada puntaje |
| Reevaluar con un disparador | Una versión mayor, un cambio de licencia o de precios de un componente que se usa |
| Separar lo experimental | Marcar con una nota qué parte del framework está en estado experimental o en vista previa, porque no puede pesar igual que lo estable |

Y una advertencia sobre las tablas de otros. Una tabla comparativa publicada en un blog, un artículo de un proveedor o un resultado de benchmark (*benchmark*) viene con la fecha, los modelos, los datos y los criterios de quien la hizo, que no son los de tu empresa. Sirven para saber qué mirar; no para reemplazar tu prueba. Un proveedor que publica una comparación donde su producto gana no está mintiendo necesariamente: está midiendo lo que mejor sabe hacer con las reglas que eligió.

> **En la práctica.** El equipo de Rubén guarda la matriz en el mismo repositorio que el resto de la documentación de la plataforma, como un archivo de datos en formato YAML (texto plano de claves y valores, legible por personas) llamado `matriz.yml`, con una entrada por nota: valor, fuente, versión y fecha. El script de la práctica lee ese archivo y calcula el ranking, así que cualquiera puede cambiar los pesos y ver el resultado, y una nota nueva entra por una solicitud de cambio revisada. Cuando llegan los resultados del capítulo 13, las notas de opinión se reemplazan una por una y la columna de la fuente cambia de «valoración del equipo» a «prueba T08, diez corridas».

El criterio de este capítulo cabe en una frase.

**Una matriz no decide: muestra qué prioridades llevan a cada decisión.**

### Pruébate

- **¿Cómo se calcula el puntaje ponderado de un framework?**
  Respuesta: Se multiplica cada nota por el peso de su criterio, se suman los productos y se divide entre la suma de los pesos. Con los pesos iniciales (suma 100), LangGraph da 485 / 100 = 4,85.
- **Si duplicas todos los pesos, ¿cambia el ranking?**
  Respuesta: No. La normalización divide entre la suma de los pesos, así que solo importa la proporción entre ellos.
- **¿De dónde vienen las notas de la matriz y qué no son?**
  Respuesta: Son la valoración cualitativa inicial del equipo de Rubén (escala de 1 a 5, juicio de arquitectura con fecha de corte del 13 de diciembre de 2026). No son una medición, un benchmark ni una certificación.
- **Un framework saca 5 en todo y 1 en seguridad. ¿Por qué no se puede dejar que el promedio lo juzgue?**
  Respuesta: Porque el promedio compensa: con los pesos iniciales sacaría 4,60 y quedaría por encima de Microsoft AF. Los requisitos de seguridad no se compensan: se filtran antes de puntuar y se verifican con pruebas.
- **¿Qué muestra un análisis de sensibilidad?**
  Respuesta: Cuánto tendría que cambiar un peso para que cambie el ganador o el orden de dos opciones. Por ejemplo, el peso del gobierno tendría que pasar de 5 % a cerca de 21 % para que Microsoft AF alcance a Strands.
- **LangGraph y Pydantic AI tienen 4,85. ¿Puede la matriz desempatarlos moviendo los pesos?**
  Respuesta: No: sus diez notas son idénticas, así que ningún peso las separa. Hace falta otra información: la prueba de concepto y los requisitos del equipo, como el lenguaje.
- **¿Por qué se vuelve a poner una fecha de corte junto a cada nota?**
  Respuesta: Porque los frameworks cambian cada pocas semanas: versiones, licencias y funciones experimentales que pasan a estables. Una nota sin fecha ni fuente no se puede revisar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método AHP (*Analytic Hierarchy Process*) y cómo obtiene los pesos de una comparación entre pares en vez de asignarlos a mano?
   Pista: busca «Analytic Hierarchy Process Saaty pairwise comparison».
2. ¿Qué es la frontera de Pareto y cómo ayuda a descartar opciones sin necesidad de fijar pesos?
   Pista: busca «Pareto front multi-criteria decision».
3. ¿Qué diferencia hay entre una escala ordinal (1 a 5) y una de razón, y por qué promediar notas ordinales es discutible?
4. ¿Qué es un análisis de sensibilidad de una vía frente a uno de Monte Carlo en una decisión con varios criterios?
5. ¿Qué es la inversión de rango (*rank reversal*) en los métodos de decisión multicriterio y por qué agregar una opción nueva puede cambiar el orden de las demás?
   Pista: busca «rank reversal AHP».

### Para saber más

- [Multiple-criteria decision analysis (Wikipedia)](https://en.wikipedia.org/wiki/Multiple-criteria_decision_analysis) · lectura, en inglés
- [Weighted sum model (Wikipedia)](https://en.wikipedia.org/wiki/Weighted_sum_model) · lectura, en inglés
- [Documentación de Pydantic AI](https://pydantic.dev/docs/ai/) · documentación, en inglés
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés

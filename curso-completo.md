# Frameworks de agentes

> Cómo elegir el framework con que se construyen los agentes de una empresa sin quedar atado a él: las capas que se confunden (framework, harness, runtime y plataforma), las dos filosofías (decide el modelo o decide el grafo), los patrones multiagente, ocho frameworks del mercado con sus fortalezas y riesgos, lo que ninguno trae, la matriz ponderada, la prueba de concepto reproducible y el contrato común que permite cambiar de runtime.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/frameworks-de-agentes/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/temario.html.

## Parte 1 · Las preguntas que valen para cualquier framework

Qué capa resuelve un framework, cuánto decide el modelo y cómo colaboran varios agentes, antes de mirar ningún producto.

### 01. Framework, harness, runtime y plataforma: cuatro capas que se confunden

Por qué comparar frameworks sin separar capas lleva a malas decisiones, qué resuelve cada capa y qué queda siempre del lado de la empresa.

- El problema: tablas comparativas que mezclan una librería con un servicio administrado
- El framework o SDK (*Software Development Kit*, kit de desarrollo): las piezas para programar un agente
- El harness (*agent harness*, arnés): el agente ya armado con contexto, memoria, herramientas y límites
- El runtime: dónde corre, cómo se suspende, se recupera y escala
- La plataforma o plano de control (*control plane*): identidad, permisos, catálogo, presupuesto y gobierno
- Código abierto, *open core* y servicio comercial: qué viene con el SDK y qué se paga aparte
- La empresa ficticia y sus dos tareas: el agente de indicadores y el agente de la página web

**Laboratorios**

- Clasifica las capas: arrastra cada producto o función a su capa y mira qué capa queda sin cubrir
- Lee una tabla comparativa: marca qué filas comparan cosas de capas distintas

**El criterio:** Antes de comparar dos herramientas, pregunta qué capa resuelve cada una.

### 02. Lo que todos los frameworks tienen en común

Las piezas que se repiten en todos con nombres distintos: modelo, instrucciones, herramientas, bucle, estado, memoria, ganchos y trazas, y un diccionario para traducir entre frameworks.

- El modelo y el proveedor: por qué ningún agente debería conocer la clave original
- Instrucciones de sistema (*system prompt*) y skills: identidad y procedimientos
- Herramientas (*tools*): la función, su descripción y su esquema
- El bucle del agente (*agent loop*) en un diagrama: pensar, llamar, observar, repetir
- Estado, sesión y memoria: tres cosas que no son lo mismo
- Ganchos (*hooks*), middleware y barreras (*guardrails*): dónde se interviene
- Trazas (*tracing*) y OpenTelemetry: ver qué hizo el agente
- El diccionario: cómo se llama cada pieza en cada framework

**Laboratorios**

- Bucle simulado: elige la pregunta y las herramientas disponibles y sigue el agente paso a paso, con cada llamada y cada observación
- Diccionario entre frameworks: elige una pieza y mira su nombre y su forma en cada uno

**El criterio:** Los nombres cambian; el bucle, las herramientas y el estado son los mismos.

### 03. Dos filosofías: decide el modelo o decide el grafo

El enfoque guiado por el modelo (*model-driven*) frente al grafo explícito de estados, qué gana y qué pierde cada uno, y por qué la empresa termina usando los dos.

- Guiado por el modelo: objetivo, herramientas y límites; el modelo decide el camino
- Grafo explícito: estados, nodos, transiciones y condiciones escritas en código
- El espectro: de un solo agente libre a un flujo fijo con un modelo en un paso
- Qué nunca se deja al modelo: fórmulas, autorizaciones, montos y escrituras en sistemas
- Autonomía dentro de cada fase, control entre fases
- El costo de cada lado: tokens, latencia, mantenimiento y auditoría

**Laboratorios**

- El deslizador de autonomía: mueve cuánto decide el modelo en la tarea del indicador y mira qué gana y qué riesgo aparece
- ¿Modelo o código? Reparte los pasos de una compra entre el agente y el flujo determinista y mira qué controles quedan

**El criterio:** Autonomía donde el problema es abierto; código donde el error cuesta dinero o confianza.

### 04. Patrones multiagente: jerarquía, traspaso, enjambre, grafo y A2A

Las formas en que colaboran varios agentes, cuándo conviene cada una y por qué un buen agente con buenas herramientas suele ganarle a un equipo de agentes.

- Agentes como herramientas (*agents as tools*): un supervisor y sus especialistas
- Traspaso (*handoff*): un agente le entrega la conversación a otro
- Enjambre (*swarm*): agentes que se pasan la responsabilidad sin jefe
- Grafo y flujo de trabajo: dependencias, paralelo y ciclos de corrección
- Equipos con roles (*crews*): la metáfora del departamento
- A2A (*Agent2Agent*, protocolo entre agentes) frente a MCP (*Model Context Protocol*): agentes que hablan con agentes y agentes que usan herramientas
- El costo oculto: conversaciones entre agentes que multiplican los tokens
- Cuándo no hace falta más de un agente

**Laboratorios**

- Simulador de patrones: elige un patrón para la misma tarea y mira el recorrido de los mensajes, los tokens y dónde puede fallar
- Elige el patrón: para cada caso de la empresa ficticia, decide un patrón y compara con la justificación

**El criterio:** Cada agente más es una conversación más que pagar, probar y auditar.

## Parte 2 · Ocho frameworks del mercado

Cada framework con su filosofía, sus piezas, sus fortalezas, sus riesgos y las dos tareas del curso escritas con él. Ejemplos del mercado con fecha de corte, no recomendaciones.

### 05. Strands Agents y AgentCore

El framework de código abierto impulsado por AWS, guiado por el modelo, con su harness, sus patrones multiagente, sus evaluaciones y su fábrica de referencia, y la diferencia con el servicio administrado AgentCore.

- La filosofía guiada por el modelo y la anatomía de un agente Strands
- SDK y harness: construir el motor o partir de uno armado
- Las piezas del ecosistema: aislamiento, evaluaciones, optimización y la fábrica de referencia
- Agentes como herramientas, enjambre, grafo y A2A en Strands
- Modelos de varios proveedores y la puerta LiteLLM
- Strands frente a Amazon Bedrock AgentCore: framework abierto y servicio administrado
- Las dos tareas del curso escritas con Strands
- Riesgos: versiones que cambian rápido, paridad entre lenguajes y piezas experimentales

**Laboratorios**

- Lee el agente: recorre el código de la tarea del indicador y mira qué pieza del bucle resuelve cada línea
- Framework o servicio: elige qué necesitas (correr fuera de AWS, aislamiento, memoria administrada) y mira qué parte lo cubre

**El criterio:** Un framework abierto define el comportamiento; el servicio administrado, dónde y cómo corre.

### 06. LangGraph y Deep Agents

Los procesos como grafos de estados con puntos de control (*checkpoints*), las interrupciones para aprobación humana y el harness de alto nivel que agrega planificación, skills y subagentes.

- LangChain, LangGraph, Deep Agents y LangSmith: quién hace qué
- StateGraph: estado, nodos, aristas y condiciones
- Puntos de control y reanudación: seguir donde quedó
- Interrupciones (*interrupts*): esperar a una persona
- Deep Agents: planificación, archivos, skills y subagentes
- Las dos tareas del curso escritas con LangGraph
- Riesgos: curva de aprendizaje, grafos difíciles de mantener e idempotencia en los reintentos

**Laboratorios**

- Grafo con puntos de control: corta la ejecución en un nodo, reanúdala y mira qué se repite y qué no
- Aprobación humana: sube el monto de la compra y mira dónde se detiene el grafo y qué queda guardado

**El criterio:** El grafo pone el control; el agente pone la autonomía dentro de cada nodo.

### 07. Pydantic AI: agentes con contratos tipados

Los agentes como componentes de software con entradas, dependencias y salidas tipadas y validadas, y su integración con motores de ejecución durable.

- El contrato: salidas estructuradas con modelos de Pydantic
- Dependencias tipadas: lo que el agente recibe sin inventarlo
- Validadores: lo que el tipo no garantiza (la cifra correcta)
- Modelos de prueba (*TestModel*): probar un agente sin llamar a un modelo real
- Ejecución durable con Temporal, DBOS o Restate
- Las dos tareas del curso escritas con Pydantic AI
- Riesgos: exige buen diseño de contratos y no trae plataforma administrativa

**Laboratorios**

- Valida la salida: cambia lo que responde el modelo y mira qué rechaza el contrato y qué pasa sin ser cierto
- Cadena de contratos: sigue un requerimiento hasta el release y mira qué falla si una etapa entrega otra forma

**El criterio:** El tipo garantiza la forma; la verificación contra la fuente garantiza la verdad.

### 08. Mastra: agentes en TypeScript

Agentes, flujos, memoria, espacios de trabajo y servidor MCP en el mismo ecosistema que el frontend y el backend web.

- Por qué un framework de agentes en TypeScript
- Agentes, flujos (*workflows*) y el harness para tareas largas
- Memoria, almacenamiento y recuperación después de un reinicio
- Exponer agentes y herramientas como servidor MCP
- Studio: probar y ajustar sin desplegar
- Las dos tareas del curso escritas con Mastra
- Riesgos: Python sigue siendo necesario para datos y modelos; la durabilidad depende del almacenamiento

**Laboratorios**

- Un flujo con pasos: arma el flujo de la página web y mira qué se guarda entre pasos
- Python o TypeScript: marca las necesidades de tu equipo y mira qué lenguaje queda mejor cubierto

**El criterio:** El mejor framework para un equipo es el que habla el lenguaje que ese equipo mantiene.

### 09. Los frameworks de las nubes: Microsoft Agent Framework y Google ADK

Dos frameworks pensados para integrarse con su ecosistema: middleware, flujos y servicios de Microsoft; agentes secuenciales, paralelos y en ciclo, registro de skills y A2A en Google.

- Microsoft Agent Framework: la unión de Semantic Kernel y AutoGen
- Middleware, proveedores de contexto y ejecución durable en Azure
- Google ADK (*Agent Development Kit*): LlmAgent, SequentialAgent, ParallelAgent y LoopAgent
- Sesiones, eventos, artefactos y el registro remoto de skills
- Lo que es del SDK y lo que es del servicio de la nube
- Las dos tareas del curso escritas con cada uno
- Riesgos: dependencia del ecosistema y funciones distintas en cada lenguaje

**Laboratorios**

- Agentes de flujo de ADK: combina secuencial, paralelo y ciclo y mira el orden en que corren los subagentes
- Medidor de dependencia: marca qué servicios de la nube adoptas y mira cuánto cuesta salir después

**El criterio:** Integrarse con el ecosistema acelera; depender de él se paga al salir.

### 10. Ligeros y por roles: OpenAI Agents SDK y CrewAI

Un SDK de pocas abstracciones con traspasos, barreras y trazas, y un framework que organiza los agentes como un equipo con roles y tareas.

- OpenAI Agents SDK: agente, ejecutor, traspaso, barreras, sesiones y trazas
- Agentes con espacio aislado (*sandbox*) para archivos y comandos
- Varios proveedores de modelos no es lo mismo que paridad de funciones
- CrewAI: agentes con rol, tareas y equipos (*crews*)
- Flujos (*flows*) de CrewAI: estado y control para producción
- Las dos tareas del curso escritas con cada uno
- Riesgos: funciones optimizadas para un proveedor; roles rígidos y conversaciones caras

**Laboratorios**

- Traspasos: sigue una consulta de un cliente entre agentes y mira quién responde y por qué
- Arma un equipo: agrega roles a la crew del informe y mira cuándo un rol más ya no mejora el resultado

**El criterio:** Pocas piezas bien entendidas valen más que un equipo de agentes que nadie puede depurar.

## Parte 3 · Decidir sin casarse

Lo que hay que agregar a cualquier framework, cómo comparar con pruebas propias y cómo adoptar uno sin quedar atado.

### 11. Lo que ningún framework trae

La lista de lo que siempre queda del lado de la empresa: identidad, credenciales por persona, registros, autorización, ejecución durable, presupuesto y portal, y cuánto conviene reutilizar o desarrollar.

- Matriz de cobertura: disponible, parcial o capa adicional
- Identidad corporativa y credenciales por empleado
- Permisos para usar un modelo frente a permisos para usar un sistema
- Registros de agentes, skills y herramientas
- Sesión persistente no es proceso durable: Temporal e idempotencia
- Aislamiento (*sandbox*) y ejecución de comandos
- Qué reutilizar, qué integrar y qué desarrollar

**Laboratorios**

- Matriz de cobertura: elige un framework y una necesidad empresarial y mira qué capa adicional falta
- Reintento seguro: corta una operación a mitad y mira cuándo se duplica una escritura y cómo lo evita la idempotencia

**El criterio:** El framework resuelve el agente; la empresa sigue siendo dueña de la identidad, los permisos y la recuperación.

### 12. Comparar sin engañarse: criterios y matriz ponderada

Los criterios de evaluación, cómo se ponderan, por qué el ganador cambia con los pesos y cómo no esconder un requisito excluyente detrás de un promedio.

- Diez criterios: autonomía, orquestación, harness, interoperabilidad, durabilidad, seguridad, AgentOps, portabilidad, fábrica de software y gobierno
- La fórmula del promedio ponderado y la normalización de pesos
- Requisitos excluyentes: lo que se filtra antes de puntuar
- Análisis de sensibilidad: qué peso hace cambiar al ganador
- Puntuaciones de opinión frente a mediciones propias
- Fuentes y fechas de corte: cómo envejece una comparación

**Laboratorios**

- Matriz ponderada: mueve los pesos y mira cómo cambia el orden de los ocho frameworks
- Sensibilidad: elige dos frameworks y mira desde qué peso se cruzan

**El criterio:** Una matriz no decide: muestra qué prioridades llevan a cada decisión.

### 13. La prueba de concepto: quince tareas, mismos modelos y mismos datos

Un banco de pruebas reproducible para comparar frameworks con tareas propias: los casos, los indicadores, las reglas para que sea justo y cómo se convierte en evaluación continua.

- Las reglas de una comparación justa: mismo modelo, mismas herramientas, mismos datos y mismos criterios
- Quince tareas: de llamar una API a resistir instrucciones maliciosas y reconstruir una decisión
- Indicadores: tasa de éxito, costo por éxito, recuperación, latencia P95, cumplimiento e intervención humana
- Probar la fábrica: que el producto funcione, no solo que haya código
- Inyección de instrucciones (*prompt injection*) en documentos: una tarea obligatoria
- Resultados de proveedores frente a resultados propios
- Del banco de pruebas a la evaluación continua

**Laboratorios**

- Arma tu banco de pruebas: elige las tareas y los indicadores y mira qué riesgo queda sin medir
- Tablero de resultados: carga resultados simulados de tres frameworks y mira cómo cambia la decisión al mirar costo por éxito y no solo éxito

**El criterio:** Ninguna tabla ajena reemplaza quince tareas propias corridas con las mismas reglas.

### 14. No casarse: contrato común, adaptadores y la decisión escrita

La capa de abstracción de runtime, qué se puede llevar de un framework a otro y qué no, y la decisión final con su registro y su hoja de ruta.

- La capa de abstracción de runtime (*agent runtime abstraction*) y el contrato común
- Adaptadores: cada framework traduce el contrato y declara lo que no soporta
- El mínimo común denominador: por qué no se abstrae todo
- Lo que es portable (configuraciones, skills, herramientas, evaluaciones) y lo que no (una sesión en curso)
- El registro de decisión de arquitectura (*Architecture Decision Record*, ADR) de la elección
- Empezar con un runtime y dejar la puerta abierta a otros
- La decisión de la empresa ficticia, de punta a punta

**Laboratorios**

- Cambia de runtime: mueve un agente de un adaptador a otro y mira qué se conserva y qué hay que rehacer
- Escribe el ADR: elige contexto, opciones y criterios y mira el registro de decisión que resulta

**El criterio:** Se adopta un framework; se depende de un contrato.

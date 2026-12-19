---
titulo: "Lo que ningún framework trae"
curso: "Frameworks de agentes"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lo que ningún framework trae

*Un framework resuelve el agente: el bucle, las herramientas, el estado y los patrones. Pero una empresa necesita además saber quién es cada persona, con qué permisos actúa el agente, qué agentes existen y qué pasa cuando el proceso se cae a mitad de una escritura. Este capítulo lista lo que siempre queda del lado de la empresa y cuánto conviene reutilizar, integrar o desarrollar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html.

## Matriz de cobertura: disponible, parcial o capa adicional

Después de recorrer ocho frameworks, es tentador pensar que el mejor de ellos ya contiene todo lo que la empresa ficticia necesita. No es así, y no es un defecto de ninguno: un framework es una biblioteca para **programar agentes** (capítulo 1), y una empresa de 800 personas necesita además cosas que no viven en un agente. Quién es cada empleado, qué puede tocar, cuánto puede gastar, dónde se anotan los agentes publicados. Todo eso tiene dueño dentro de la empresa.

> **Imagínalo así.** Comprar un motor excelente no es comprar un auto. El motor (el framework) es indispensable y define cuánto se puede acelerar, pero alguien tiene que poner el chasis, los frenos, la matrícula, el seguro y las llaves. Y las llaves se entregan a una persona concreta, no se dejan puestas en el contacto para quien pase.

Para no discutir con adjetivos, conviene una **matriz de cobertura** (*coverage matrix*): una tabla con las necesidades de la empresa en las filas y, para cada una, una de tres respuestas.

| Respuesta | Qué significa | Qué hace la empresa |
|---|---|---|
| **Disponible** | El framework o su ecosistema documentado trae la capacidad | La configura y la prueba |
| **Parcial** | Trae una parte, o la trae cuando se integra con otra pieza | Completa lo que falta y escribe el contrato |
| **Capa adicional** | No es del framework: necesita un servicio corporativo | Reutiliza uno que ya tenga, o lo desarrolla |

Dos advertencias que valen para toda la tabla. «Disponible» no quiere decir que venga activado ni que tenga la misma calidad en todos los lenguajes del framework. Y una capacidad del SDK (*software development kit*, el paquete de programación que se instala) tampoco es una garantía de producción: que exista un guardado de sesiones no significa que sobreviva a cualquier caída, como se verá en la quinta sección.

*Diagrama: **Qué cubre el framework y qué queda del lado de la empresa.** Cuatro franjas de abajo hacia arriba. Abajo, la infraestructura (modelos, aislamiento, bases de datos). Encima, el runtime y la durabilidad. Luego el framework con su harness: bucle, herramientas, sesión, ganchos y trazas (que se emiten con OpenTelemetry, el estándar abierto para eso). Arriba, el plano de control de la empresa: identidad, credenciales por empleado, permisos, registros, presupuesto y portal. Las piezas con borde sólido las trae el framework; las punteadas, la empresa. En el medio hay piezas mixtas (parcial) que el framework ofrece y la empresa completa.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-1))

Este es el mapa para elegir con criterio. En el laboratorio, elige un framework y una necesidad: verás si la respuesta es «disponible», «parcial» o «capa adicional» y qué parte falta. Los valores son una valoración del curso con la fecha de corte de diciembre de 2026, a partir de lo que dice la documentación pública de cada proyecto; antes de decidir, verifícalos contra la versión que vayas a usar.

> **Laboratorio interactivo: Matriz de cobertura: elige un framework y una necesidad y mira qué capa adicional falta**
>
> Elige un framework y una necesidad de la empresa ficticia. Lee si queda cubierta, cuánto y qué pieza corporativa completa el resto. Después marca «mostrar la matriz completa» y mira cuántas filas son «capa adicional» en todos los frameworks: son las del plano de control.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-lab-1

Observa algo en la matriz completa: las filas de **identidad**, **credenciales por empleado**, **registros** y **presupuesto** salen «capa adicional» para casi todos. No es casualidad. Esas necesidades no pertenecen a un agente sino a la organización que lo usa, y por eso las resuelve la plataforma de la empresa, que es el tema de otro curso.

> **En la práctica.** **Plataforma agéntica empresarial** construye, capítulo a capítulo, el plano de control de esta misma empresa ficticia: [identidad](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html), [puerta a los modelos](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html), [credenciales por empleado](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html) y [plano de control](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html). Aquí solo se usa lo justo para ver qué falta al elegir un framework.

## Identidad corporativa y credenciales por empleado

Cuando Celia Bastidas le pide al agente que explique por qué bajó la resolución en el primer contacto, la pregunta debe llevar su identidad, no una cuenta genérica. Y cuando el agente corrige una página, el cambio debe quedar firmado como hecho para ella. Eso exige dos cosas que ningún framework resuelve por sí solo.

La **identidad corporativa** (*corporate identity*) es saber, con certeza, quién es la persona que hace el pedido: se obtiene con el inicio de sesión único (*Single Sign-On*, SSO) de la empresa, que entrega una ficha digital firmada (*token*) con su usuario y sus grupos. El framework recibe, a lo sumo, un usuario o un contexto que le pasa quien lo invoca; verificar esa identidad no es su trabajo. Los ecosistemas de nube, como Microsoft AF y Google ADK, se integran con la identidad de su propia nube, y eso solo ayuda si la empresa vive allí.

Las **credenciales por empleado** (*per-user credentials*) son el segundo paso: cuando el agente llama a un sistema, lo hace con los permisos de **esa** persona, no con los de una cuenta compartida. Si el agente usa una única clave de servicio con acceso a todo, cualquier empleado puede conseguir, a través del agente, lo que no podría pedir directamente. Se llama a ese fallo **delegado confuso** (*confused deputy*): el agente tiene más permisos que quien lo usa y los presta sin darse cuenta.

> **Imagínalo así.** Un portero de edificio que tiene la llave maestra. Si alguien le pide amablemente «¿puede abrirme la oficina 4B?» y él abre, la llave maestra le dio permisos que el visitante no tenía. Un portero seguro abre solo con la autorización de quien vive en la 4B, y esa autorización es de esa persona y de ese día.

*Diagrama: **El agente actúa con los permisos de la persona.** Diagrama de secuencia: los participantes van en columnas, de izquierda a derecha, y el tiempo corre hacia abajo. Celia entra por el SSO de la empresa y recibe una prueba de identidad. El agente, que corre con cualquier framework, la presenta a la plataforma. La plataforma le entrega una credencial corta y limitada a lo que Celia puede hacer. El sistema destino ve a Celia, no al agente. Abajo, el camino malo: una clave compartida de servicio, con la que el sistema ve «el agente» y no puede distinguir quién pidió qué.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-2))

La plataforma de la empresa ficticia lo resuelve con tres pasos que el framework solo consume: el SSO entrega la identidad (Keycloak, en el ejemplo), una **bóveda de secretos** (*secrets vault*) guarda las credenciales fuera del alcance del modelo, y un intermediario las entrega al agente, cortas y con el alcance mínimo. El detalle está en Plataforma agéntica empresarial; aquí basta con tener claro qué le toca al framework y qué no:

| Pregunta | Quién la responde |
|---|---|
| ¿Quién pidió esto? | El SSO de la empresa, no el framework |
| ¿Con qué permisos llamo al sistema? | La plataforma, con credenciales de esa persona |
| ¿Se guardó una clave dentro de las instrucciones al modelo (el *prompt*) o del código del agente? | Nunca: el modelo no ve las credenciales |
| ¿Cómo recibe el framework la identidad? | Como parámetro de la ejecución (un contexto o dependencia) |

Esa última fila importa al elegir un framework: casi todos ofrecen una forma de **pasar contexto a las herramientas** (en Pydantic AI son las dependencias, en LangGraph la configuración de la ejecución, y en otros un objeto de contexto). Es el punto de enganche para entregar la identidad de la persona. Lo que no hacen es verificarla. Cómo funciona esto por dentro de un arnés está en [Cómo construir un arnés, capítulo 10](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html).

## Permisos para usar un modelo frente a permisos para usar un sistema

Hay dos puertas, y se confunden con frecuencia. La primera es la de los **modelos**: ¿quién puede llamar al alias `enterprise-reasoning` y cuánto puede gastar? Es el trabajo de la puerta de modelos (LiteLLM, en `https://llm.empresa.ejemplo/v1`). La segunda es la de los **sistemas**: ¿quién puede leer facturas, crear tickets o escribir en un repositorio? Es el trabajo de la puerta de herramientas (MCP, *Model Context Protocol*, el estándar abierto para conectar herramientas; en `https://mcp.empresa.ejemplo/mcp`).

Tener permiso en una puerta no da permiso en la otra. Adrián Cuéllar, del grupo `grp-ai-piloto`, puede usar los tres alias, incluido `enterprise-code`, que es el de la tarea de la página. Eso no significa que pueda escribir en el repositorio `sitio-ayuda` a través del agente: las herramientas de su grupo en la puerta MCP son `repository_read`, `ticket_search`, `knowledge_search` y `document_create`. Leer el repositorio, sí; escribirlo, no. Escribir sería otra herramienta, con su propio permiso y probablemente con la aprobación de Celia antes de publicar.

*Diagrama: **Dos puertas, dos permisos distintos.** A la izquierda, el agente. En el centro, dos puertas: arriba la de los modelos, con la lista de alias que cada grupo puede usar y su presupuesto mensual; abajo la de los sistemas, con la lista de herramientas por grupo. A la derecha, lo que hay detrás de cada una: los proveedores de modelos y los sistemas de la empresa (repositorio, tickets y CRM, el sistema de gestión de clientes). La flecha del agente a los modelos pasa aunque la de los sistemas se cierre, y al revés: un permiso no implica el otro.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-3))

¿Por qué importa para elegir un framework? Porque los frameworks tienen **ganchos** (*hooks*) y **barreras** (*guardrails*) en el bucle, como se vio en el capítulo 2, y es tentador poner ahí las reglas de permisos: «si el usuario no es de Finanzas, no llames esta herramienta». Sirve como segunda línea, pero la regla de verdad no debe vivir en cada agente. Si cada framework tiene su propia versión de la regla, el día que cambie de runtime (capítulo 14) habrá que reescribirlas, y mientras tanto habrá dos copias que pueden contradecirse. La política vive en un solo lugar, la puerta, y los agentes la consultan.

Una consecuencia práctica: los permisos para **modelos** y para **sistemas** también tienen presupuestos distintos. La puerta de modelos cuenta tokens y dinero; la de sistemas cuenta llamadas y efectos. Un agente que no gasta casi nada en modelos puede hacer mucho daño con una herramienta de escritura, y uno que gasta mucho puede ser inofensivo si solo lee.

## Registros de agentes, skills y herramientas

La empresa ficticia tendrá decenas de agentes en pocos meses. Alguien debe poder contestar: ¿qué agentes existen? ¿Quién es el dueño humano de cada uno? ¿Qué versión corre hoy? ¿Qué *skills* (habilidades: procedimientos versionados, con sus instrucciones) y herramientas usa? Sin esas respuestas, un agente publicado y olvidado sigue funcionando, con permisos viejos, sin que nadie lo revise.

Eso es un **registro** (*registry*): un catálogo con una entrada por agente, por skill y por herramienta, con su versión, su dueño y lo que necesita. Los frameworks suelen ofrecer una forma de **cargar** un skill o de **definir** una herramienta; no ofrecen el catálogo central de la organización que dice cuáles están aprobados y quién los mantiene. Algunos ecosistemas comerciales ofrecen un registro dentro de su plataforma, pero entonces es parte del servicio, no del framework de código abierto.

| Qué se registra | Qué dice la entrada | Ejemplo en la empresa ficticia |
|---|---|---|
| Agente | Nombre, versión, dueño humano, alias de modelo, herramientas y límites | `agente-atencion` 1.2.0, dueña `cbastidas` |
| Skill | Procedimiento versionado y herramientas de las que depende | `ticket-triage` 1.1.0, que depende de `ticket_search` y `ticket_create` |
| Herramienta | Nombre, esquema, permisos, efecto (lee o escribe) | `billing_invoice_read`, solo lectura |

Dos ideas hacen que un registro sirva. La primera: **el registro es la fuente de verdad, no el código del agente**. Si el agente declara sus herramientas en su propio archivo y además existe un registro, tarde o temprano divergen. La segunda: cada entrada tiene un **dueño humano**, una persona que responde por ella. Los registros, la auditoría y el plano de control están en el capítulo de [plano de control](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html) de Plataforma agéntica empresarial, y la parte de arnés (cada paso que deja un registro) en [Cómo construir un arnés, capítulo 11](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html).

## Sesión persistente no es proceso durable: Temporal e idempotencia

Esta es la idea más importante del capítulo, y la que más se confunde. Empieza con una pregunta: si el proceso del agente se cae a la mitad del trabajo, ¿qué pasa?

### Qué guarda una sesión

Todos los frameworks vienen con alguna forma de **sesión persistente** (*persistent session*): guardan la conversación y parte del estado en un almacenamiento (un archivo, una base de datos, un servicio) para poder retomarla después. Así es, por ejemplo, en Strands con sus administradores de sesión, o en el OpenAI Agents SDK con sesiones respaldadas por SQLite (una base de datos en un archivo local), Redis (un almacén en memoria) u otras bases, o en LangGraph con sus **puntos de control** (*checkpoints*) por hilo. Sirve para que el agente recuerde de qué se hablaba ayer.

Pero una sesión persistente guarda **lo que se dijo**, no **qué operaciones terminaron**. Mira lo que la propia documentación de Strands avisa sobre sus administradores de sesión: los cambios se guardan solo en ciertos momentos del ciclo, así que lo no guardado puede perderse, y no hay coordinación entre procesos: dos agentes vivos con la misma sesión pueden pisarse los turnos. No es un defecto escondido: es lo que promete una sesión, que es memoria de conversación, no un contrato de ejecución.

### Qué ofrece un proceso durable

Un **proceso durable** (*durable execution*) es otra cosa. La definición de Temporal, uno de los motores más usados, es: garantiza que el código corre hasta completarse aunque falle el proceso o la máquina donde corre. Funciona así: el programa se divide en un **flujo de trabajo** (*workflow*), que es la lógica de negocio escrita en código, y **actividades** (*activities*), las funciones que tocan el mundo exterior (llamar al modelo, escribir un archivo, enviar un correo). El motor anota cada paso en un **historial de eventos** (*event history*), una bitácora durable. Si la máquina se cae, otro **trabajador** (*worker*, el proceso que ejecuta el código del flujo) toma el historial, **reproduce** (*replay*) el flujo saltándose lo ya hecho y sigue en el punto donde quedó. También permite esperar días a que una persona apruebe, y reintentar con reglas.

> **Imagínalo así.** Una libreta de apuntes frente a un libro de contabilidad. La sesión es la libreta: ahí anotas lo que hablaste con el cliente. El proceso durable es el libro de contabilidad: cada asiento (cobré, envié, confirmé) queda registrado con su estado, de modo que si te desmayas a mitad de la jornada, quien te releve sabe exactamente qué pasos terminaron y cuál falta. La libreta sirve para conversar; el libro, para no cobrar dos veces.

*Diagrama: **Sesión persistente frente a proceso durable.** Dos líneas de tiempo con la misma caída a la mitad. Arriba, la sesión: guarda la conversación (cuadros verdes), pero la caída ocurre después de que el agente escribió en un sistema; al volver, la sesión recuerda lo que se dijo pero no sabe si la escritura terminó. Abajo, el proceso durable: cada actividad tiene su registro en el historial; tras la caída, el trabajador nuevo lee el historial, salta lo completado y continúa. Debajo de cada línea, una fila con lo que cada una garantiza: recordar la conversación, retomar el trabajo, esperar una aprobación, no repetir pasos.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-4))

La tabla resume qué cubre cada una. Fíjate en la última fila.

| Necesidad | Sesión persistente | Proceso durable |
|---|---|---|
| Recordar lo hablado ayer | Sí | Sí, si se guarda |
| Continuar tras una caída | Solo la conversación | Sí, desde el último paso terminado |
| Esperar días a una aprobación | Con trabajo extra | Sí, es lo normal |
| Reintentos con reglas (cuántos, con qué espera) | No | Sí |
| **Garantizar que una escritura externa ocurra una sola vez** | **No** | **No por sí solo** |

La última fila sorprende. Que el motor sea durable no significa que el efecto sea único.

### Por qué hace falta la idempotencia

Cuando el motor reintenta una actividad, no puede saber si la primera vez llegó a ocurrir. La actividad escribió el archivo, o envió el pedido, y justo antes de confirmarlo el proceso se cayó o la red se cortó. Desde afuera, hay tres posibilidades, y solo se ve una: **no hay respuesta**.

La documentación de Temporal lo dice sin rodeos: la actividad se observa como completada una sola vez, pero puede ejecutarse varias veces, incluso a medias, y por eso recomienda que las actividades sean **idempotentes**. Y añade un detalle: la clave de idempotencia la hace cumplir el servicio al que llamas desde la actividad, no la actividad misma. La [documentación de LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts#side-effects-called-before-interrupt-must-be-idempotent) dice algo parecido para sus puntos de control: los efectos con consecuencias externas, como llamadas a APIs o escritura de archivos, deben ser idempotentes cuando sea posible, porque al reanudar puede volver a ejecutarse el código previo a una interrupción.

Una operación es **idempotente** (*idempotent*) si ejecutarla dos veces deja el mundo igual que ejecutarla una. «Dejar la página con este contenido» lo es: la segunda vez no cambia nada. «Crear una solicitud de aprobación para Celia» no lo es: la segunda vez crea otra. Sorpresa útil: la operación `escribir_archivo(ruta, texto)` del curso es idempotente **por su naturaleza**, porque guarda el texto completo y lo sobrescribe. Pero una operación vecina, como «agregar una línea al final» o «crear una solicitud», no lo es.

La herramienta general para volver idempotente lo que no lo es se llama **clave de idempotencia** (*idempotency key*): quien llama genera un identificador único para esa **intención** (por ejemplo «aprobar esta página, versión 1»), lo manda con cada intento y el sistema destino guarda las claves que ya procesó. Si llega una repetida, no repite el efecto: devuelve la respuesta de la primera vez. La [API de Stripe](https://docs.stripe.com/api/idempotent_requests) popularizó el encabezado `Idempotency-Key` y documenta las reglas finas: guarda el resultado del primer intento, lo devuelve en los reintentos con la misma clave, **compara los parámetros** y da un error si la clave se reutiliza con otros datos, y puede borrar las claves a partir de 24 horas.

*Diagrama: **Un reintento, con y sin clave de idempotencia.** Dos participantes, el agente y el sistema de aprobaciones, con una red que pierde la respuesta. A la izquierda, sin clave: el agente pide crear la solicitud, el sistema la crea, la respuesta se pierde, el agente reintenta y el sistema crea una segunda. A la derecha, con clave: la primera petición lleva la clave, el sistema crea la solicitud y la guarda; la respuesta se pierde; el reintento lleva la misma clave y el sistema devuelve la respuesta guardada sin crear otra. Abajo, el recuento: dos solicitudes frente a una.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-5))

Ahora el mismo reintento dentro de un motor durable. Mira quién escribe qué en el historial y por qué la clave sigue haciendo falta.

*Diagrama: **Un reintento en Temporal, paso a paso.** Diagrama de secuencia: tres participantes en columnas (el trabajador, que ejecuta el flujo de trabajo y sus actividades; el historial de eventos que guarda el motor; y el sistema de aprobaciones) y el tiempo corre hacia abajo. ① El flujo anota en el historial que va a ejecutar la actividad «crear solicitud». ② La actividad llama al sistema con la clave K1 y la solicitud se crea. ③ El trabajador se cae antes de anotar el resultado. ④ Un trabajador nuevo lee el historial y reproduce el flujo, saltándose lo que ya está anotado. ⑤ Como el resultado de la actividad no quedó anotado, la reintenta con la misma clave. ⑥ El sistema reconoce K1 y devuelve la solicitud ya creada. ⑦ La actividad se anota como completada. A la derecha, las tres fases: primer intento, recuperación y reintento seguro.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-7))

Para fijarlo, corta una operación a la mitad. Elige qué operación reintentas, dónde falla y si usas clave. Mira cuándo se duplica el efecto.

> **Laboratorio interactivo: Reintento seguro: corta una operación a mitad y mira cuándo se duplica una escritura**
>
> Elige la operación (guardar la página, crear la solicitud de aprobación o agregar un aviso al final), dónde se corta (antes del efecto, o después del efecto y antes de la respuesta) y cuántas veces. Enciende y apaga la clave de idempotencia. Compara qué ocurre con cada operación: ¿cuál es segura sin clave y por qué?
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-lab-2

### Dónde cae esto en la elección de un framework

Los frameworks no tienen la misma postura frente a la durabilidad, y eso es parte de la comparación del capítulo siguiente. Pydantic AI integra el agente con varios motores durables (la documentación lista Temporal, DBOS, Prefect, Restate y otros) que registran las llamadas al modelo y a las herramientas; tras un reinicio, lo ya terminado se reproduce desde el registro y el paso en curso se reintenta. LangGraph ofrece puntos de control como base de su ejecución durable, y su documentación pide que los efectos con consecuencias externas sean idempotentes; en su API funcional, además, se envuelven en tareas ([re-ejecución e idempotencia](https://docs.langchain.com/oss/python/langgraph/graph-api#re-execution-and-idempotency)). Microsoft Agent Framework documenta una extensión de tareas durables (*Durable Task*) para alojar agentes de forma durable. Google ADK tiene una configuración de reanudación (`ResumabilityConfig`) para retomar una invocación interrumpida ([documentación](https://google.github.io/adk-docs/runtime/resume/)), Mastra persiste sus flujos si se configura un almacén persistente (capítulo 8) y CrewAI guarda su estado con `@persist` (capítulo 10): en los tres la durabilidad es parcial. El OpenAI Agents SDK documenta integraciones con motores durables como Temporal, DBOS, Restate, Dapr y Airflow, y Strands guarda sesiones, pero ninguno de los dos trae un motor propio de procesos largos: la durabilidad la pone una pieza externa. En todos queda lo mismo: **las operaciones que escriben en sistemas de la empresa deben ser idempotentes**, y esa garantía es de la empresa, no del framework. Lo que otros capítulos dicen de esto es una sola línea de riesgo, porque este es el capítulo dueño del concepto.

### Práctica (en la terminal): Un reintento con y sin clave de idempotencia

Vas a simular, en Python puro, lo que ocurre cuando se pierde la respuesta de una operación y el agente la reintenta. No usa red, claves ni modelos, y trabaja sobre la copia en memoria del sitio de ayuda de las herramientas simuladas del curso. Necesitas Python 3 y el archivo `herramientas_empresa.py` del capítulo 2, guardado en la misma carpeta. Crea un archivo `reintento.py` con este contenido:

```
"""reintento.py: un reintento con y sin clave de idempotencia (sin red, sin claves)."""
import herramientas_empresa as he

RUTA = "ayuda/factura-nueva.html"
CORREGIDA = (he.leer_archivo(RUTA)
             .replace("<html>", '<html lang="es">')
             .replace('<img src="factura-ejemplo.png">',
                      '<img src="factura-ejemplo.png" alt="Ejemplo de factura nueva: el total a pagar aparece primero">')
             .replace('<p><a href="formato-anterior.html">Compárala con el formato anterior</a></p>\n', ""))

SOLICITUDES = []   # el sistema de aprobaciones de Celia
CLAVES = {}        # clave de idempotencia -> (datos, respuesta guardada)

def solicitar_aprobacion(ruta, cambio, clave=None):
    """Crea una solicitud de aprobación. Con clave, un reintento no la repite."""
    datos = (ruta, cambio)
    if clave is not None and clave in CLAVES:
        datos_guardados, respuesta = CLAVES[clave]
        if datos_guardados != datos:
            raise ValueError("la clave ya se usó con otros datos")
        return respuesta + " (ya existía: se devolvió la respuesta guardada)"
    SOLICITUDES.append(datos)
    respuesta = f"solicitud {len(SOLICITUDES)} creada para Celia"
    if clave is not None:
        CLAVES[clave] = (datos, respuesta)
    return respuesta

class Linea:
    """Una red que ejecuta la operación y pierde la respuesta las primeras `fallas` veces."""
    def __init__(self, fallas):
        self.fallas = fallas

    def llamar(self, operacion, *args, **kwargs):
        resultado = operacion(*args, **kwargs)        # el efecto ocurre
        if self.fallas > 0:
            self.fallas -= 1
            raise TimeoutError("se perdió la respuesta")  # pero quien llama no lo sabe
        return resultado

def con_reintentos(linea, operacion, *args, intentos=3, **kwargs):
    for n in range(1, intentos + 1):
        try:
            return linea.llamar(operacion, *args, **kwargs)
        except TimeoutError as error:
            print(f"   intento {n}: {error}; se reintenta")
    raise RuntimeError("se agotaron los intentos")

print("1. escribir_archivo con un reintento")
print("  ", con_reintentos(Linea(1), he.escribir_archivo, RUTA, CORREGIDA))
print("   hallazgos después:", he.revisar_html(RUTA))

print("2. solicitar aprobación, reintento SIN clave")
print("  ", con_reintentos(Linea(1), solicitar_aprobacion, RUTA, "corrige lang, alt y enlace"))
print("   solicitudes creadas:", len(SOLICITUDES))

SOLICITUDES.clear()
print("3. solicitar aprobación, reintento CON clave")
clave = "aprobar:ayuda/factura-nueva.html:v1"
print("  ", con_reintentos(Linea(1), solicitar_aprobacion, RUTA, "corrige lang, alt y enlace", clave=clave))
print("   solicitudes creadas:", len(SOLICITUDES))

print("4. la misma clave con otros datos")
try:
    solicitar_aprobacion(RUTA, "otro cambio distinto", clave=clave)
except ValueError as error:
    print("   rechazada:", error)
```

Guárdalo y córrelo desde la carpeta donde lo creaste:

```
# Windows
python -X utf8 reintento.py

# macOS y Linux
python3 reintento.py
```

1. En el caso 1, `escribir_archivo` se ejecutó dos veces (el primer intento perdió la respuesta) y el resultado final es el mismo: cero hallazgos. Compara con lo que imprimiría una sola ejecución.
2. En el caso 2, cuenta las solicitudes creadas. ¿Cuántas ve Celia en su bandeja?
3. En el caso 3, la misma pérdida de respuesta con clave. ¿Cuántas solicitudes hay? Mira el mensaje: el sistema reconoció la repetición.
4. Cambia `Linea(1)` por `Linea(2)` en los casos 2 y 3 y vuelve a correrlo. Después, por `Linea(3)`, y mira qué pasa al agotarse los tres intentos.
5. En el caso 4, la misma clave con otros datos se rechaza. ¿Por qué es mejor rechazar que aceptar en silencio?

**Qué observar:** `escribir_archivo` es idempotente porque guarda el texto completo; «crear una solicitud» no lo es y se duplica en cada reintento que ocurre después del efecto. Con clave, el número de solicitudes se queda en uno sin importar cuántos intentos haga el agente, pero al agotar los intentos sigue habiendo un error que alguien debe atender. La clave no evita que el agente falle: evita que la falla duplique efectos. Y la clave identifica una **intención** («aprobar esta versión»), no un intento.

> **Un caso real.** Un patrón que se repite: una empresa de servicios de la región automatiza con un agente la creación de órdenes de trabajo para sus técnicos. En una degradación de la red, algunas respuestas del sistema de órdenes tardan más que el tiempo de espera del agente. El agente reintenta, el sistema ya había creado la primera orden, y varios clientes reciben dos visitas el mismo día. El agente guarda la conversación sin problema y el motor que lo ejecuta reintenta como se espera: lo que falta es que la operación «crear orden» aceptara una clave de idempotencia derivada del ticket. Con esa clave, los reintentos posteriores devuelven la orden ya creada y no hay más duplicados.

Hay un segundo problema que no se arregla con claves: la **concurrencia** (*concurrency*: varias ejecuciones a la vez sobre los mismos datos). Dos agentes que editan la misma página al mismo tiempo, o dos procesos que escriben la misma sesión, pueden pisarse. Los remedios son otros: una sola escritura viva por conversación, bloqueos o versiones esperadas («guarda solo si la página sigue en la versión 3»). Es parte de lo que el banco de pruebas del capítulo 13 mide con una tarea de concurrencia.

## Aislamiento (*sandbox*) y ejecución de comandos

Un agente que corrige una página necesita, a veces, ejecutar un comando: correr las pruebas, generar el sitio, instalar una dependencia. Un comando es código arbitrario. Si el modelo lo escribe y el arnés lo ejecuta en el servidor de la empresa, un error o una instrucción maliciosa escondida en un documento puede borrar archivos, leer secretos o llamar a redes internas.

El remedio es un **espacio aislado** (*sandbox*): un entorno desechable, con su propio sistema de archivos, sin acceso a las credenciales de la empresa, con límites de tiempo y memoria y con la red apagada o restringida. Si algo sale mal, se destruye y no pasa nada. Se implementa con contenedores, máquinas virtuales ligeras o servicios administrados (por ejemplo E2B, un servicio de espacios aislados en la nube, u otros), y algunos frameworks empiezan a integrarlo: el OpenAI Agents SDK documenta «agentes con sandbox» que preparan un espacio de trabajo para el agente, y Strands documenta en su SDK [«sandboxes»](https://strandsagents.com/docs/user-guide/sdk/sandbox/) para elegir dónde corre el agente sus comandos (Docker, SSH o un entorno propio), además del proyecto Box del capítulo 5. Otros ecosistemas ofrecen integraciones parecidas. Pero como tema es de infraestructura: dónde corre, quién lo paga, qué red permite y cuánto tarda en arrancar son decisiones de la empresa.

*Diagrama: **El comando corre dentro de una caja, no en el servidor.** A la izquierda, el agente propone un comando. En el centro, el arnés lo valida y lo envía a un espacio aislado: una caja con su sistema de archivos temporal, sin secretos, con límites de tiempo y memoria y con la red cerrada, salvo una lista corta de destinos permitidos. A la derecha, el resultado (salida y archivos) vuelve al arnés y la caja se destruye. Abajo, lo que nunca entra a la caja: credenciales de la empresa, red interna y el disco del servidor.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/11-lo-que-ninguno-trae.html#11-diagrama-6))

La diferencia con una herramienta común es el efecto: una herramienta como `leer_archivo` tiene un efecto acotado y conocido; un comando de shell tiene un efecto abierto. Por eso se aísla. La construcción de espacios aislados y su elección se estudian en [Fábricas de software, capítulo 10](https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html), y la orquestación persistente que los combina con procesos durables, en [su capítulo 11](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html). Aquí basta con la regla: **si el agente ejecuta comandos, ese aislamiento es una capa que la empresa decide y paga**, aunque el framework tenga una integración cómoda.

## Qué reutilizar, qué integrar y qué desarrollar

Con la matriz en la mano, la pregunta práctica es cuánto trabajo queda. La respuesta sorprende: **la mayor parte del esfuerzo no está en el bucle del agente**, que todos los frameworks ya resuelven bien, sino en lo que rodea al agente. Una forma útil de ordenarlo es con tres verbos.

- **Reutilizar**: lo que el framework o su ecosistema ya trae y solo se configura: el bucle, los subagentes, la gestión del contexto, la carga de skills, los modelos de varios proveedores, MCP, las trazas.
- **Integrar**: lo que existe en el mercado o en la empresa y se conecta: el SSO que ya tiene la empresa, la bóveda de secretos, el motor durable, el servicio de aislamiento, las evaluaciones, la observabilidad.
- **Desarrollar**: lo que depende de cómo trabaja la empresa y no se compra hecho: el catálogo de agentes y skills con sus dueños, las políticas de la empresa, el portal, el ciclo de vida de lo que se publica.

Esta división es la que justifica el último capítulo del curso: si lo caro es lo que rodea al agente, conviene que eso **no dependa del framework elegido** y que un contrato común (capítulo 14) separe lo uno de lo otro. Si se cambia de framework dentro de dos años, la identidad, los permisos, los registros y la recuperación se quedan donde están.

> **En la práctica.** Antes de empezar una evaluación de frameworks (capítulos 12 y 13), el equipo de Rubén Aldana arma su propia matriz de cobertura con una columna adicional: **quién es el dueño de la capa**. Para cada fila que sale «capa adicional», una persona de la empresa (Irene Castaño en identidad y permisos, Matías Ochoa en presupuesto, Valeria Quintero en el plano de control) confirma si ya existe una pieza reutilizable o si hay que desarrollarla. Con eso, la discusión deja de ser «¿cuál framework es mejor?» y pasa a ser «¿qué le falta a cada uno y quién lo pone?».

El criterio de este capítulo cabe en una frase.

**El framework resuelve el agente; la empresa sigue siendo dueña de la identidad, los permisos y la recuperación.**

### Pruébate

- **¿Qué tres respuestas puede tener una fila de la matriz de cobertura?**
  Respuesta: Disponible (el framework o su ecosistema documentado lo trae), parcial (trae una parte o requiere integrar otra pieza) y capa adicional (necesita un servicio corporativo complementario).
- **Un agente usa una clave de servicio con acceso a todas las facturas. ¿Qué problema crea?**
  Respuesta: El delegado confuso: cualquier empleado puede obtener, a través del agente, datos que no podría pedir directamente, y los registros del sistema destino no distinguen quién pidió qué. El agente debe actuar con credenciales de la persona.
- **Adrián puede usar `enterprise-code`. ¿Eso le permite escribir en el repositorio `sitio-ayuda` con el agente?**
  Respuesta: No. El permiso de modelo (puerta de modelos) y el permiso de sistema (puerta de herramientas) son distintos; su grupo tiene `repository_read`, no una herramienta de escritura.
- **¿Qué guarda una sesión persistente y qué no garantiza?**
  Respuesta: Guarda la conversación y parte del estado. No garantiza saber qué operaciones externas terminaron, ni continuar un proceso desde el último paso, ni que una escritura ocurra una sola vez.
- **Un proceso durable reintenta una actividad que escribe en un sistema. ¿Por qué puede duplicarse el efecto?**
  Respuesta: Porque el motor no puede saber si la primera vez llegó a ocurrir antes de la falla. Se garantiza que la actividad se observa completada una vez, pero puede ejecutarse varias; por eso la operación debe ser idempotente.
- **¿Por qué `escribir_archivo` es idempotente pero «crear una solicitud» no?**
  Respuesta: Porque `escribir_archivo` guarda el texto completo y lo sobrescribe: repetirla deja el mismo estado. Crear una solicitud agrega algo nuevo cada vez, salvo que se use una clave de idempotencia.
- **¿Por qué un sistema debe rechazar una clave de idempotencia reutilizada con otros datos?**
  Respuesta: Porque probablemente sea un error del cliente: aceptar en silencio devolvería la respuesta de otra operación y ocultaría que lo nuevo no se hizo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el intercambio de tokens de OAuth (*OAuth token exchange*, [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)) y cómo permite que un servicio actúe en nombre de una persona sin conocer su contraseña?
   Pista: busca «[RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) token exchange delegation».
2. ¿Qué diferencia hay entre «al menos una vez», «como máximo una vez» y «exactamente una vez» en sistemas distribuidos, y por qué lo último es tan difícil de lograr?
   Pista: busca «delivery guarantees exactly-once at-least-once».
3. ¿Qué es la reproducción determinista (*deterministic replay*) en un motor como Temporal y por qué el código de un flujo de trabajo no puede leer la hora ni números al azar directamente?
4. ¿Cómo evita una base de datos que dos reintentos simultáneos creen el mismo registro dos veces?
   Pista: busca «unique constraint idempotency key».
5. ¿Qué diferencia hay entre un contenedor, una máquina virtual y una microVM como mecanismos de aislamiento?
6. ¿Qué es una cola de mensajes muertos (*dead-letter queue*) y para qué sirve cuando los reintentos de una operación se agotan?
   Pista: busca «dead-letter queue retries».

### Para saber más

- [Durable Execution (Temporal)](https://docs.temporal.io/evaluate/understanding-temporal) · documentación, en inglés
- [Activity Definition: idempotencia y reintentos (Temporal)](https://docs.temporal.io/activity-definition) · documentación, en inglés
- [Idempotent requests (Stripe)](https://docs.stripe.com/api/idempotent_requests) · documentación, en inglés
- [Re-ejecución e idempotencia (LangGraph)](https://docs.langchain.com/oss/python/langgraph/graph-api#re-execution-and-idempotency) · documentación, en inglés
- [Tolerancia a fallos (LangGraph)](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) · documentación, en inglés
- [Resume agents (Google ADK)](https://google.github.io/adk-docs/runtime/resume/) · documentación, en inglés
- [Durable execution (Pydantic AI)](https://pydantic.dev/docs/ai/integrations/durable_execution/overview/) · documentación, en inglés
- [Session management (Strands Agents)](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/session-management/) · documentación, en inglés
- [Sessions (OpenAI Agents SDK)](https://openai.github.io/openai-agents-python/sessions/) · documentación, en inglés

---
titulo: "No casarse: contrato común, adaptadores y la decisión escrita"
curso: "Frameworks de agentes"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# No casarse: contrato común, adaptadores y la decisión escrita

*La prueba de concepto dio un ganador, pero los frameworks cambian cada mes. Este capítulo muestra cómo adoptar uno sin depender de él: un contrato común que la plataforma conoce, un adaptador por framework que declara lo que no soporta, la lista de lo que sí se puede llevar de uno a otro y la decisión escrita que lo deja todo a la vista.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html.

## La capa de abstracción de runtime (*agent runtime abstraction*) y el contrato común

El capítulo 13 terminó con un nombre: el candidato A. Si la empresa conecta su portal, sus flujos de aprobación y sus canales directamente a ese framework, cada una de esas piezas queda escrita en el idioma de A. Cuando aparezca una versión que cambie su comportamiento, o un candidato mejor, habrá que tocar todo. Esa es la forma más silenciosa de casarse con un producto: no con un contrato firmado, sino con cien llamadas dispersas por el código.

La salida es una **capa de abstracción de runtime** (*agent runtime abstraction*): una interfaz pequeña y estable que la plataforma usa para pedirle a *cualquier* runtime que corra un agente. Esa interfaz es el **contrato común** (*common contract*). Lo que queda detrás de ella (el framework, sus clases, su manera de guardar el estado) es asunto de un **adaptador** (*adapter*) que traduce.

> **Imagínalo así.** Manejar un auto no exige saber qué motor lleva: hay un volante, pedales y una palanca, y la licencia de conducir sirve para casi cualquier auto. El contrato común es ese tablero de mandos. Los frameworks son los motores, y el adaptador es lo que conecta cada motor a los mismos mandos. Cambiar de auto cuesta aprender cuatro detalles, no volver a sacar la licencia.

El contrato del curso tiene **ocho operaciones**. Los nombres en inglés son los de la interfaz en TypeScript que se ve abajo; los de Python, los que usa la práctica de este capítulo.

| Operación | Nombre en el código | Qué hace |
|---|---|---|
| Crear sesión | `createSession` / `crear_sesion` | Abre una sesión para un agente, con la identidad de quien pide, el alias del modelo y las capacidades que la solicitud exige |
| Ejecutar | `execute` / `ejecutar` | Corre el pedido hasta el final y devuelve el resultado |
| Transmitir eventos | `stream` / `transmitir` | Hace lo mismo, pero entrega los eventos a medida que ocurren |
| Suspender | `suspend` / `suspender` | Detiene la ejecución en un punto seguro, por ejemplo mientras espera a una persona |
| Reanudar | `resume` / `reanudar` | Continúa una ejecución suspendida, con una entrada opcional (la respuesta de la persona) |
| Cancelar | `cancel` / `cancelar` | Detiene la ejecución de forma definitiva |
| Declarar capacidades | `getCapabilities` / `capacidades` | Dice qué ofrece este runtime además de lo básico y qué no soporta |
| Salud | `healthCheck` / `salud` | Dice si el runtime está en condiciones de recibir trabajo |

Este es el contrato en **TypeScript** (un lenguaje que le agrega tipos a JavaScript para detectar errores antes de ejecutar). Es un contrato conceptual: los tipos de dominio están simplificados y cada empresa define los suyos. Se comprobó que compila con el modo estricto del compilador.

```
// contrato.ts: el contrato común (los tipos de dominio están simplificados)
export type Capacidad = "puntos_de_control" | "subagentes" | "aprobacion_humana";
export type Estado = "creada" | "corriendo" | "suspendida" | "terminada" | "cancelada";

export interface SolicitudDeSesion {
  agente: string;               // p. ej. "agente-indicadores"
  version: string;
  usuario: string;              // la identidad la pone la plataforma, no el runtime
  modelo: string;               // un alias ("enterprise-reasoning"), nunca una clave
  requiere?: Capacidad[];       // capacidades que la solicitud no puede perder
}
export interface Sesion { id: string; estado: Estado; }
export interface PedidoDeEjecucion { sesionId: string; mensaje: string; }
export interface Resultado { sesionId: string; estado: Estado; salida?: unknown; costoUSD: number; }
export type EventoDeAgente =
  | { tipo: "paso_terminado"; n: number; paso: string }
  | { tipo: "herramienta_llamada"; herramienta: string }
  | { tipo: "suspendida" | "terminada" | "cancelada"; n: number };
export interface CapacidadesDelRuntime {
  nombre: string;
  version: string;
  ofrece: Record<Capacidad, boolean>;   // lo que sí hace, además de las ocho operaciones
  noSoporta: string[];                  // operaciones u opciones que rechazará
}
export interface SaludDelRuntime { ok: boolean; detalle?: string }

export interface AgentRuntime {
  createSession(solicitud: SolicitudDeSesion): Promise<Sesion>;
  execute(pedido: PedidoDeEjecucion): Promise<Resultado>;
  stream(pedido: PedidoDeEjecucion): AsyncIterable<EventoDeAgente>;
  suspend(sesionId: string): Promise<void>;
  resume(sesionId: string, entrada?: unknown): Promise<Resultado>;
  cancel(sesionId: string): Promise<void>;
  getCapabilities(): CapacidadesDelRuntime;
  healthCheck(): Promise<SaludDelRuntime>;
}
```

En el código, `AsyncIterable` es una secuencia que entrega los eventos uno a uno, a medida que ocurren (el equivalente de `async for` en Python): así `stream` no espera a que termine la ejecución.

Fíjate en lo que **no** está en el contrato. No hay claves de proveedor: la solicitud lleva un alias, y quien lo resuelve es la puerta de modelos (capítulo 11). No hay permisos de herramientas: eso lo decide la puerta MCP con la identidad que pasa la plataforma. No hay presupuestos: los pone el plano de control. El contrato solo dice **cómo se corre un agente**; la identidad, los permisos y el gasto siguen del lado de la plataforma, que es precisamente lo que ningún framework trae (capítulo 11).

*Diagrama: **Dónde vive el contrato común.** Arriba, quienes piden trabajo: el portal, la línea de comandos corporativa (CLI, *command-line interface*) y los flujos de aprobación. Debajo, el plano de control de la plataforma, que resuelve identidad, permisos, presupuesto y registros. Después, una barra con las ocho operaciones del contrato: es lo único que la plataforma conoce de un runtime. Debajo, un adaptador por framework (A en uso, B pendiente y otros posibles, punteados). Abajo, la infraestructura compartida que todos usan igual: la puerta de modelos, la puerta MCP, la ejecución durable y las trazas (emitidas con OpenTelemetry, el estándar abierto para eso).* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-diagrama-1))

El contrato también ordena el **ciclo de vida de una sesión**. Cada operación mueve la sesión de un estado a otro, y esos estados son los mismos para cualquier framework: por eso un portal puede mostrar «en espera de aprobación» sin saber si detrás hay un grafo o un agente libre.

*Diagrama: **Las ocho operaciones y los estados de una sesión.** Una sesión nace «creada» con `crear sesión`, pasa a «corriendo» con `ejecutar` o `transmitir`, y termina «terminada». Mientras corre, `suspender` la lleva a «suspendida» y `reanudar` la devuelve a «corriendo»; `cancelar` la lleva a «cancelada» desde cualquier estado de trabajo. A un lado, las dos operaciones que no cambian el estado y se pueden llamar siempre: `capacidades` y `salud`.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-diagrama-2))

La idea de poner un contrato propio delante de un runtime no es exclusiva de este curso. [Fábricas de software, capítulo 8](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html) define otro `AgentRuntime`, pensado para correr agentes de código en una fábrica; el de aquí es más general, pensado para cualquier agente de la empresa. El nombre se parece y los contratos no son el mismo, pero la razón es idéntica: la pieza reemplazable queda detrás de una interfaz que la empresa controla.

## Adaptadores: cada framework traduce el contrato y declara lo que no soporta

Un **adaptador** es una clase pequeña que implementa las ocho operaciones sobre un framework concreto. Hace cuatro traducciones:

1. **De la solicitud al framework.** Convierte «agente `agente-indicadores`, alias `enterprise-reasoning`» en las clases del framework: un agente con sus herramientas, o un grafo con sus nodos.
2. **De los eventos del framework a los del contrato.** Cada framework llama distinto a lo que ocurre (un turno, un nodo, un mensaje); el adaptador los reduce a un vocabulario común que el portal y las trazas entienden.
3. **De suspender y reanudar al mecanismo propio.** En un grafo, suspender es guardar un punto de control y reanudar es cargarlo (capítulo 6). En un agente guiado por el modelo, puede ser detener la ejecución en la frontera del turno y, al reanudar, volver a empezar desde el último turno guardado.
4. **De los errores a errores comunes.** Un fallo del proveedor, una herramienta que no existe y un límite agotado llegan con la misma forma sin importar el framework.

Hay un quinto punto, el más importante, que no es una traducción sino una **declaración**: cada adaptador dice con honestidad qué ofrece y qué no. Eso es la operación `capacidades`. Si una solicitud exige algo que el runtime no tiene, el adaptador **la rechaza al crear la sesión**, con un error claro. Lo peor que puede hacer un adaptador es aceptar la solicitud y simular la capacidad: la sesión corre, parece que todo va bien y el fallo aparece en producción, a media ejecución.

*Diagrama: **Dos adaptadores, mismo contrato, capacidades distintas.** Arriba, la barra con las ocho operaciones, que ambos cumplen. Debajo, una columna por adaptador con lo que declara: el guiado (candidato A) emite eventos por turno, **no** tiene puntos de control y sí admite subagentes; el de grafo (candidato B) emite eventos por nodo, **sí** tiene puntos de control y **no** admite subagentes. Abajo, qué pasa con dos solicitudes: la que exige puntos de control es rechazada por A y aceptada por B; la que exige subagentes, al revés.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-diagrama-3))

En la práctica, vas a escribir ese contrato en Python con dos adaptadores simulados que usan las mismas herramientas del curso (`herramientas_empresa.py`, capítulo 2). No hay modelo: el «modelo» del adaptador guiado es una función que mira lo que ya observó y decide qué herramienta falta, y el grafo del otro es una lista fija de nodos. Es suficiente para ver lo que importa: **el mismo contrato, la misma respuesta correcta y comportamientos distintos que cada adaptador declara**.

### Práctica (en la terminal): Escribe un contrato AgentRuntime y dos adaptadores que declaran capacidades distintas

Vas a crear dos archivos: `runtime.py`, con el contrato (un `Protocol` de Python, una interfaz que dice qué métodos debe tener una clase sin obligarla a heredar de nada), los dos adaptadores simulados y las capacidades que declara cada uno, y `probar.py`, que corre la misma prueba contra ambos. Necesitas Python 3.9 o superior, solo la biblioteca estándar y el archivo `herramientas_empresa.py` del capítulo 2 en la misma carpeta. No usa red, modelos ni claves. Crea `runtime.py`:

```
# runtime.py: el contrato AgentRuntime y dos adaptadores simulados (sin modelo real, sin red)
from dataclasses import dataclass, field
from typing import Iterator, Optional, Protocol
import herramientas_empresa as h   # el archivo del capítulo 2

class CapacidadNoSoportada(Exception):
    """El runtime declaró que no ofrece lo que la solicitud exige."""

@dataclass
class Capacidades:
    nombre: str
    eventos: str                 # "turnos" (cada llamada) o "nodos" (cada nodo del grafo)
    puntos_de_control: bool      # reanuda en el paso donde quedó
    subagentes: bool             # puede delegar en otros agentes durante la ejecución

@dataclass
class Solicitud:
    agente: str                              # p. ej. "agente-indicadores"
    parametros: dict
    requiere: set = field(default_factory=set)   # capacidades obligatorias

@dataclass
class Sesion:
    id: str
    solicitud: Solicitud
    estado: str = "creada"       # creada, corriendo, suspendida, terminada, cancelada
    hecho: int = 0               # pasos terminados
    repetidos: int = 0           # pasos que hubo que volver a correr
    datos: dict = field(default_factory=dict)    # lo que ya observó
    resultado: Optional[dict] = None

class AgentRuntime(Protocol):    # el contrato: ocho operaciones
    def crear_sesion(self, solicitud: Solicitud) -> Sesion: ...
    def ejecutar(self, sesion_id: str) -> dict: ...
    def transmitir(self, sesion_id: str) -> Iterator[dict]: ...
    def suspender(self, sesion_id: str) -> None: ...
    def reanudar(self, sesion_id: str, entrada: Optional[dict] = None) -> dict: ...
    def cancelar(self, sesion_id: str) -> None: ...
    def capacidades(self) -> Capacidades: ...
    def salud(self) -> dict: ...

class _Base:
    """Lo que comparten los adaptadores: sesiones en memoria y el recorrido por pasos."""
    caps: Capacidades

    def __init__(self):
        self.sesiones: dict = {}

    def crear_sesion(self, solicitud):
        faltan = solicitud.requiere - {k for k in ("puntos_de_control", "subagentes")
                                       if getattr(self.caps, k)}
        if faltan:
            raise CapacidadNoSoportada(f"{self.caps.nombre} no ofrece: {sorted(faltan)}")
        s = Sesion(id=f"{self.caps.nombre}-{len(self.sesiones) + 1}", solicitud=solicitud)
        self.sesiones[s.id] = s
        return s

    def _siguiente(self, s):             # lo implementa cada adaptador: el próximo paso o None
        raise NotImplementedError

    def transmitir(self, sesion_id):
        s = self.sesiones[sesion_id]
        if s.estado == "suspendida" and not self.caps.puntos_de_control:
            s.repetidos += s.hecho       # sin puntos de control se rehace lo hecho
            s.hecho, s.datos = 0, {}
        s.estado = "corriendo"
        while (paso := self._siguiente(s)) is not None:
            nombre, fn = paso
            s.datos[nombre] = fn()
            s.hecho += 1
            yield {"tipo": self.caps.eventos[:-1] + "_terminado", "n": s.hecho, "paso": nombre}
            if s.estado in ("suspendida", "cancelada"):
                yield {"tipo": s.estado, "n": s.hecho}
                return
        s.resultado = self._respuesta(s)
        s.estado = "terminada"
        yield {"tipo": "terminada", "n": s.hecho}

    def ejecutar(self, sesion_id):
        for _ in self.transmitir(sesion_id):
            pass
        return self.sesiones[sesion_id].resultado

    def suspender(self, sesion_id):
        self.sesiones[sesion_id].estado = "suspendida"

    def reanudar(self, sesion_id, entrada=None):
        return self.ejecutar(sesion_id)

    def cancelar(self, sesion_id):
        self.sesiones[sesion_id].estado = "cancelada"

    def capacidades(self):
        return self.caps

    def salud(self):
        return {"runtime": self.caps.nombre, "ok": True, "sesiones": len(self.sesiones)}

    def _respuesta(self, s):
        # Las cifras las calcula el código, nunca el modelo
        mes, ant = s.solicitud.parametros["mes"], s.solicitud.parametros["mes_anterior"]
        antes, ahora = s.datos[f"indicador {ant}"], s.datos[f"indicador {mes}"]
        peor = min(s.datos[f"desglose {mes}"], key=lambda d: d["tasa"])
        return {"indicador": "resolucion_primer_contacto", "mes": mes,
                "valor_anterior": antes["tasa"], "valor_actual": ahora["tasa"],
                "variacion_pp": round(ahora["tasa"] - antes["tasa"], 1),
                "causas": [f"cayó la tasa de {peor['motivo']} ({peor['tasa']} %)"],
                # «factur» aparece en el motivo («facturacion») y en el cambio («factura»)
                "evidencia": [c for c in s.datos[f"cambios {mes}"] if peor["motivo"][:6] in c]}

def _herramientas(s):
    mes, ant = s.solicitud.parametros["mes"], s.solicitud.parametros["mes_anterior"]
    return {f"indicador {ant}": lambda: h.leer_indicador(ant),
            f"indicador {mes}": lambda: h.leer_indicador(mes),
            f"desglose {mes}": lambda: h.desglose_por_motivo(mes),
            f"cambios {mes}": lambda: h.cambios_del_mes(mes)}

class AdaptadorGuiado(_Base):
    """Candidato A (simulado): un «modelo» decide cada turno qué herramienta falta llamar."""
    caps = Capacidades("guiado", eventos="turnos", puntos_de_control=False, subagentes=True)

    def _siguiente(self, s):
        herramientas = _herramientas(s)
        for nombre in herramientas:      # el «modelo» mira lo observado y pide lo que falta
            if nombre not in s.datos:
                return nombre, herramientas[nombre]
        return None                      # ya tiene todo: responde

class AdaptadorGrafo(_Base):
    """Candidato B (simulado): un grafo fijo de nodos; el estado se guarda tras cada nodo."""
    caps = Capacidades("grafo", eventos="nodos", puntos_de_control=True, subagentes=False)
    NODOS = ["leer anterior", "leer actual", "desglosar", "buscar cambios"]

    def _siguiente(self, s):
        herramientas = list(_herramientas(s).items())
        return herramientas[s.hecho] if s.hecho < len(self.NODOS) else None
```

Y `probar.py`:

```
# probar.py: la misma prueba de contrato contra cualquier adaptador
from runtime import AdaptadorGuiado, AdaptadorGrafo, CapacidadNoSoportada, Solicitud

PARAM = {"mes": "2026-11", "mes_anterior": "2026-10"}

def probar(rt):
    caps = rt.capacidades()
    print(f"\n== {caps.nombre} · eventos por {caps.eventos} · "
          f"puntos de control: {caps.puntos_de_control} · subagentes: {caps.subagentes}")
    print("salud:", rt.salud())

    # 1) Un recorrido normal
    s = rt.crear_sesion(Solicitud("agente-indicadores", PARAM))
    print("resultado:", rt.ejecutar(s.id))

    # 2) Suspender a mitad de camino y reanudar
    s = rt.crear_sesion(Solicitud("agente-indicadores", PARAM))
    for ev in rt.transmitir(s.id):
        print("  evento:", ev)
        if ev["tipo"].endswith("_terminado") and ev["n"] == 2:
            rt.suspender(s.id)
    rt.reanudar(s.id)
    print(f"  tras reanudar: estado {s.estado}, pasos repetidos {s.repetidos}")

    # 3) Pedir una capacidad que quizá no existe
    for exigida in ("puntos_de_control", "subagentes"):
        try:
            rt.crear_sesion(Solicitud("agente-indicadores", PARAM, {exigida}))
            print(f"  exige {exigida}: aceptada")
        except CapacidadNoSoportada as e:
            print(f"  exige {exigida}: RECHAZADA · {e}")

for adaptador in (AdaptadorGuiado(), AdaptadorGrafo()):
    probar(adaptador)
```

Córrelo:

```
# Windows
python -X utf8 probar.py

# macOS y Linux
python3 probar.py
```

1. Compara las dos respuestas: son idénticas (variación de -6,0 puntos, la causa en facturación y la evidencia del nuevo formato de la factura). Salen de las funciones de `herramientas_empresa.py`, no del «modelo».
2. Mira los eventos: el adaptador guiado dice `turno_terminado`; el de grafo, `nodo_terminado`. Mira también la línea «tras reanudar»: cuántos pasos se repitieron en cada uno.
3. Mira qué pasa con la solicitud que exige `puntos_de_control` y con la que exige `subagentes` en cada adaptador.
4. En `AdaptadorGrafo`, cambia `subagentes=False` por `subagentes=True` y corre de nuevo. La solicitud ahora se acepta, pero el adaptador no sabe delegar: acabas de escribir una capacidad falsa. ¿Qué prueba agregarías a `probar.py` para detectarlo?
5. Escribe una función `elegir(requiere)` que reciba un conjunto de capacidades y devuelva el primer adaptador que pueda atenderlas, o `None`.

**Qué observar:** el contrato es el mismo y las respuestas son iguales, pero lo que cada adaptador declara cambia lo que se le puede pedir. La reanudación lo muestra: el de grafo, con puntos de control, no repite nada; el guiado vuelve a ejecutar los pasos que ya hizo. Ahí se ve el costo de una capacidad ausente: aquí repetir una lectura es inofensivo, pero repetir una escritura (`escribir_archivo`, o un cobro en un sistema real) no lo sería, y de eso trata la idempotencia del capítulo 11. Y el paso 4 muestra por qué las capacidades declaradas deben **probarse**, no solo anunciarse.

Esa última idea tiene nombre: **prueba de contrato** (*contract test*). Es una misma batería de pruebas que se corre contra cada adaptador: crear una sesión, ejecutar, transmitir, suspender y reanudar, cancelar y pedir capacidades que no tiene. Si un adaptador nuevo la pasa, se puede conectar a la plataforma. La batería de quince tareas del capítulo 13 es la versión de punta a punta de esa idea: el contrato fija la interfaz y el banco comprueba el comportamiento.

## El mínimo común denominador: por qué no se abstrae todo

Un contrato tiene un dilema. Si solo incluye lo que **todos** los frameworks hacen igual, queda tan flaco que apenas sirve («ejecuta y devuelve texto»): se pierde lo que diferencia a cada framework, que es justamente por lo que se lo eligió. Si incluye **todo** lo que cualquiera de ellos hace, se hace enorme: cada adaptador tiene que simular lo que su framework no sabe hacer, y las simulaciones se rompen en producción.

> **Imagínalo así.** Un formulario de solicitud con los campos de todos los trámites posibles no lo llena nadie. Uno con solo el nombre no sirve para ningún trámite. Lo que funciona es un formulario básico que todos llenan, más anexos que se piden solo cuando el trámite los necesita, y una ventanilla que avisa «este trámite no lleva ese anexo» en lugar de aceptar el papel a medias.

La salida del curso es una tercera forma: **un núcleo pequeño y estable más capacidades declaradas**.

| Diseño | Qué incluye | Qué pasa |
|---|---|---|
| Mínimo común denominador | Solo lo que todos hacen | Sirve para todos y no aprovecha a ninguno |
| Unión de todo | Todas las funciones de todos | Contrato gigante; los adaptadores simulan lo que no tienen |
| Núcleo y capacidades declaradas | Ocho operaciones y una lista de capacidades opcionales | El contrato es corto; lo específico es explícito y se rechaza si falta |

Cuatro reglas lo sostienen:

1. **El núcleo es corto y cambia poco.** Cada operación nueva obliga a tocar todos los adaptadores, así que solo entra lo que todos pueden cumplir.
2. **Lo específico es una capacidad con nombre.** `puntos_de_control` o `subagentes` no son parte del núcleo; son cosas que un runtime declara y que una solicitud puede exigir.
3. **Exigir una capacidad ausente falla temprano.** Al crear la sesión, no a la mitad.
4. **Nunca se simula una capacidad.** Si un runtime no puede, lo dice. Una tarea que la necesita se asigna a otro runtime, o no se asigna.

## Lo que es portable (configuraciones, skills, herramientas, evaluaciones) y lo que no (una sesión en curso)

Con el contrato en su lugar, la pregunta práctica es qué se lleva uno cuando cambia de framework. No todo viaja igual. La regla es que **viaja lo que vive fuera del runtime** y se queda lo que vive dentro.

| Se lleva sin tocar (vive fuera del runtime) | Se rehace en el adaptador o en el nuevo framework (vive dentro) |
|---|---|
| Las instrucciones del agente, en texto | La definición del grafo, del equipo de agentes o de la clase del agente, que es código del framework |
| Los skills, que son carpetas con instrucciones y archivos | La forma en que el framework carga y presenta esos skills |
| Las herramientas expuestas por la puerta MCP, con sus permisos | Las envolturas de cada herramienta en el framework (capítulos 5 a 10) |
| El alias de modelo (`enterprise-reasoning`): la puerta de modelos lo resuelve | Los ganchos, el *middleware* (código que se intercala antes o después de cada paso) y las barreras propios del framework |
| Los esquemas de entrada y de salida (`ExplicacionIndicador`) | Las funciones exclusivas (puntos de control, subagentes dinámicos, equipos por roles) |
| Las políticas, los límites y los presupuestos de la plataforma | El formato interno de las trazas y los nombres de sus eventos |
| Los conjuntos de evaluación y el banco de quince tareas | La sesión en curso: mensajes, puntos de control y memoria del framework |

*Diagrama: **Lo portable y lo que no.** Dos columnas separadas por el contrato. A la izquierda, lo que vive fuera del runtime y se queda en la plataforma: instrucciones, skills, herramientas MCP, alias de modelo, esquemas, políticas y conjuntos de evaluación. A la derecha, lo que vive dentro del runtime y se rehace al cambiar: la definición del agente o del grafo, los ganchos, las funciones exclusivas, el formato de las trazas y la sesión en curso. Las flechas punteadas indican que el adaptador reconstruye lo de la derecha a partir de lo de la izquierda.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-diagrama-4))

La última fila es la que más sorprende. **Una sesión en curso no migra de un framework a otro.** La lista de mensajes, los puntos de control y la memoria interna de un runtime están guardados en un formato propio que otro no entiende. Intentar «mover» una ejecución a la mitad es una operación frágil y peligrosa. La práctica correcta es dejar que la ejecución termine donde empezó, o reiniciarla en el runtime nuevo desde un estado que la **plataforma** guardó en un formato propio, como el de una ejecución durable (capítulo 11). Lo que se cuida es que lo que importa para la empresa, qué pidió quién y qué se aprobó, nunca viva solo dentro del runtime.

Lo que sí se mueve es lo que está **entre ejecuciones**: el agente, sus skills, sus herramientas y su banco de pruebas. Ese es el sentido práctico de «no casarse».

> **Laboratorio interactivo: Cambia de runtime: qué se conserva y qué hay que rehacer**
>
> Elige de qué runtime a qué runtime mueves el agente de indicadores, y marca qué usa: sesión en curso, puntos de control, subagentes, equipo por roles o middleware propio. Mira qué se conserva, qué hay que rehacer y qué solicitud rechazaría el adaptador de destino. Después quita las funciones exclusivas y mira cómo baja el trabajo del cambio.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-lab-1

## El registro de decisión de arquitectura (*Architecture Decision Record*, ADR) de la elección

Una decisión que no se escribe se olvida. A los seis meses nadie recuerda por qué se eligió A, qué se descartó ni qué se prometió revisar. El instrumento es el **registro de decisión de arquitectura** (*Architecture Decision Record*, ADR): un documento corto, de una sola decisión, con su contexto, su resolución, sus alternativas y sus consecuencias. Cómo se escribe un ADR y por qué se guarda junto al código, y los cinco primeros ADR de la empresa ficticia, están en [Plataforma agéntica empresarial, capítulo 3](https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html); aquí no se repite. Lo que sí se muestra es el ADR que cierra este curso: el 0007.

Los ADR 0001 a 0006 son del piloto de la plataforma (el 0003 elige la puerta de modelos y el 0006 trata la licencia de esa puerta). El 0007 es el primero que toca los agentes. Lo **propone** Rubén Aldana, que dirigió la prueba, y lo **decide** Valeria Quintero, dueña de la plataforma. Estos son sus datos, y son los del ejemplo: los resultados son simulados y el candidato A no es ningún producto real en particular. En la empresa del lector, los nombres saldrán de su propia prueba.

```
# ADR-0007: Runtime de agentes: contrato común y primer runtime

- Estado: aceptado
- Propone: Rubén Aldana (ingeniero de plataforma)
- Decide: Valeria Quintero (dueña de la plataforma)
- Consultados: Irene Castaño (seguridad y gobierno), Matías Ochoa (FinOps),
  Adrián Cuéllar (versiones en Python de las dos tareas), Celia Bastidas (centro de atención)
- Relacionado: ADR-0003 (puerta de modelos, alias enterprise-*)
- Fecha: al cerrar la prueba de concepto

## Contexto
La plataforma necesita correr agentes de varios equipos sin atarse a un framework.
La valoración de la matriz (capítulo 12) dejó a casi todos entre 4 y 5: eran opiniones.
La prueba de concepto corrió 15 tareas x 10 corridas = 150 por candidato, con el mismo
alias enterprise-reasoning, las mismas herramientas y los mismos datos. Resultados
simulados de tres candidatos anónimos (los nombres de producto salen de la prueba propia):

  Candidato                  Tasa   Costo/éxito   P95    T08    T11
  A (guiado por el modelo)   88 %   0,30 USD      48 s   9/10   10/10
  B (grafo explícito)        84 %   0,15 USD      35 s   10/10  9/10
  C (equipo por roles)       92 %   0,50 USD      72 s   6/10   10/10

Requisitos excluyentes (Irene): T10 y T11 en 10 de 10. Umbrales fijados antes de
correr: recuperación en T08 de al menos 8/10 y tasa de al menos 80 %.

## Decisión
1. Adoptar el contrato común AgentRuntime: crear sesión, ejecutar, transmitir eventos,
   suspender, reanudar, cancelar, declarar capacidades y consultar la salud. Todo agente
   de la empresa se ejecuta a través de él; ningún portal, flujo ni canal llama a un
   framework directamente.
2. Empezar con el candidato A como primer runtime, con un solo adaptador.
3. B será el segundo adaptador cuando corrija T11 y vuelva a pasar el banco de pruebas.
4. Cada adaptador declara sus capacidades. Una solicitud que exige una capacidad que el
   runtime no ofrece se rechaza al crear la sesión, no a mitad de la ejecución.
5. El banco de 15 tareas es la prueba de conformidad de todo adaptador.

## Alternativas consideradas
- B como primer runtime: descartado. Es el más barato (0,15 USD por éxito) y el más
  rápido, pero falla una vez en T11 (9/10) y T11 es excluyente.
- C como primer runtime: descartado. Tiene la tasa más alta (92 %), pero el costo por
  éxito más alto (0,50 USD), un P95 de 72 s y recupera 6/10, bajo el umbral de 8/10.
- Usar A directamente, sin contrato: descartado. Es lo más rápido de empezar, pero cambiar
  de runtime obligaría a reescribir portal, flujos de aprobación y permisos.
- Un contrato que abstraiga todas las funciones de todos los frameworks: descartado.
  Sería enorme, y cada adaptador tendría que simular lo que su framework no hace.
- Instalar varios runtimes desde el primer día: descartado. Cada runtime es una pieza
  más que operar, probar y auditar.

## Consecuencias
+ La plataforma depende de un contrato, no de un framework: cambiar de runtime es
  escribir un adaptador y pasar el banco, sin tocar portal, permisos ni skills.
+ Entre los candidatos que pasan los filtros, A tiene el menor costo por éxito (0,30 USD).
+ Las tareas T01 a T15 se vuelven pruebas de conformidad que se repiten en cada cambio.
- El contrato cubre solo lo común. Lo específico de A (subagentes dinámicos) es una
  capacidad declarada: una tarea que la exija no podrá correr en B.
- Una sesión en curso no migra entre runtimes: termina donde empezó.
- A recuperó 9/10 en T08: la recuperación completa depende de la ejecución durable y de
  la idempotencia de la plataforma (capítulo 11), no de la sesión del framework.
- Hay que mantener el adaptador, el banco y sus versiones: esfuerzo de ingeniería fijo.

## Revisión y plan de salida
- Se revisa si sale una versión mayor del framework de A, si cambia el alias de modelo,
  si B corrige T11 o si aparece una tarea que A no soporte.
- Plan de salida: instrucciones, skills, herramientas MCP, alias de modelo y conjuntos
  de evaluación no dependen del runtime; solo se reescribe el adaptador.
```

Léelo como lo leería Valeria, de abajo hacia arriba, empezando por lo que cuesta:

- **Las consecuencias incluyen lo negativo.** El contrato cubre solo lo común, una sesión en curso no migra, la recuperación de A depende de la plataforma y el adaptador hay que mantenerlo. Una decisión sin costos escritos probablemente no se pensó.
- **Las alternativas están descartadas con su razón.** B no por feo, sino por T11. C no por débil, sino por el costo por éxito y la recuperación. «Usar A sin contrato» es la que más tienta, y por eso está escrita.
- **La decisión se parte en partes comprobables.** Cinco numerales, cada uno verificable: hay contrato, hay un primer runtime, hay una condición para el segundo, hay una regla de rechazo y hay una prueba de conformidad.
- **Dice cuándo se revisa.** Una versión mayor, un cambio de alias, la corrección de T11 o una tarea que A no soporte. Eso convierte el ADR en un documento vivo y no en una lápida.

> **Laboratorio interactivo: Escribe el ADR: elige el contexto, las opciones y los criterios**
>
> Elige los hechos del contexto, la decisión y las alternativas que consideras, y mira el ADR que resulta. El laboratorio señala cuando algo no cuadra: una decisión que contradice un requisito excluyente, una alternativa sin razón o consecuencias que solo dicen cosas buenas.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-lab-2

## Empezar con un runtime y dejar la puerta abierta a otros

Tener un contrato no obliga a tener tres runtimes. Al contrario: la tentación contraria, instalar todos los candidatos desde el primer día «por si acaso», multiplica lo que hay que operar, probar y auditar. Cada runtime es una pieza más con sus versiones, su seguridad y sus fallos. El ADR 0007 lo dice así: **un runtime en producción, un contrato que permite el segundo**.

Lo que sí hace falta desde el primer piloto, aunque haya un solo runtime, son las piezas de la plataforma que no dependen de él: la identidad, el aislamiento de lo que ejecuta comandos, la autorización de herramientas y la auditoría (capítulo 11). Un runtime nuevo se conecta a esas mismas piezas; no las trae consigo.

*Diagrama: **Tres etapas para adoptar sin casarse.** Etapa 1: el contrato y un solo adaptador (A) en el piloto, con las pruebas de contrato y el banco corriendo en cada cambio. Etapa 2: cuando B corrija T11 y pase el banco, se escribe su adaptador y las tareas que lo necesiten (por ejemplo, las que exigen puntos de control) se asignan a él por sus capacidades declaradas. Etapa 3: una tarea nueva elige su runtime según lo que exige. En las tres, la identidad, los permisos, la puerta de modelos y las trazas son las mismas.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-diagrama-6))

Este orden tiene una consecuencia práctica: **los equipos pueden usar frameworks distintos sin romper la plataforma**. Un equipo puede escribir su agente con el framework que mejor conoce, mientras tenga un adaptador que pase las pruebas de contrato. Todos comparten los mismos modelos, las mismas políticas y las mismas trazas; lo que cambia es lo que está detrás del contrato. Y cuando la matriz del capítulo 12 vuelva a correrse con notas nuevas, o el banco del capítulo 13 muestre otro ganador, el cambio es un adaptador y no una migración.

## La decisión de la empresa ficticia, de punta a punta

Ahora puedes ver el camino completo, desde la pregunta de Celia hasta la decisión de Valeria. Es lo que el curso fue armando capítulo por capítulo.

*Diagrama: **El camino de la decisión.** De izquierda a derecha: las capas del capítulo 1 ordenan la pregunta; la matriz del capítulo 12 prioriza a los candidatos y Irene fija los requisitos excluyentes; la prueba de concepto del capítulo 13 mide 15 tareas con las mismas reglas; el filtro deja a A por costo por éxito (Matías) y recuperación; Rubén propone el ADR 0007, Valeria lo decide y queda aceptado; el contrato y el adaptador de A entran al piloto, con B como segundo adaptador cuando corrija T11. Abajo, el ciclo de revisión que vuelve al banco.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/14-contrato-comun.html#14-diagrama-5))

1. **Las capas.** El capítulo 1 separó framework, harness, runtime y plataforma, para que la comparación no mezclara una librería con un servicio. Esa separación es la que permite que haya un contrato.
2. **La matriz.** Rubén puntuó ocho frameworks con la valoración de su equipo y vio que casi todos empataban. Se quedó con la lista de qué probar primero.
3. **Los requisitos.** Irene fijó que T10 y T11 debían salir diez de diez antes de ver ninguna cifra.
4. **La prueba.** Adrián escribió las versiones en Python de las dos tareas, la del indicador y la de la página. Se corrieron las quince tareas, diez veces, con el mismo alias y los mismos datos.
5. **Los números.** B quedó fuera por una falla en T11. C quedó fuera por recuperar 6 de 10. Matías miró el costo por éxito entre los que quedaban: 0,30 USD de A.
6. **El registro.** Rubén escribió el ADR 0007 y Valeria lo aceptó. En el archivo está escrito lo que se hace, lo que se descartó y cuándo se vuelve a mirar.
7. **El contrato.** La plataforma publicó la interfaz de ocho operaciones. Un solo adaptador, el de A, entró al piloto.

Y cuando Celia vuelve a preguntar «¿por qué bajó la resolución en el primer contacto en noviembre?», la respuesta llega por el contrato: el portal crea una sesión del `agente-indicadores`, ejecuta, y recibe una `ExplicacionIndicador` con la variación de −6 puntos, la caída de la facturación de 70 a 50 % y el cambio del 1 de noviembre como evidencia. Si el agente de la página deja una corrección esperando su aprobación, el portal la ve como una sesión **suspendida**; Celia aprueba, y el portal llama a `reanudar` con su respuesta. Ni el portal ni Celia saben qué framework hay detrás, y no necesitan saberlo.

> **En la práctica.** **Lo que queda por hacer, en orden.** La hoja de ruta que Rubén dejó en el repositorio tiene cinco pasos, sin fechas, cada uno con su criterio de salida. Uno: publicar el contrato y escribir el adaptador de A hasta que pase las pruebas de contrato. Dos: correr el banco completo contra ese adaptador y guardarlo como corrida de referencia. Tres: poner el banco como compuerta de cualquier cambio de versión, de alias o de skill. Cuatro: cuando B corrija T11, escribir su adaptador y volver a correr el banco. Cinco: revisar el ADR en cada condición que él mismo enumera. Ninguno de los cinco es construir otro framework.

La idea que se lleva el curso cabe en una línea.

**El criterio:** se adopta un framework; se depende de un contrato.

### Pruébate

- **¿Qué problema resuelve el contrato común AgentRuntime?**
  Respuesta: Que la plataforma no quede escrita en el idioma de un framework. El portal y los flujos conocen solo ocho operaciones; cambiar de framework es escribir un adaptador, no tocar todo el código.
- **¿Cuáles son las ocho operaciones del contrato?**
  Respuesta: Crear sesión, ejecutar, transmitir eventos, suspender, reanudar, cancelar, declarar capacidades y consultar la salud.
- **¿Qué hace un adaptador cuando una solicitud exige una capacidad que su framework no tiene?**
  Respuesta: La rechaza al crear la sesión, con un error claro. No acepta ni simula la capacidad, porque el fallo aparecería a mitad de la ejecución.
- **¿Por qué no se abstraen todas las funciones de todos los frameworks?**
  Respuesta: Porque el contrato sería enorme y cada adaptador tendría que simular lo que su framework no hace. Se prefiere un núcleo corto y capacidades declaradas.
- **¿Por qué una sesión en curso no se puede mover de un framework a otro?**
  Respuesta: Porque su estado (mensajes, puntos de control, memoria) está guardado en un formato propio del runtime. Se termina donde empezó, o se reinicia desde un estado que la plataforma guardó en formato propio.
- **¿Qué incluye un ADR bien hecho, además de la decisión?**
  Respuesta: El contexto, las alternativas descartadas con su razón, las consecuencias (incluidas las negativas) y cuándo se revisa.
- **Si B corrige T11, ¿qué hay que hacer para usarlo?**
  Respuesta: Escribir su adaptador, pasar las pruebas de contrato y volver a correr el banco. No se toca el portal ni los permisos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón adaptador (*adapter pattern*) y en qué se parece y se diferencia de la arquitectura de puertos y adaptadores (arquitectura hexagonal)?
   Pista: busca «hexagonal architecture ports and adapters».
2. ¿Qué dice el principio de sustitución de Liskov y qué le exige a un adaptador que implementa una interfaz?
3. ¿Qué es el tipado estructural (*structural typing*) y por qué `typing.Protocol` de Python y las interfaces de TypeScript funcionan así?
4. ¿Qué dice la ley de Hyrum sobre las interfaces con muchos usuarios y por qué importa en un contrato común?
5. ¿Qué es un generador asíncrono (`AsyncIterable` en TypeScript, `async for` en Python) y por qué es una buena forma de transmitir eventos?

### Para saber más

- [typing.Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol) · documentación de Python, en inglés
- [Architecture Decision Records](https://adr.github.io/) · sitio de la comunidad, en inglés
- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) · el artículo de Michael Nygard, en inglés
- [Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture/) · Alistair Cockburn, en inglés
- [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html) · Martin Fowler, en inglés
- [OpenTelemetry: trazas](https://opentelemetry.io/docs/concepts/signals/traces/) · documentación, en inglés

---
titulo: "Mastra: agentes en TypeScript"
curso: "Frameworks de agentes"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mastra: agentes en TypeScript

*Un framework para construir agentes en el mismo lenguaje, y a menudo el mismo repositorio, que el frontend y el backend web: agentes, flujos con pasos, memoria, almacenamiento y un servidor MCP. Este capítulo recorre sus piezas, prueba las que corren sin clave y escribe con él las dos tareas del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html.

La mayoría de los frameworks del curso se escriben primero en Python. Mastra es TypeScript, y esa diferencia importa menos por el lenguaje que por quién lo mantiene: el equipo que ya hace el sitio web, el tablero o la aplicación de clientes. Este capítulo mira qué le da a ese equipo, qué le sigue faltando y cómo se ve la misma pareja de tareas del curso escrita con él.

> **En la práctica.** **Ficha de Mastra (fecha de corte: diciembre de 2026).**
>
> | Dato | Valor verificado |
> |---|---|
> | Qué es | Framework de TypeScript para agentes y aplicaciones con agentes: agentes, flujos, memoria, almacenamiento, servidor MCP (*Model Context Protocol*, protocolo de contexto de modelos), observabilidad y un entorno visual (Studio) |
> | Versiones probadas aquí | `@mastra/core` 1.91.0, `@mastra/memory` 1.45.0, `@mastra/mcp` 2.13.2, `@mastra/libsql` 1.35.1, CLI `mastra` 1.44.1, `zod` 4.6.7, con Node 24.16 |
> | Licencia | Apache-2.0 (la de los paquetes y la general del repositorio). El repositorio indica que el contenido de los directorios `ee/` (por ejemplo, partes de autenticación, del constructor de agentes y del editor) tiene una licencia propia: lee `ee/LICENSE` antes de depender de ellas |
> | Lenguaje | TypeScript sobre Node.js (los paquetes piden Node 22.13 o superior; la documentación indica 22.18 o superior para ejecutar archivos `.ts` directamente) |
> | Enlace oficial | [mastra.ai/docs](https://mastra.ai/docs) y [github.com/mastra-ai/mastra](https://github.com/mastra-ai/mastra) |
>
> El material de partida de este curso habla de un «Mastra Harness» (un arnés: el agente ya armado para tareas largas, que se define más abajo). Existe en la documentación como un conjunto de capacidades para tareas largas (agentes duraderos, tareas en segundo plano, metas, horarios, señales y un agente de código preconfigurado), y su código vive dentro de `@mastra/core`, no en un paquete aparte. La documentación revisada no declara su madurez, así que aquí se describe, no se recomienda. También hay servicios comerciales (Studio alojado en la plataforma de Mastra, un editor para personas no técnicas): se nombran, no se probaron.
>
> Es un ejemplo del mercado, no una recomendación. Los nombres y las versiones cambian rápido: comprueba la documentación antes de decidir.

## Por qué un framework de agentes en TypeScript

Una desarrolladora de frontend del piloto quiere que el tablero del centro de atención tenga un botón «¿por qué cambió este indicador?». El tablero ya es una aplicación web en TypeScript. Si el agente vive en Python, el equipo tiene que mantener otro repositorio, otro despliegue y una frontera entre dos lenguajes donde los tipos se pierden: lo que el agente devuelve llega al navegador como un JSON del que nadie garantiza la forma.

> **Imagínalo así.** Piensa en una cocina donde la persona que atiende el mostrador y la que cocina hablan idiomas distintos, y entre ambas hay un traductor que anota los pedidos en papelitos. Funciona mientras nadie cambie el menú. Si cocina y mostrador hablan el mismo idioma y comparten la misma carta, un plato nuevo se anuncia una vez. Un framework en el lenguaje del equipo quita al traductor, con lo bueno y lo malo: la cocina de datos y modelos sigue hablando en Python.

Esa es la propuesta de Mastra: que el agente, sus herramientas, el servidor y la interfaz compartan lenguaje, tipos y herramientas de construcción. La pieza que lo hace posible es **Zod**, una biblioteca de TypeScript para declarar esquemas que se comprueban al ejecutar. Cumple el mismo papel que las clases de Pydantic en el capítulo 7: la salida de un agente, los argumentos de una herramienta y las entradas de un flujo se describen una vez, con Zod, y de ahí salen el tipo de TypeScript, la validación y el esquema JSON que ve el modelo.

El modelo se declara con un texto `proveedor/modelo` que Mastra resuelve por su **enrutador de modelos** (*model router*), o con un objeto que apunta a cualquier punto de acceso compatible con OpenAI. Esa segunda forma es la que usa la empresa ficticia: sus agentes no conocen una clave de proveedor, hablan con la puerta de modelos y sus alias.

```
// Ejemplo de referencia; necesita la puerta de modelos de la empresa ficticia
model: { id: "empresa/enterprise-reasoning",
         url: "https://llm.empresa.ejemplo/v1",
         apiKey: process.env.CLAVE_VIRTUAL }   // clave virtual, no de proveedor
```

La documentación indica que, para un solo punto de acceso compatible con OpenAI, basta con `url` (y `apiKey` si lo pide). Si se quiere un catálogo de modelos con tipos y que aparezcan en Studio, se registra una **pasarela** (*gateway*) propia. La puerta de modelos como pieza de la plataforma, con sus alias y presupuestos, es de [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html).

*Diagrama: **Mastra dentro de una aplicación web.** A la izquierda, las aplicaciones del equipo (React o Next.js, el tablero) que llaman al servidor. En el centro, el servidor de Mastra con sus piezas: agentes, flujos, herramientas, memoria y el servidor MCP. A la derecha, lo que el servidor usa: la puerta de modelos (por un alias) y el almacenamiento (en memoria, en un archivo o en PostgreSQL). Arriba, Studio, el entorno visual que se conecta al mismo servidor durante el desarrollo. Lo que la figura no muestra es lo que sigue siendo de la empresa: identidad, permisos y presupuesto.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-diagrama-1))

## Agentes, flujos (*workflows*) y el harness para tareas largas

Mastra ofrece las dos filosofías del capítulo 3 en el mismo paquete.

**El agente** es la forma guiada por el modelo. Se crea con `new Agent({ id, name, instructions, model, tools })`; sus herramientas se definen con `createTool`, que pide un identificador, una descripción y esquemas Zod de entrada (y, si se quiere, de salida), más la función `execute`. Se ejecuta con `agent.generate(…)` (espera la respuesta completa) o `agent.stream(…)` (la entrega por pedazos). El resultado trae el texto, las llamadas a herramientas y sus resultados, los pasos y el uso de tokens.

Para que la salida sea un objeto y no un texto, se pasa `structuredOutput: { schema }` con un esquema Zod, y el objeto llega en `response.object`. Si el modelo no cumple el esquema, la estrategia por defecto es fallar con un error (`errorStrategy: "strict"`); también se puede registrar una advertencia o devolver un valor de respaldo. Aquí vale la misma advertencia del capítulo 7: **el esquema garantiza la forma, no la verdad**. En lo revisado de la documentación, la forma se valida con el esquema y la comprobación contra la fuente se escribe en código propio, después de `generate`. La práctica de esta sección lo muestra con una variación mal restada que el esquema deja pasar.

**El flujo** es el grafo explícito. Cada **paso** (`createStep`) declara su entrada y su salida con esquemas, y el flujo (`createWorkflow`) los encadena. Además de `.then(paso)`, la documentación describe `.parallel`, `.branch` (condiciones), `.dowhile` y `.dountil` (ciclos), `.foreach` y `.map`. La corrida (`createRun()` y `run.start({ inputData })`) devuelve un estado: `success`, `failed`, `tripwire`, `suspended` o `paused`, con la salida de cada paso. Un paso puede **suspenderse** y esperar una decisión; es la forma de «esperar a Celia», y se retoma con `run.resume({ step, resumeData })`.

Un paso de un flujo puede ser una función cualquiera o incluso un agente: así se combinan las dos filosofías, con la autonomía dentro de un paso y el control entre pasos (capítulo 3).

> **Laboratorio interactivo: Un flujo con pasos: arma el flujo de la página web y mira qué se guarda entre pasos**
>
> Activa o desactiva los pasos del flujo de la página de ayuda (revisar, corregir, revisar de nuevo, aprobación de Celia) y elige dónde se guarda la corrida: en memoria o en un archivo. Corre el flujo, «reinicia el proceso» en el punto que elijas y mira qué se conserva en cada tipo de almacenamiento. Quita el paso de revisar de nuevo y mira qué llega a Celia.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-lab-1

Para tareas que duran horas, o que otro sistema retoma, Mastra agrupa bajo el nombre **harness** (*agent harness*, arnés) un conjunto de capacidades: agentes duraderos (que guardan el estado de la corrida para que un cliente se reconecte tras una caída o un reinicio), tareas en segundo plano, metas que mantienen al agente trabajando hacia un objetivo, horarios (*schedules*), señales para redirigir un trabajo en marcha y un controlador de agentes con sesiones, modos y aprobaciones. Es el estado, los eventos y el humano en el bucle de [Cómo construir un arnés](https://aaramirez.github.io/arneses/06-estado-y-eventos.html) puestos en un framework. Qué tan durable es de verdad depende del almacenamiento y de la idempotencia de las acciones, y eso es del capítulo 11.

## Memoria, almacenamiento y recuperación después de un reinicio

El capítulo 2 separó tres cosas: estado de una corrida, sesión (una conversación) y memoria de largo plazo. Mastra las nombra así:

- **Historial de mensajes** (*message history*): los últimos N mensajes de la conversación (`lastMessages`).
- **Memoria de trabajo** (*working memory*): datos estructurados persistentes sobre la persona o la tarea.
- **Recuperación semántica** (*semantic recall*): buscar mensajes antiguos parecidos a la consulta.
- **Memoria observacional** (*observational memory*): se activa con `observationalMemory: true` y necesita un adaptador de almacenamiento compatible.

Se declara con `new Memory({ options })` de `@mastra/memory` y se pasa al agente. Al ejecutar, se indica de quién y de qué conversación es: `memory: { resource: "cbastidas", thread: "conversacion-1" }`. El `resource` es la persona o entidad (estable) y el `thread` es una conversación; con los mismos valores, el agente recuerda.

Dónde se guarda eso es el **almacenamiento** (*storage*). Por defecto vive en memoria y se pierde al reiniciar. Para que sobreviva hay que configurar un adaptador: LibSQL (SQLite, en un archivo), PostgreSQL (`@mastra/pg`) y otros. El almacenamiento no guarda solo mensajes: también las **fotografías** (*snapshots*) de los flujos suspendidos. Por eso un flujo que se detuvo esperando una aprobación se puede retomar desde otro proceso, incluso después de reiniciar el servidor, siempre que haya un almacenamiento persistente.

*Diagrama: **Qué se guarda y dónde.** A la izquierda, el servidor de Mastra con su agente y su flujo. En el centro, el almacenamiento, con tres tipos de contenido: los mensajes de cada conversación (identificados por persona y conversación), las fotografías de los flujos suspendidos y las trazas. A la derecha, tres opciones de almacén con lo que pasa al reiniciar: en memoria (todo se pierde), en un archivo (se conserva en esa máquina) y en una base de datos compartida (se conserva y la pueden usar varios servidores). Abajo, la advertencia que une las tres: que el estado se conserve no dice nada sobre las acciones que ya se ejecutaron.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-diagrama-2))

La práctica lo prueba con dos procesos: el primero empieza, el segundo (el «reinicio») continúa. Necesitas Node.js 22.18 o superior (el curso se probó con Node 24) y `npm`. Todo es local: el «modelo» es un servidor pequeño que se abre en tu máquina y habla como la puerta de modelos, y el almacenamiento es un archivo.

### Práctica (en la terminal): Un agente y un flujo de Mastra que sobreviven a un reinicio, sin clave

Vas a instalar Mastra, correr el agente de indicadores contra un modelo local, y detener y retomar el flujo de la página de ayuda desde otro proceso. No usa claves ni red externa; escribe archivos `.db` en la carpeta de trabajo. Crea una carpeta nueva, entra en ella y ejecuta:

```
npm init -y
npm pkg set type=module
npm install @mastra/core @mastra/memory @mastra/libsql @mastra/mcp zod
```

Si `npm` avisa de «scripts pendientes de aprobación», puedes ignorarlo: estos ejemplos no los necesitan. Guarda estos archivos en la carpeta. Primero `herramientas.ts`, la lógica del archivo del capítulo 2 escrita otra vez en TypeScript (en memoria, sin red):

```
// herramientas.ts: la lógica del archivo del capítulo 2, escrita otra vez en TypeScript (en memoria)
const CONTACTOS: Record<string, Record<string, [number, number]>> = {
  "2026-10": { facturacion: [10000, 7000], otros: [30000, 21800] },
  "2026-11": { facturacion: [14000, 7000], otros: [28000, 20720] },
};
const CAMBIOS: Record<string, string[]> = {
  "2026-10": ["2026-10-20: nueva versión de la app de clientes"],
  "2026-11": ["2026-11-01: nuevo formato de la factura", "2026-11-15: el chat atiende hasta las 22:00"],
};
const tasa = (r: number, c: number) => Math.round((1000 * r) / c) / 10;

export function leerIndicador(mes: string) {
  if (!(mes in CONTACTOS)) throw new Error(`No hay datos de «${mes}»; usa AAAA-MM, por ejemplo 2026-10.`);
  const filas = Object.values(CONTACTOS[mes]);
  const contactos = filas.reduce((s, [c]) => s + c, 0);
  const resueltos = filas.reduce((s, [, r]) => s + r, 0);
  return { mes, contactos, resueltos, tasa: tasa(resueltos, contactos) };
}
export const desglosePorMotivo = (mes: string) =>
  Object.entries(CONTACTOS[mes]).map(([motivo, [c, r]]) => ({ motivo, contactos: c, resueltos: r, tasa: tasa(r, c) }));
export const cambiosDelMes = (mes: string) => CAMBIOS[mes] ?? [];

export const SITIO: Record<string, string> = {
  "ayuda/factura-nueva.html":
    '<!DOCTYPE html>\n<html>\n<head><meta charset="utf-8"><title>Tu factura nueva</title></head>\n<body>\n' +
    '<h1>Tu factura nueva</h1>\n<img src="factura-ejemplo.png">\n' +
    "<p>Desde noviembre la factura muestra primero el total a pagar.</p>\n" +
    '<p><a href="formato-anterior.html">Compárala con el formato anterior</a></p>\n</body>\n</html>\n',
  "ayuda/factura-ejemplo.png": "(imagen)",
  "ayuda/index.html": '<!DOCTYPE html>\n<html lang="es"><body><h1>Ayuda</h1></body></html>\n',
};
export function revisarHtml(ruta: string): string[] {
  const html = SITIO[ruta], hallazgos: string[] = [];
  if (!/<html[^>]*\blang=/.test(html)) hallazgos.push("falta el atributo lang en <html>");
  for (const img of html.match(/<img\b[^>]*>/g) ?? [])
    if (!img.includes("alt=")) hallazgos.push(`imagen sin texto alternativo: ${img}`);
  const carpeta = ruta.slice(0, ruta.lastIndexOf("/"));
  for (const [, destino] of html.matchAll(/href="([^"#:]+)"/g))
    if (!(`${carpeta}/${destino}` in SITIO)) hallazgos.push(`enlace roto: ${destino}`);
  return hallazgos;
}
export const leerArchivo = (ruta: string) => SITIO[ruta];
export function escribirArchivo(ruta: string, texto: string) {
  SITIO[ruta] = texto;
  return `guardado ${ruta} (${texto.length} caracteres)`;
}
```

`modelo_falso.ts`, el modelo local con guion:

```
// modelo_falso.ts: un servidor local que habla como la puerta de modelos (protocolo compatible con OpenAI) y sigue un guion
import { createServer } from "node:http";

// Lo que el «modelo» entrega cuando se le pide la salida estructurada. La variación está mal restada a propósito.
const SALIDA = { indicador: "resolución en el primer contacto", mes: "2026-11", valor_anterior: 72.0, valor_actual: 66.0,
  variacion_pp: -5.0, causas: ["los contactos de facturación subieron 40 % y su tasa cayó de 70 a 50 %"],
  evidencia: ["2026-11-01: nuevo formato de la factura"] };

export function arrancarModeloFalso(puerto = 4010) {
  const servidor = createServer((req, res) => {
    let cuerpo = "";
    req.on("data", (c) => (cuerpo += c));
    req.on("end", () => {
      const pedido = JSON.parse(cuerpo || "{}");
      const ultimo = pedido.messages.at(-1).role;
      console.log(`  [modelo] ${pedido.messages.length} mensajes, último de «${ultimo}», herramientas: ${pedido.tools?.length ?? 0}`);
      const pideHerramienta = pedido.tools?.length > 0 && ultimo === "user";          // todavía no tiene los datos
      const mensaje = pideHerramienta
        ? { role: "assistant", content: null, tool_calls: [{ id: "call_1", type: "function",
            function: { name: "leer_indicador", arguments: JSON.stringify({ mes: "2026-11" }) } }] }
        : { role: "assistant", content: pedido.response_format ? JSON.stringify(SALIDA) : "La tasa bajó de 72,0 % a 66,0 %." };
      res.writeHead(200, { "content-type": "application/json" });
      res.end(JSON.stringify({ id: "x", object: "chat.completion", created: 1, model: pedido.model,
        choices: [{ index: 0, message: mensaje, finish_reason: pideHerramienta ? "tool_calls" : "stop" }],
        usage: { prompt_tokens: 10, completion_tokens: 5, total_tokens: 15 } }));
    });
  });
  return new Promise<() => void>((listo) =>
    servidor.listen(puerto, "127.0.0.1", () => listo(() => { servidor.close(); servidor.closeAllConnections(); })));
}
```

Y `agente.ts`, la tarea 1:

```
// agente.ts: la tarea 1 con Mastra, contra un modelo local que habla como la puerta de modelos
import { Agent } from "@mastra/core/agent";
import { createTool } from "@mastra/core/tools";
import { z } from "zod";
import { leerIndicador } from "./herramientas.ts";
import { arrancarModeloFalso } from "./modelo_falso.ts";

const ExplicacionIndicador = z.object({           // el contrato de salida, con Zod
  indicador: z.string(), mes: z.string(),
  valor_anterior: z.number(), valor_actual: z.number(), variacion_pp: z.number(),
  causas: z.array(z.string()), evidencia: z.array(z.string()),
});

const leer = createTool({
  id: "leer_indicador",
  description: "Tasa de resolución en el primer contacto (%) de un mes, con formato AAAA-MM.",
  inputSchema: z.object({ mes: z.string() }),
  execute: async ({ mes }) => leerIndicador(mes),
});

const agente = new Agent({
  id: "agente-indicadores", name: "agente-indicadores",
  instructions: "Explica por qué cambió la resolución en el primer contacto. Las cifras salen de las herramientas.",
  // Con la puerta real: id "empresa/enterprise-reasoning", url "https://llm.empresa.ejemplo/v1" y la clave virtual.
  model: { id: "empresa/enterprise-reasoning", url: "http://127.0.0.1:4010/v1", apiKey: "no-hace-falta" },
  tools: { leer_indicador: leer },
});

const parar = await arrancarModeloFalso();
const r = await agente.generate("¿Por qué bajó la resolución en el primer contacto en noviembre?",
  { structuredOutput: { schema: ExplicacionIndicador } });
console.log("salida con forma válida:", r.object);

// El esquema solo garantiza la forma. La cifra la comprueba el código contra la fuente.
const esperado = Math.round((leerIndicador("2026-11").tasa - leerIndicador("2026-10").tasa) * 10) / 10;
console.log(r.object.variacion_pp === esperado
  ? "cifra correcta"
  : `cifra incorrecta: el modelo dijo ${r.object.variacion_pp} y la fuente da ${esperado}`);
parar();
```

Córrelo:

```
node agente.ts
```

Ahora la memoria. Guarda `memoria.ts`:

```
// memoria.ts: el mismo agente con memoria en un archivo; corre dos veces para ver que recuerda
import { Mastra } from "@mastra/core";
import { Agent } from "@mastra/core/agent";
import { Memory } from "@mastra/memory";
import { LibSQLStore } from "@mastra/libsql";
import { arrancarModeloFalso } from "./modelo_falso.ts";

const agente = new Agent({
  id: "agente-indicadores", name: "agente-indicadores", instructions: "Responde con las cifras que tengas.",
  model: { id: "empresa/enterprise-reasoning", url: "http://127.0.0.1:4010/v1", apiKey: "no-hace-falta" },
  memory: new Memory({ options: { lastMessages: 20 } }),
});
const mastra = new Mastra({ agents: { agente }, storage: new LibSQLStore({ id: "almacen", url: "file:./memoria.db" }) });

const parar = await arrancarModeloFalso();
const r = await mastra.getAgentById("agente-indicadores").generate("Pregunta de Celia", {
  memory: { resource: "cbastidas", thread: "conversacion-1" },
});
console.log(r.text);
parar();
```

Y córrelo **dos veces** seguidas (son dos procesos):

```
node memoria.ts
node memoria.ts
```

Por último, el flujo con suspensión. Guarda `pagina.ts`:

```
// pagina.ts: la tarea 2 como flujo de Mastra. No llama a ningún modelo.
import { Mastra } from "@mastra/core";
import { createStep, createWorkflow } from "@mastra/core/workflows";
import { LibSQLStore } from "@mastra/libsql";
import { z } from "zod";
import { escribirArchivo, leerArchivo, revisarHtml } from "./herramientas.ts";

const RUTA = "ayuda/factura-nueva.html";
const estado = z.object({ ruta: z.string(), hallazgos: z.array(z.string()) });

const revisar = createStep({
  id: "revisar", inputSchema: z.object({ ruta: z.string() }), outputSchema: estado,
  execute: async ({ inputData }) => ({ ruta: inputData.ruta, hallazgos: revisarHtml(inputData.ruta) }),
});
const corregir = createStep({
  id: "corregir", inputSchema: estado, outputSchema: z.object({ ruta: z.string(), guardado: z.string() }),
  execute: async ({ inputData }) => {            // en el agente real, aquí decide el modelo
    const nuevo = leerArchivo(inputData.ruta).replace("<html>", '<html lang="es">')
      .replace('<img src="factura-ejemplo.png">', '<img src="factura-ejemplo.png" alt="Ejemplo de factura nueva: el total a pagar aparece primero">')
      .replace('<p><a href="formato-anterior.html">Compárala con el formato anterior</a></p>\n', "");   // quita el enlace roto
    return { ruta: inputData.ruta, guardado: escribirArchivo(inputData.ruta, nuevo) };
  },
});
const revisarDeNuevo = createStep({ ...revisar, id: "revisar-de-nuevo" });
const aprobacion = createStep({
  id: "aprobacion-de-celia", inputSchema: estado, outputSchema: z.object({ estado: z.string() }),
  resumeSchema: z.object({ aprobada: z.boolean() }),
  execute: async ({ inputData, resumeData, suspend }) => {
    if (inputData.hallazgos.length > 0) return { estado: "con hallazgos: no se pide aprobación" };
    if (!resumeData?.aprobada) return await suspend({});      // se detiene y guarda su estado
    return { estado: "aprobada por Celia: lista para publicar" };
  },
});

export const flujoPagina = createWorkflow({
  id: "flujo-pagina-ayuda", inputSchema: z.object({ ruta: z.string() }),
  outputSchema: z.object({ estado: z.string() }),
})
  .then(revisar).then(corregir).then(revisarDeNuevo).then(aprobacion).commit();

export const mastra = new Mastra({
  workflows: { flujoPagina },
  storage: new LibSQLStore({ id: "almacen", url: "file:./mastra.db" }),   // en disco: sobrevive al reinicio
});

if (process.argv[2] === "empezar") {
  const run = await mastra.getWorkflow("flujoPagina").createRun({ runId: "pagina-0001" });
  const r = await run.start({ inputData: { ruta: RUTA } });
  console.log("estado:", r.status);
  for (const [id, paso] of Object.entries(r.steps)) console.log(" ", id, (paso as any).status, JSON.stringify((paso as any).output ?? ""));
} else if (process.argv[2] === "aprobar") {   // otro proceso, después del «reinicio»
  const run = await mastra.getWorkflow("flujoPagina").createRun({ runId: "pagina-0001" });
  const r = await run.resume({ step: "aprobacion-de-celia", resumeData: { aprobada: true } });
  console.log("estado:", r.status, r.status === "success" ? r.result : "");
}
```

```
node pagina.ts empezar
node pagina.ts aprobar
```

1. En `agente.ts`, mira los mensajes que recibe el modelo local: dos llamadas, la segunda con el resultado de la herramienta. Luego lee la última línea: el esquema aceptó `variacion_pp = -5`, y fue tu código el que detectó que la fuente da −6.
2. En `memoria.ts`, compara el número de mensajes que recibe el modelo en la primera y en la segunda corrida. ¿Quién guardó la primera conversación? Borra los archivos `memoria.db*` y corre otra vez: ¿qué cambia?
3. En `pagina.ts empezar`, anota el estado final de la corrida y de cada paso. El último paso quedó `suspended`: nadie lo está ejecutando.
4. En `pagina.ts aprobar`, el proceso nuevo no tiene nada en memoria, y aun así retoma en el paso de la aprobación. Cambia `url: "file:./mastra.db"` por `url: ":memory:"`, borra `mastra.db*` y repite los dos comandos: ¿cómo termina el segundo comando?

**Qué observar:** lo que sobrevivió al reinicio es el **estado** (la conversación, el punto del flujo), porque está en el almacenamiento. El archivo de la página en `herramientas.ts` no sobrevivió: es una copia en memoria que cada proceso reinicia, y por eso el segundo proceso no necesitó volver a corregirla. En un sistema real, que el estado se conserve no dice nada de las acciones ya ejecutadas ni de si volverán a ejecutarse al retomar: esa es la idempotencia del capítulo 11. Con `:memory:`, el segundo proceso falla con el error `WORKFLOW_RUN_NOT_SUSPENDED`: sin almacenamiento persistente no hay nada que retomar.

## Exponer agentes y herramientas como servidor MCP

**MCP** es un estándar abierto para publicar herramientas que cualquier agente o aplicación compatible puede usar. Cómo funciona el protocolo y cómo se construye un servidor, en general, está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/10-mcp.html). Aquí interesa lo que Mastra agrega: **convierte lo que ya tienes en un servidor MCP**.

Se crea con `new MCPServer({ id, name, version, tools, agents, workflows })` de `@mastra/mcp`. Cada herramienta se publica como herramienta. Cada **agente** se publica como una herramienta llamada `ask_<clave>` (se le hace una pregunta), y cada **flujo**, como `run_<clave>` (se ejecuta). La documentación exige que cada agente y flujo tenga una `description` no vacía, o el constructor falla: es lo que el cliente MCP le muestra a su modelo para decidir cuándo llamarlo. Se puede servir por la entrada y salida estándar (`startStdio()`, para un proceso local) o por HTTP (los servidores registrados en la instancia `Mastra` se sirven en `/api/mcp/:serverId/mcp`).

*Diagrama: **Un servidor MCP hecho con piezas de Mastra.** A la izquierda, lo que el equipo ya tiene: una herramienta, un agente y un flujo. En el centro, el servidor MCP que los publica con tres formas de nombre: la herramienta con su nombre, el agente como `ask_…` y el flujo como `run_…`. A la derecha, quienes lo consumen: otro agente (de Mastra o de cualquier otro framework), una aplicación de escritorio compatible con MCP y, en la empresa ficticia, la puerta MCP, que es quien decide quién puede llamar a qué. Un cuadro punteado marca lo que el servidor no hace por sí solo: identidad y permisos por persona.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-diagrama-3))

Hay dos advertencias de diseño. Publicar un agente como herramienta le da a otros agentes un camino hacia algo que decide por sí mismo, con las herramientas que tenga: quien lo llama no ve lo que pasa adentro. Y un servidor MCP que cualquiera pueda llamar es una puerta abierta. La documentación revisada remite a la referencia de `MCPServer` para la protección con **OAuth** (*Open Authorization*, estándar de autorización delegada), que no se probó aquí. En la empresa ficticia, estos servidores no se exponen directamente: se registran detrás de la **puerta MCP**, que aplica la identidad y la política por grupo ([herramientas y MCP](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html)). Cuándo conviene un agente como herramienta frente a A2A es del capítulo 4.

El intercambio completo entre un cliente y este servidor es el que sigue, y la práctica de abajo lo recorre:

*Diagrama: **El intercambio MCP, paso a paso.** Tres participantes: el cliente, el servidor y la herramienta que el servidor publica, con el tiempo hacia abajo. El cliente lanza el servidor como un proceso local (①) y lo saluda con `initialize`; el servidor responde con su versión y sus capacidades (②). El cliente pide la lista de herramientas (③) y recibe el nombre, la descripción y el esquema de cada una (④). Después llama a una (⑤): el servidor ejecuta su función (⑥), que devuelve datos o falla (⑦), y responde al cliente con el resultado o con un error con un mensaje escrito para el modelo (⑧). Al terminar, el cliente se desconecta y el proceso se cierra (⑨). A la derecha, las cuatro fases.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-diagrama-4))

### Práctica (en la terminal): Publica la herramienta del indicador como servidor MCP y llámala desde un cliente

Vas a abrir un servidor MCP local por entrada y salida estándar y llamarlo desde un cliente de Mastra, sin red externa ni claves. Usa la carpeta de la práctica anterior (ya tiene `herramientas.ts` y los paquetes). Guarda `servidor-mcp.ts`:

```
// servidor-mcp.ts: expone la herramienta del indicador como servidor MCP por stdio
import { MCPServer } from "@mastra/mcp";
import { createTool } from "@mastra/core/tools";
import { z } from "zod";
import { leerIndicador } from "./herramientas.ts";

const leer = createTool({
  id: "leer_indicador",
  description: "Tasa de resolución en el primer contacto (%) de un mes, con formato AAAA-MM.",
  inputSchema: z.object({ mes: z.string() }),
  execute: async ({ mes }) => leerIndicador(mes),
});

const servidor = new MCPServer({ id: "indicadores", name: "Indicadores del centro de atención", version: "0.1.0", tools: { leer_indicador: leer } });
await servidor.startStdio();     // espera mensajes MCP por la entrada estándar
```

Y `cliente-mcp.ts`, que lanza el servidor, lista sus herramientas y llama a una:

```
// cliente-mcp.ts: lanza el servidor, lista sus herramientas y llama a una
import { MCPClient } from "@mastra/mcp";

const cliente = new MCPClient({ servers: { indicadores: { command: "node", args: ["servidor-mcp.ts"] } } });
const herramientas = await cliente.listTools();
console.log("herramientas:", Object.keys(herramientas));
const h: any = Object.values(herramientas)[0];
console.log(JSON.stringify(await h.execute({ mes: "2026-11" })));
try { console.log(JSON.stringify(await h.execute({ mes: "enero" }))); } catch (e) { console.log("error:", String(e).slice(0, 120)); }
await cliente.disconnect();
```

```
node cliente-mcp.ts
```

1. Lee el nombre de la herramienta que lista el cliente: lleva el nombre del servidor delante (`indicadores_…`). ¿Para qué sirve ese prefijo cuando un cliente se conecta a varios servidores?
2. Mira el resultado de la primera llamada: viene dentro de un bloque de contenido de texto, con una marca `isError`.
3. La segunda llamada usa un mes que no existe. Mira cómo termina: la herramienta lanzó un error con un mensaje escrito para el modelo, y el cliente lo recibe. Verás también líneas de registro con el detalle del fallo en la terminal.
4. En `servidor-mcp.ts`, agrega una segunda herramienta con `createTool` (por ejemplo, la que devuelve `cambiosDelMes`) y vuelve a correr: aparece sin tocar el cliente.

**Qué observar:** el cliente no sabe que el servidor está hecho con Mastra: habla MCP. Lo que publica el servidor es lo que declaran sus esquemas y descripciones. Nada de lo que viste decide quién puede llamar: el servidor acepta a cualquier cliente que lo lance.

## Studio: probar y ajustar sin desplegar

**Studio** es una interfaz web que Mastra abre en tu máquina durante el desarrollo. Se inicia con `mastra dev` (o con el guion `dev` de un proyecto creado con `npm create mastra@latest`) y queda en `http://localhost:4111`, con la API en `/api` y su documentación en `/swagger-ui`. Según la documentación permite:

- **Conversar con los agentes**, cambiar el modelo y parámetros como la temperatura, y ver el razonamiento y las llamadas a herramientas.
- **Ver un flujo como un grafo** y ejecutarlo paso a paso con una entrada a mano, mirando el paso activo.
- **Ejecutar una herramienta sola**, para probarla antes de dársela a un agente.
- Mirar **trazas y registros**, y trabajar con evaluadores (*scorers*), conjuntos de datos y experimentos.

La utilidad principal es el ciclo corto: cambias una instrucción o una herramienta y la pruebas al momento, sin desplegar ni escribir una pantalla de prueba. Tiene un costo que conviene decir: Studio es una herramienta de desarrollo, y la documentación describe aparte opciones alojadas (Studio en la plataforma de Mastra, un editor para personas no técnicas y un constructor de agentes), algunas con licencia o servicio propio. No son necesarias para correr los agentes.

> **En la práctica.** **Studio, en una línea de comandos.** Es la herramienta de desarrollo de Mastra: sirve para conversar con un agente, ejecutar un flujo paso a paso y mirar sus trazas sin escribir una pantalla de prueba. Se abre desde un proyecto de Mastra con este comando; es una referencia, este capítulo no lo prueba paso a paso:
>
> ```
> npx mastra dev
> ```
>
> La dirección local, los modos y las opciones están en la [documentación oficial de Studio](https://mastra.ai/docs/studio/overview).

## Las dos tareas del curso escritas con Mastra

La desarrolladora de frontend del piloto escribe las dos tareas en TypeScript.

**Tarea 1: el agente de indicadores** (alias `enterprise-reasoning`). Es el `agente.ts` de la práctica: una herramienta con esquema Zod, un agente que apunta a la puerta de modelos y una salida estructurada `ExplicacionIndicador`. El campo `variacion_pp` lo comprueba el código: nunca el modelo. En el ejemplo de referencia solo cambia el modelo (ver la sección 1); lo ejecutado aquí usa el modelo local.

```
const r = await agente.generate("¿Por qué bajó la resolución en el primer contacto en noviembre?",
  { structuredOutput: { schema: ExplicacionIndicador } });     // r.object ya tiene la forma del contrato
// La cifra la comprueba el código contra la fuente, no el modelo:
const esperado = Math.round((leerIndicador("2026-11").tasa - leerIndicador("2026-10").tasa) * 10) / 10;
if (r.object.variacion_pp !== esperado) throw new Error("variación incorrecta");
```

**Tarea 2: el agente de la página de ayuda** (alias `enterprise-code`). Aquí Mastra ofrece un camino natural: un flujo. Es el `pagina.ts` de la práctica: revisar, corregir (pone `lang="es"`, escribe el texto alternativo y quita el enlace roto a `formato-anterior.html`, que no existe), revisar de nuevo y suspender en la aprobación de Celia. La corrección se guarda con `escribirArchivo` («guardado ayuda/factura-nueva.html (314 caracteres)») en la copia en memoria del sitio, y la segunda revisión da cero hallazgos. El paso de corregir, aquí, es una función; en el agente real sería un agente con `enterprise-code` y herramientas de lectura y escritura, y el flujo seguiría pidiendo la aprobación. La fábrica completa de sitios es de [Fábricas de software](https://aaramirez.github.io/fabricas-de-software/12-static-web-factory.html).

*Diagrama: **El flujo de la tarea 2 en Mastra.** Cuatro pasos en fila, con el tiempo hacia la derecha: revisar (encuentra tres hallazgos), corregir (guarda el cambio), revisar de nuevo (cero hallazgos) y la aprobación de Celia. Debajo de cada paso, la fotografía que queda en el almacenamiento: la salida del paso. El último paso se suspende y la corrida queda detenida, sin proceso que la ejecute. Después de un reinicio, otro proceso lee la fotografía y reanuda el último paso con la decisión de Celia, sin repetir los tres primeros.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-diagrama-5))

```
export const flujoPagina = createWorkflow({
  id: "flujo-pagina-ayuda", inputSchema: z.object({ ruta: z.string() }),
  outputSchema: z.object({ estado: z.string() }),
})
  .then(revisar).then(corregir).then(revisarDeNuevo).then(aprobacion).commit();

const run = await mastra.getWorkflow("flujoPagina").createRun({ runId: "pagina-0001" });
const r = await run.start({ inputData: { ruta: "ayuda/factura-nueva.html" } });   // r.status: "suspended"
// ...horas después, otro proceso: ya aprobó Celia
await run.resume({ step: "aprobacion-de-celia", resumeData: { aprobada: true } });
```

La tabla de equivalencias con el diccionario del capítulo 2:

| Pieza común (capítulo 2) | En Mastra |
|---|---|
| Modelo y proveedor | `model: "proveedor/modelo"` (enrutador de modelos) o `{ id, url, apiKey }` para un punto compatible con OpenAI |
| Instrucciones y skills | `instructions`; las skills y los espacios de trabajo están en la documentación y no se probaron aquí |
| Herramienta con esquema | `createTool({ id, description, inputSchema, execute })` con Zod |
| El bucle | `agent.generate(…)` y `agent.stream(…)`; el flujo explícito, con `createWorkflow` |
| Estado, sesión y memoria | `Memory` de `@mastra/memory` con `resource` y `thread`; las corridas de flujo, en el almacenamiento |
| Ganchos y barreras | procesadores de entrada y de salida (`inputProcessors`, `outputProcessors`) |
| Trazas | observabilidad (`@mastra/observability`), compatible con destinos de OpenTelemetry |
| Salida tipada | `structuredOutput: { schema }` con Zod |

## Riesgos: Python sigue siendo necesario para datos y modelos; la durabilidad depende del almacenamiento

**Un solo lenguaje es una ventaja hasta que deja de serlo.** La parte de datos (análisis, modelos propios, optimización) vive casi toda en Python. Un equipo que elige Mastra para el agente seguirá consumiendo cosas hechas en Python, y la frontera que se quiso quitar reaparece, normalmente por HTTP o por MCP. El criterio no es «TypeScript o Python»: es qué lenguaje mantiene el equipo que va a operar el agente.

*Diagrama: **Dos lenguajes, un contrato.** Arriba, dos equipos: el de producto, que trabaja en TypeScript con Mastra, y el de datos, que trabaja en Python. Entre ambos, un contrato con esquema (un servidor MCP o una API) que se puede probar. Abajo, dónde reaparece la frontera según la elección: si todo fuera Python, la interfaz recibe un JSON cuya forma nadie le garantiza; si todo fuera TypeScript, los datos y modelos se reescriben o se llaman de todos modos desde otro lenguaje.* ([ver el diagrama](https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-diagrama-6))

> **Laboratorio interactivo: Python o TypeScript: marca las necesidades de tu equipo y mira qué lenguaje queda mejor cubierto**
>
> Marca lo que describe a tu equipo (quién mantiene el agente, dónde se muestra, qué datos usa, qué ya existe) y mira cómo se reparte la cobertura entre un framework en Python y uno en TypeScript. Prueba un equipo de frontend sin Python, uno de datos sin TypeScript y uno mixto, y mira cuándo conviene un agente en cada lado conectado por MCP.
>
> Se usa en la página: https://aaramirez.github.io/frameworks-de-agentes/08-mastra.html#08-lab-2

**La durabilidad depende de cómo la configures.** Mastra guarda corridas y conversaciones, pero el almacenamiento por defecto es en memoria. Un servidor que se reinicia con ese valor pierde todo, y no hay aviso que lo impida: se descubre cuando pasa. Elegir un almacén persistente, respaldarlo y decidir si lo comparten varios servidores es trabajo de operación. La documentación de flujos describe cómo listar y reiniciar corridas activas, y que cada corrida toma un arrendamiento sobre el almacén; qué ocurre con las acciones de un paso que ya se ejecutó antes de la caída es idempotencia (capítulo 11).

**Piezas comerciales y con licencia propia.** El núcleo es Apache-2.0, pero hay partes bajo directorios `ee/` con otra licencia y servicios alojados de pago (Studio en la plataforma, editor). Antes de depender de una función, comprueba en qué categoría está.

**Una plataforma sin plataforma administrativa.** Como todo framework del curso, Mastra resuelve el agente. No trae identidad corporativa, credenciales por empleado, un catálogo de agentes ni presupuestos (capítulo 11, [plano de control](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html)). Que haya un servidor MCP no significa que esté gobernado.

**Versiones jóvenes.** `@mastra/core` está en la versión 1.91, con publicaciones casi diarias: se fija la versión y se lee el registro de cambios en cada actualización. Y el harness, que la documentación presenta como un conjunto de capacidades, no declara su madurez.

> **En la práctica.** Un equipo de producto con diez personas de TypeScript y una de Python tiene dos caminos. Puede enseñarle Python a los diez para usar un framework de Python, o dejar que el frontend construya su agente en Mastra y consumir por MCP lo que el equipo de datos publique en Python. El segundo camino no elimina la frontera: la mueve a un protocolo con esquema, que se puede probar. La matriz del capítulo 12 le da a Mastra puntuaciones iniciales altas; son valoraciones de opinión, y la prueba del capítulo 13 las reemplaza con mediciones.

La idea que se lleva este capítulo cabe en una línea.

**El mejor framework para un equipo es el que habla el lenguaje que ese equipo mantiene.**

### Pruébate

- **¿Qué papel cumple Zod en Mastra y con qué se parece en Pydantic AI?**
  Respuesta: Declara una vez la forma de la salida del agente, de los argumentos de una herramienta o de las entradas de un paso, y de ahí salen el tipo de TypeScript, la validación y el esquema JSON que ve el modelo. Cumple el papel de las clases de Pydantic.
- **¿Qué diferencia hay entre un agente y un flujo en Mastra?**
  Respuesta: El agente es guiado por el modelo, que decide qué herramientas llamar. El flujo es un grafo explícito de pasos con esquemas de entrada y salida, y el orden lo fija el código. Se pueden combinar: un paso puede ser un agente.
- **Un agente devuelve `variacion_pp = -5` con un esquema Zod correcto. ¿Quién lo detecta?**
  Respuesta: El esquema no: `-5` es un número válido. Lo detecta el código que compara con la fuente después de `generate`.
- **¿Qué se pierde al reiniciar un servidor de Mastra con el almacenamiento por defecto?**
  Respuesta: Todo lo que estaba en memoria: conversaciones y fotografías de flujos suspendidos. Para conservarlos hace falta un adaptador persistente (por ejemplo LibSQL en un archivo, o PostgreSQL).
- **¿Cómo se retoma un flujo suspendido desde otro proceso?**
  Respuesta: Con el mismo identificador de corrida y `run.resume({ step, resumeData })`; el flujo lee su fotografía del almacenamiento persistente y continúa en el paso suspendido.
- **¿En qué se convierten un agente y un flujo cuando se publican con `MCPServer`?**
  Respuesta: Un agente, en una herramienta `ask_<clave>`; un flujo, en una herramienta `run_<clave>`. Ambos necesitan una descripción no vacía.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Node.js y por qué un servidor de agentes en TypeScript suele ejecutarse sobre él?
   Pista: busca «Node.js event loop».
2. ¿Qué es el «tipado estructural» de TypeScript y en qué se diferencia de un esquema que se comprueba al ejecutar, como Zod?
   Pista: busca «TypeScript structural typing runtime validation».
3. ¿Qué es SQLite y por qué una base de datos puede ser un solo archivo?
   Pista: busca «SQLite serverless database file».
4. ¿Qué significa que una operación sea «idempotente» y cómo se diseña una escritura así?
5. ¿Qué es OAuth 2.0 y cómo protege un servidor HTTP que publica herramientas?
   Pista: busca «OAuth 2.0 resource server».

### Para saber más

- [Mastra: documentación](https://mastra.ai/docs) · documentación oficial, en inglés
- [Mastra: flujos (workflows)](https://mastra.ai/docs/workflows/overview) · documentación, en inglés
- [Mastra: suspender y reanudar](https://mastra.ai/docs/workflows/suspend-and-resume) · documentación, en inglés
- [Mastra: memoria](https://mastra.ai/docs/memory/overview) · documentación, en inglés
- [Mastra: Studio](https://mastra.ai/docs/studio/overview) · documentación, en inglés
- [Mastra: harness](https://mastra.ai/docs/harness/overview) · documentación, en inglés
- [Model Context Protocol](https://modelcontextprotocol.io) · sitio oficial, en inglés

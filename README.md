# CURSO IA

## LAS CLAVES
- Crear software NO es programar.
- Los fundamentos importan más que nunca.
- Tú diriges, la IA ejecuta.
- Utilizar IA no es opcional.

## LA REALIDAD
- El sector ha cambiado para siempre.
- Usar IA no es chatear. Es dirigir.
- El mercado paga por orquestar, no por teclear.

## ÍNDICE
- Fundamentos de la IA
- Modelos
- Ingeniería de prompts
- Editores de código con IA
- Agentes


## LLM Y SU FUNCIONAMIENTO
- Large Language Model (LLM): Tipo de IA diseñada para entender y escribir texto de manera parecida a la nuestra.
- Base matemática: No piensa o razona como el ser humano. Funciona en dos grandes pasos.
- Entrenamiento: Lee una cantidad inmensa de información para aprender cómo se relacionan las palabras entre sí.
- Predicción: No busca en una base de datos ni reflexiona como una persona. Calcula matemáticamente la probabilidad del siguiente token.

## CONCEPTOS CLAVE
- Número de parámetros: Son las "conexiones neuronales" del modelo que almacenan lo que ha aprendido. Más parámetros = más capacidad de representar conocimiento
- Tokens: Son las piezas de Lego en las que el modelo divide el texto (pueden ser palabras enteras, sílabas o letras). Los LLM no leen palabras, leen y calculan tokens, y es la medida que se usa para cobrar su uso. platform.openai.com/tokenizer
- Costes: Lo que cuesta cada vez que genera una respuesta, normalmente cobrado por número de tokens.
- Ventana de Contexto: Es la "memoria a corto plazo" del modelo en una conversación. Define la cantidad máxima de texto (tokens) que el modelo puede leer, procesar y recordar a la vez sin "olvidar" el principio del documento o la charla. Si un proyecto excede este límite, la IA empezará a "olvidar" requisitos previos o a
alucinar, lo que hace indispensable una gestión estratégica de la información enviada al modelo.
- Multimodalidad: Un modelo multimodal puede "ver" imágenes, "escuchar" audios, analizar vídeos.
- Latencia: Es el tiempo de espera. Se mide desde que pulsas "Enviar" hasta que el modelo responde el primer token.
- Alucinaciones: Es el mayor defecto de los LLM. Ocurre cuando el modelo no sabe la respuesta y se inventa información.
- Razonamiento vs. Rapidez: Diferencia entre modelos convencionales y los nuevos modelos de razonamiento que pausan, planifican y verifican internamente sus pasos  lógicos antes de darte la respuesta final.
- Inteligencia: Es la capacidad de un sistema para comprender información, razonar sobre ella, aprender patrones y generar respuestas o acciones útiles para resolver tareas.

## ELECCIÓN DE MODELO
- Fundamentos: Parámetros, tokens, coste, ventana de contexto, latencia, inteligencia…
- Ejecución: Local vs. Cloud
- Privacidad: Open-source vs. privativo
### UNO PARA CADA COSA
Potencia ↔ Velocidad ↔ Coste: Elegir según tarea.
- Modelo potente para pensar y arquitectura.
- Modelo medio para el día a día.
- Modelo rápido y barato para tareas mecánicas.

## ESTRUCTURA DE UN PROMPT
1. Rol (¿Quién soy?): Define el nivel de experiencia y la especialidad que quieres que asuma la IA.
2. Contexto (¿Dónde estamos?): Explica de qué trata el proyecto, tecnologías y cuál es el problema general.
3. Tarea exacta (¿Qué necesitas?): Sé específico. En lugar de pedir un "sistema" algo concreto.
4. Restricciones o Reglas (¿Qué límites hay?): Indica convenciones y estándares.
5. Formato de salida (¿Cómo lo quieres?): Cómo quieres recibir la información.

## IDEs

### Historia
2022- IDEs clásicos
2023- Chat-based coding
2024- Copilots
2025- AI Agents
2026- AI-first development environments

### Familias
- IDE-first: VSCode (Copilot), Cursor, Antigravity, TRAE, ZED…
- Terminal-first: Claude Code, OpenCode, Neovim, Warp…
- ADE (Agentic Development Environment): Claude app, Codex...
- Cloud/Async: Cursor, Codex, Claude Code, Copilot…

## AGENTES
Chatbot 
- Pregunta → Respuesta
- Sin acceso al sistema
- Un solo turno
- Requiere copy-paste
Agente
- Bucle autónomo
- Lee/escribe archivos
- Ejecuta y verifica
- Itera

(insertar aquí el diagrama del bucle de un agente)

## CONFIGURAR EL IDE
- Modo agente
- Prompt: Crea una web que muestre una línea del tiempo desde la aparición de ChatGPT a la actualidad, donde aparezcan predicciones realizadas por CEO y figuras relevantes de la tecnología que hablen sobre cómo los programadores iban a desaparecer y cómo se equivocaron ya que sólo buscaban favorecer la expectativa por sus empresas.

## CHECKLIST
Código seguro con IA:
- Da contexto y pide seguridad por adelantado: di qué quieres y exige validación antes de que escriba nada.
- Lee el código y entiéndelo entero: revisa lo que cambió de verdad. Lo que no entiendas, pídelo explicado. No apruebes a ciegas.
- Verifica antes de subir nada: pasa tests y confirma que no se cuela ningún dato sensible.
- Cuida lo que compartes: nunca pegues claves ni datos reales de clientes en un prompt.


# OpenCode
## ¿Qué es?
Es un agente de código de IA de código abierto. Está disponible como interfaz basada en terminal, aplicación de escritorio o extensión IDE. Es la alternativa a Claude Code.

## Características
- Open-source
- Agente de su categoría más utilizado
- Agnóstico al modelo
- Tiene una capa de uso gratis

## Comandos:
	- /connect : para elegir el proveedor
	- /model : elegir el modelo del proveedor
	- /status : ver el contexto alrededor del agente
	- /new : nuevo chat
	- /sessions : ver sesiones pasadas
	- /init : inicializa un AGENTS.md en función del proyecto
	- ctrl + t : togglea el nivel de esfuerzo (low, medium, high...)

## AGENTS.md
Web: agents.md
Archivo: Agents.md es genérico.
Reglas y guardarraíles (harness).

Debe indicar:
- Stack tecnológico
- Convenciones de código
- Patrones
- Prohibiciones
- Estructuras de proyecto
- Flujo de trabajo
- Testing CI/CD
- Estilo de commits y PRs

## Plantilla:
Utiliza el archivo [Agents.md](Agents.md) como plantilla para tus agentes


## Build vs Plan
BUILD: El agente actúa directamente sobre el código. Ejecución inmediata. Ideal para tareas atómicas, prototipado rápido o corrección de bugs evidentes.
PLAN: El agente primero elabora un plan detallado de los cambios que va a hacer, te lo muestra para que lo revises, y sólo ejecuta cuando tú das el OK. Evita cambios destructivos y permite ajustar la estrategia antes de tocar el código.

## MCPs
--------------------
Model Context Protocol
Interfaz estándar para conectar cualquier herramienta.

Podemos instalar tantos como queramos, pero no tiene sentido tener demasiados

https://modelcontextprotocol.io/docs/getting-started/intro
https://mcp.directory/
mcpservers.org

### Context7 
Es un servidor MCP que proporciona a asistentes de IA acceso a documentación actualizada y ejemplos de código directamente desde las fuentes oficiales de las librerías y frameworks.
Su objetivo principal es evitar que la IA genere código basado en información obsoleta o APIs inexistentes.
¿Para qué sirve?
- Obtener documentación de la versión exacta de una librería.
- Generar código compatible con APIs actuales.
- Reducir las "alucinaciones" de los LLMs al programar.
- Consultar ejemplos oficiales sin salir del editor.
- Mejorar la calidad de herramientas como Cursor, Claude Code, Windsurf o VS Code con MCP.
	
Ventajas
- Documentación actualizada: No depende únicamente del entrenamiento del modelo.
- Información específica por versión: Evita ejemplos de versiones antiguas.
- Menos APIs inventadas: Reduce errores causados por alucinaciones.
- Integración con IA: Funciona directamente dentro del flujo de trabajo del asistente.
- Fuentes oficiales: Obtiene información desde documentación real y mantenida.

Web oficial: https://context7.com/
Instalación en OpenCode:
https://context7.com/docs/resources/all-clients#opencode
Creación API KEY: https://context7.com/dashboard
	
## SKILLS
Habilidades particulares para que nos de la respuesta en base a unas reglas específicas. 
MCP vs Skills:

### Cliente MCP 
- Acceso a herramientas
- Conexión en tiempo real
- Acciones sobre servicios externos
- API estándar (JSON-RPC)
### Skills
- Instrucciones/mejores prácticas
- El agente las lee antes de actuar
- Archivos SKILL.md + scripts
- No siempre se usa

Alojadas en .agents/skills
Web con skills de terceros: skills.sh

Ejemplo. Ejecuta el siguiente comando para instalar una skill de frontend desing:
	npx skills add https://github.com/anthropics/skills --skill frontend-design

Usa el comando /skills para acceder a las skills.

## Comandos
Los comandos en herramientas como OpenCode y Claude Code son acciones específicas que el desarrollador invoca manualmente para interactuar con el agente y configurar el entorno de trabajo.
A diferencia de las habilidades (skills), que son conocimientos que el agente consulta de forma autónoma, los comandos solo se ejecutan cuando el usuario los solicita mediante el uso de la barra inclinada (/).

Comandos integrados:
- /init
- /new
- /help
- …

Personalizados:
- Atajo con /nombre
- Son archivos .md
- Estructura con descripción y pasos

### Comandos personalizados
Los comandos personalizados se guardan en el directorio .opencode/commands/ en formato Markdown (.md).

.opencode/commands
	description.md
		Explicas qué quieres que haga el comando

La estructura de un comando personalizado incluye una descripción, el tipo de agente que debe usar (habitualmente el modo build) y la instrucción específica que
debe ejecutar.
Son ideales para acciones repetitivas que deben seguir un paso a paso estricto definido por el desarrollador.
Documentación Oficial OpenCode sobre Commands: https://opencode.ai/docs/commands/
		
		
## MEMORIA Y VERIFICACIÓN
La gestión de la memoria y la verificación es fundamental para pasar de un uso descontrolado de la inteligencia artificial a un desarrollo de software profesional y  estructurado.

### Documentación de tareas: 
Una técnica recomendada es crear una carpeta de documentos (por ejemplo, /docs) donde el agente guarde notas de la sesión y listas de tareas realizadas. Esto permite "particionar el cerebro" del agente, facilitando que este recupere el contexto de una tarea específica semanas después sin saturar la ventana de tokens.

Comando /compact: Este comando resume el historial crítico, reduciendo el porcentaje de uso de tokens sin perder la información esencial para continuar trabajando y así evitar que la ventana de contexto se llene. Esto es preferible al comando /new, ya que preserva la continuidad del razonamiento agéntico.

### Bucle de verificación
La verificación se presenta como un proceso iterativo donde el desarrollador mantiene el control absoluto:
- Ciclo de trabajo: El proceso consiste en un bucle de escribir, testear y corregir. Es responsabilidad del desarrollador asegurarse de que el agente sea capaz de probar lo que construye.
- Rol del desarrollador: El humano debe actuar como el director del proceso, supervisando que el agente se autocorrija y valide sus resultados hasta que encajen con los requisitos reales del proyecto.

# SPEC-DRIVEN DEVELOPMENT (SDD)

El Spec-Driven Development (SDD) no es solo una metodología, es una estrategia de mitigación de riesgos frente al indeterminismo de la IA. En un entorno profesional, la especificación técnica actúa como el "ancla de verdad" y la memoria persistente del proyecto.

Al definir requerimientos técnicos precisos antes de la generación de código, transformamos la interacción con la IA de un ejercicio de "adivinación" a uno de implementación guiada, asegurando que el modelo opere dentro de un espacio de soluciones validado.

El SDD es la metodología definitiva que devuelve el control al ingeniero. Desplaza el foco de la "escritura de código" hacia la "validación de la intención". En este flujo, el humano actúa como el Validador de Intentos, mientras que el código se convierte en un artefacto transitorio y derivado.

Consiste en dejar de pedirle al agente “hazme X” y esperar que acierte. Primero creas una especificación. La spec es el cerebro/contexto persistente.

## El objetivo es reducir:
· Pérdida de contexto entre sesiones
· Cambios de rumbo invisibles
· Ambigüedad/Indeterminismo → La especificación sirve como el contrato técnico que garantiza que el output de la IA sea consistente a lo largo de diferentes sesiones de desarrollo
· Vibe coding de prueba/error → Se sustituye el ciclo ineficiente de prompts iterativos por una implementación precisa desde el primer intento.
· Deuda cognitiva → El ingeniero se libera de la carga de supervisar errores triviales, delegando la ejecución táctica a la IA bajo un marco de reglas estricto.

## El problema que resuelve
· Sin SDD: Desarrollo rápido, pero se produce código que no siempre coincide con lo que buscas. Si las instrucciones son ambiguas, el resultado es ambiguo.
· Con SDD: Escribes una especificación clara que define qué construir, y dejas que el agente la implemente. La spec actúa como un guardarraíl.

## El ciclo SDD
1. Constitución (una vez por proyecto): las reglas generales.
2. Specify: qué se va a construir (la feature), con criterios de aceptación.
3. Plan: cómo se va a construir (enfoque técnico, archivos, datos).
4. Tasks: el plan dividido en tareas pequeñas y verificables.
5. Implement: el agente ejecuta las tareas, una a una.
6. Verify: se valida contra los criterios de aceptación. Si falla, se ajusta.

![El bucle SDD](Bucle-SSD.png)

## Niveles de SDD

### Spec-first
escribes la spec, generas el código una vez, y a partir de ahí editas el código directamente. La spec fue el punto de partida.

![Spec-first](Spec-first.png)

### Spec-anchored: 
la spec se mantiene viva: cada cambio importante pasa primero por actualizar la spec. Es el más recomendable para empezar.

![Spec-anchored](Spec-anchored.png)

### Spec-as-source: 
la spec es lo único que editas; el código se regenera siempre desde ella. Experimental, todavía poco común.

![Spec-source](Spec-source.png)

### Los artefactos
![Artefactos](artefactos.png)

Descarga [aquí](https://thebigschool.com/wp-content/uploads/2026/06/spec_template.zip) la plantilla genérica para documentar cualquier proyecto con
desarrollo dirigido por especificación (SDD).

# Multiagentes
Para abordar la complejidad técnica sin desbordar el contexto del modelo, debemos aplicar el principio de separación de preocupaciones (Separation of Concerns) mediante ecosistemas multiagente. Transicionar de un agente generalista a una red de agentes especializados permite manejar tareas concurrentes con mayor precisión.

## Subagente
Un subagente es un agente "hijo" que el agente principal lanza para una tarea concreta. La clave: corre en su propia ventana de contexto, con su propio rol y sus propios permisos, y al terminar devuelve solo un resumen al agente principal.

### Objetivos de los Subagentes
· Aislar contexto: El subagente hace el trabajo "duro" (leer cuarenta archivos, ejecutar tests, rebuscar en el código) y te devuelve solo la conclusión. El agente principal no se llena de basura.
· Especializar con permisos mínimos: Cada subagente puede tener un rol concreto y restringido. Un subagente para investigar, otro para auditar, otro para implementar...

### El flujo multiagente
· Coordinador: No escribe código. Lee la tarea, la divide y reparte el trabajo. Decide qué hace cada subagente y en qué orden.
· Implementador: Recibe una subtarea concreta y la ejecuta (escribe el código). Puede haber varios en paralelo, cada uno con su parte.
· Verificador: Revisa lo que produjo el implementador. Corre tests, busca fallos, comprueba que cumple lo pedido.

![Flujo multiagente](flujo-multiagente.png)

# EXTRA
## ClaudeCode
[Guía esencial de claude code](claude-code-guia-esencial.pdf)

## Cómo usar la IA
[Cómo usar la IA para aprender sin copiar](COMO-USAR-LA-IA-PARA-APRENDER-SIN-COPIAR.pdf)


# FUENTES
## Tutoriales IA
· Clase 1:
	[Vídeo](https://www.youtube.com/live/GarWqdHzwac)
	- [PDF](Apuntes-Curso-Desarrollo-IA-Dia-1.pdf)

· Clase 2:
	[Vídeo](https://www.youtube.com/live/irR8437xihg)
    - [PDF](Apuntes-Curso-Desarrollo-IA-Dia-2.pdf)
	
· Clase 3:
	[Vídeo](https://www.youtube.com/live/kcSKbwVYXCg)
	- [PDF](Apuntes-Curso-Desarrollo-IA-Dia-3.pdf)
## OpenCode
[Configurando OpenCode](https://www.youtube.com/watch?v=aDJNG_f2C3E)

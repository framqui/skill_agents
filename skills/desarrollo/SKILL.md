---
name: desarrollo
description: Use when implementing an approved plan or building software, after the spec and plan exist. Follows community practice and asks the user when something is unclear or undefined.
disable-model-invocation: true
---

# Desarrollo

## Language

- Code, identifiers, file names, folder names, commands, config keys, tests, and project structure are in English.
- Informative or visual text shown to a person, such as messages, prompts, errors, labels, and user documentation, uses the language the user defines.
- If the user does not define that language, the default is Spanish.
- If the language of those visible texts is missing or unclear, ask before writing them.

Esta skill sirve para construir software a partir de una especificación y un plan ya aprobados. No sustituye a `brainstorming` ni a `writing-plans`.

La base sigue la práctica recomendada por la comunidad para agentes de código:

- no programar sin especificación y plan aprobados
- escribir primero la prueba, verla fallar, implementar lo mínimo y verla pasar
- seguir el plan tarea por tarea
- verificar con comandos reales, no con suposiciones
- hacer commits pequeños y descriptivos
- no dar por terminado un trabajo sin ejecutar las pruebas

La diferencia con un ejecutor que adivina es esta: si algo no se entiende, falta por definir, o hay una decisión de desarrollo con más de un camino razonable, se pregunta al usuario antes de seguir.

## Cuándo usarla

Úsala cuando el usuario pida desarrollar, implementar o ejecutar un plan.

No la uses para especificar la idea ni para armar el plan. Esos pasos son `brainstorming` y `writing-plans`.

## Antes de escribir código

1. Lee la especificación y el plan.
2. Comprueba que ambos existen y están aprobados.
3. Si falta la especificación, el plan, o la aprobación, no empieces. Pide lo que falta.
4. Revisa si el plan y la especificación se contradicen, si una tarea depende de otra y si hay huecos.
5. Si encuentras un hueco que cambia lo que se va a construir, pregunta. No lo rellenes en silencio.

## Cuándo preguntar

Pregunta, y espera la respuesta, cuando ocurra cualquiera de estas cosas:

- una instrucción del plan o de la especificación admite más de una lectura
- falta un dato que cambia el comportamiento: un nombre, un límite, un mensaje, un caso de error, un archivo, una ruta
- el código actual no coincide con lo que el plan supone
- una prueba del plan no se puede escribir porque el comportamiento esperado no está definido
- hay una práctica de la comunidad recomendable que el plan no menciona y que cambiaría el resultado, por ejemplo otra forma de guardar secretos, de tratar errores o de organizar el proyecto
- seguir adelante exigiría inventar un requisito

La pregunta debe ser concreta. Di qué no está claro, qué cambiaría cada respuesta y, si hay una recomendación de la comunidad, cuál es y por qué.

No preguntes lo que el usuario ya decidió, ni lo que el repo ya responde. Primero mira el proyecto.

## Cuándo no preguntar

No interrumpas por detalles que no cambian el resultado y que el plan ya deja al implementador, como el cuerpo de una función cuya firma y prueba ya están fijadas.

No uses una pregunta para evitar una prueba, un commit o una verificación.

## Cómo construir

Para cada tarea del plan:

1. Escribe la prueba que el plan pide.
2. Ejecútala y comprueba que falla por la razón esperada.
3. Implementa solo lo necesario para que pase.
4. Ejecuta otra vez la prueba y la suite del proyecto.
5. Si algo falla, busca la causa. No tapes el síntoma.
6. Haz el commit que el plan indique.

Si el plan no trae una prueba para un comportamiento exigido por la especificación, dilo y pregunta si hay que añadirla antes de seguir.

## Verificación

Antes de decir que una tarea o el trabajo completo están hechos:

- ejecuta las pruebas
- lee la salida
- compara el resultado con lo que el plan o la especificación pedían

Si no ejecutaste la comprobación, el trabajo no está terminado.

## Qué entregar al final

Di qué se construyó, qué pruebas pasaron y qué preguntas quedaron resueltas durante el desarrollo. Si tomaste una decisión menor que el plan dejaba abierta y no cambiaba el comportamiento acordado, menciónala en una línea.

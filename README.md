# Central: gobierno de ingeniería para software construido con agentes de IA

[![Estado](https://img.shields.io/badge/estado-en%20operaci%C3%B3n-brightgreen.svg)](#estado)
[![Código](https://img.shields.io/badge/c%C3%B3digo-privado-lightgrey.svg)](#qué-no-está-aquí)
[![Licencia](https://img.shields.io/badge/licencia-All%20Rights%20Reserved-red.svg)](LICENSE)

**El sistema con el que una sola persona mantiene fiables unos 30 repositorios de producto propio y de cliente, construidos con agentes de IA.** Audita, verifica y encarga correcciones. No escribe código en los proyectos que revisa.

## El problema

Construir con agentes de IA es fácil. Lo difícil es que treinta repositorios hechos así sigan siendo fiables seis meses después. Lo que falla no suele ser el modelo, sino lo que lo rodea: reglas escritas que nadie hace cumplir, tests en verde sobre una regla de negocio mal entendida y auditorías con tanto ruido que se dejan de leer.

## Qué consigue

| Resultado | Medido |
|---|---|
| Repositorios con los controles automáticos muertos o degradados | de 13 de 14 a 4 de 14 en ocho semanas (julio a septiembre de 2026); al ampliar después la población medida, 7 |
| Falsos positivos en las auditorías | 7 % agregado: 37 descartes sobre 513 hallazgos revisados |
| Consumo de integración continua diagnosticado | el 80 % de los minutos de un repositorio eran ejecuciones repetidas; causa corregida en origen |
| Estimaciones de esfuerzo | se detectaron cifras entre 10 y 20 veces infladas y se pasó a calibrar con trabajo medido |

## Principios

- **Un control que no puede fallar no es un control.** Se comprueba que salta antes de confiar en él.
- **Quien audita no arregla.** La revisión y la ejecución están separadas.
- **Ningún hallazgo sale sin que otra revisión haya intentado refutarlo.**
- **Las personas deciden** todo lo que toca dinero, datos o producción.

## Límites

- Está pensado para un operador, no para equipos.
- Los controles comprueban la forma; que una regla de negocio sea correcta lo aprueba una persona.
- La adopción en los proyectos va por detrás del diseño.

## Qué no está aquí

El sistema es privado y es parte de cómo trabajo. Este repositorio no contiene su código, sus reglas, sus formatos ni su arquitectura interna. En una conversación profesional puedo explicar cómo se aplicaría a tu caso.

## Estado

En operación desde abril de 2026. Cifras a 23/12/2026.

## Contacto

**Kamil Slodki** · SatData Solutions · Valencia, España

- Email: solutions.satdata@gmail.com
- LinkedIn: https://www.linkedin.com/in/kamil-adrian-slodki/
- Portfolio: https://github.com/KamilSlodki/satdata-portfolio

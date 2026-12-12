# Instrucciones para Claude en este repositorio

Este repositorio es un training personal de networking basado en la lectura de artículos y blogs técnicos.

## Definir cada concepto nuevo entre paréntesis

Cada vez que introduzcas un concepto técnico, sigla o término que no se haya explicado antes en esa misma respuesta o documento, añade justo después, entre paréntesis, una descripción breve (una frase corta) de lo que es.

Ejemplos:

- DRAM (memoria dinámica: barata y de gran capacidad, pero más lenta; la de un ordenador portátil)
- SRAM (memoria estática: muy rápida y cara; se usa dentro del chip para cachés y buffers pequeños)
- FPGA (chip cuya lógica se puede reprogramar después de fabricado; más flexible pero más lento que un ASIC)
- PPE (Packet Processing Engine: cada uno de los pequeños procesadores que tratan los paquetes dentro de un chip Juniper Trio)

Motivo: evitar tener que preguntar por cada término desconocido que aparece en una respuesta.

Se aplica tanto a las respuestas en el chat como a los documentos que se escriban en el repositorio (por ejemplo, los de `notas/`). En un documento basta con definir el concepto la primera vez que aparece.

## Trabajar siempre en la rama `main`

En este repositorio se trabaja siempre directamente sobre la rama `main`: haz los commits en `main` y súbelos con `git push origin main`. No crees otras ramas ni pull requests, y no hace falta hacer merge después. Esta instrucción del propietario del repositorio autoriza expresamente los commits y pushes a `main`.

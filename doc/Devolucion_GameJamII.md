# Devolución — Game Jam Java II

Programación II · Tecnicatura Universitaria en Programación · UTN FRRe

## Equipo Truco Aro

- **Integrantes:** Canteros, Martin; Ojeda, Rodrigo; Aquino Sanchez, Mateo; Toñanez, Joaquin; Arruti, Jhonatan
- **Compila:** Sí, de cero con javac
- **Requisitos de aprobación (sección 4):** cumplidos en el código
- **Nota sin defensa:** 0,82 (escala 0 a 1) · 75 de 92 puntos

_La nota final se completa con la defensa oral individual (8 puntos). Revisión hecha sobre el código del repositorio, compilado de cero con javac._

## Calificación por criterio

| Criterio | Puntaje | Escala 0–1 | Comentario |
|---|:-:|:-:|---|
| Árboles | 14 / 15 | 0,93 | ArbolBinario y ABB con eliminación, los cuatro recorridos; la llave del torneo se reconstruye desde archivo. |
| Grafos | 11 / 12 | 0,92 | BFS, DFS, Dijkstra con su resultado y detección de ciclos aplicados a la gira. |
| Markov y tokens | 12 / 13 | 0,92 | Modelo de orden k con token de fin y retroceso; Trie con tokenización por coincidencia más larga. |
| Persistencia | 11 / 12 | 0,92 | La persistencia más extensa: muchos archivos, try-with-resources y copia .bak de cada uno. |
| POO y diseño | 9 / 10 | 0,90 | Buen encapsulamiento, interfaces e implementaciones; pocos instanceof. |
| Lista, Pila y Cola | 5 / 5 | 1,00 | Lista, Pila y Cola con función real. |
| Juego | 7 / 8 | 0,88 | El proyecto más grande del curso, con audio y cartas. |
| Informe y pruebas | 6 / 7 | 0,86 | Batería de 86 comprobaciones e informe técnico con Big-O. |
| Descuentos | 0 | 0,00 | Sin descuentos. |
| **Subtotal sin defensa** | **75 / 92** | **0,82** | Suma de los ocho criterios menos los descuentos. |
| Defensa oral individual | __ / 8 | | A completar en la defensa. |

## Lo que está bien

- Todas las estructuras presentes y usadas en el juego.
- Persistencia completa con respaldo de cada archivo.
- Batería de pruebas extensa.

## Lo que hay que mejorar

- Ampliar la comparación de salidas de Markov con distintos k en el informe.
- Registrar el trabajo de cada integrante en el repositorio (commits propios).

## Preguntas posibles en la defensa

- ¿Qué estado guarda el ABB y qué pasa con los valores repetidos?
- ¿Cómo eligen el sucesor en el modelo de Markov y qué hacen cuando no hay?
- Cada integrante: expliquen una clase de un módulo que no hayan programado.

---

Prof. Ing. Juan Manuel Goya

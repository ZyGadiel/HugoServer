---
title: "Práctica 4"
date: 2025-11-21

---


# Reporte Práctica IV: Paradigma Lógico

**Nombre:** Josue Gadiel Rodriguez Hernadnez
**Materia:** Paradigmas de Programación

## Introducción
El paradigma lógico se basa en definir relaciones entre objetos mediante hechos y reglas, dejando que la máquina deduzca las respuestas. En esta práctica utilizamos Prolog para explorar estos conceptos.

## Desarrollo

### 1. Primera Sesión: Conceptos Básicos
Se configuró el entorno y se crearon hechos simples.
- **Hechos:** Afirmaciones incondicionales, ej. [cite_start]`girl(priya).`.
- **Reglas:** Afirmaciones que dependen de condiciones, ej. `happy(ana) :- sing_a_song(ana).`.

Explica que los hechos describen relaciones u objetos explícitos (ej. girl(priya)).

Explica que las reglas dependen de condiciones (:- se lee como "si").

Incluye capturas probando consultas como ?- happy(ana). o ?- likes(priya, X)..

### 2. Segunda Sesión: Relaciones y Recursión
Se implementó un árbol genealógico para explorar la recursión.
- Definimos reglas como `sister(X,Y)` asegurando que `X` sea diferente de `Y`.
- La regla `predecessor` utiliza recursión para encontrar ancestros en cualquier nivel.

![Mi Foto](img/predecessor.jpg)

### 3. Tercera Sesión: Aplicaciones con Listas
Se programaron operaciones avanzadas sobre listas:
- **Concatenación:** Unir dos listas en una tercera.
- **Cálculo:** Suma de elementos dentro de una lista mediante recursión.

Explica la notación [Cabeza | Cola] (Head | Tail) para manipular listas recursivamente.

Demuestra consultas complejas como ?- list_sum([1,2,3,4], Resultado). para mostrar la capacidad de cálculo.

## Conclusión
Prolog permite resolver problemas complejos mediante la declaración de conocimientos en lugar de procedimientos paso a paso.
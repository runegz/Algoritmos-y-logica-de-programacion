# Módulo 19 · Tablas hash

> 🔴 Bloque 4 — Estructuras de datos avanzadas

## ¿De qué va esto?
Una **tabla hash** permite guardar y recuperar datos por una "clave" en tiempo **O(1) promedio** — prácticamente instantáneo. Es la magia detrás de los diccionarios (`dict`) y conjuntos (`set`) de Python, de las bases de datos y de las cachés. Entender cómo funcionan por dentro (función hash, colisiones) te da superpoderes para resolver problemas con eficiencia.

## 🎯 Objetivos de aprendizaje
1. Entender la idea de **función hash**: convertir una clave en un índice.
2. Comprender y resolver **colisiones**: encadenamiento y direccionamiento abierto.
3. Analizar el coste O(1) promedio y por qué puede degradarse a O(n).
4. Conocer el **factor de carga** y el redimensionado (rehashing).
5. Usar `dict` y `set` de Python con criterio, sabiendo qué hay debajo.

## 📋 Requisitos previos
[[../../Bloque 2 - Estructuras de datos basicas/11 - Arrays y cadenas/README|Arrays (M11)]] y [[../17 - Listas enlazadas/README|listas enlazadas (M17)]].

## 📚 Contenido del módulo
1. El problema: buscar rápido por clave
2. Funciones hash
3. Colisiones: encadenamiento y direccionamiento abierto
4. Factor de carga y rehashing
5. `dict` y `set` en Python por dentro

## 🧭 Orden de estudio
1. teoria · 2. ejemplos · 3. ejercicios · 4. soluciones
> 📝 *Contenido detallado en preparación.*

## ⏱️ Dedicación estimada
5–6 horas.

---
⬅️ [[../18 - Arboles/README|Módulo 18]] · ➡️ [[../20 - Grafos: representacion/README|Módulo 20]]

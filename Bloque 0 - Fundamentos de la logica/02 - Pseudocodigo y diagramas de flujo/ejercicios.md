# Ejercicios · Pseudocódigo y diagramas de flujo

> Escribe el pseudocódigo con nuestro convenio (`LEER`, `ESCRIBIR`, `←`, `SI/ENTONCES/SI NO/FIN SI`, `PARA/FIN PARA`, `MIENTRAS/FIN MIENTRAS`). Intenta cada uno antes de ver [[soluciones]].
> 🟢 fácil · 🟡 media · 🔴 reto

---

## 🟢 Ejercicio 1 — Saludo
Escribe el pseudocódigo que pida el nombre del usuario y muestre `"Bienvenido/a, <nombre>"`.

## 🟢 Ejercicio 2 — Doble de un número
Pseudocódigo que lea un número y muestre su doble.

## 🟢 Ejercicio 3 — Traza
Dado este algoritmo, haz su tabla de traza con `x = 10`:
```
INICIO
    LEER x
    y ← x + 5
    z ← y * 2
    ESCRIBIR z
FIN
```
¿Qué valor se muestra al final?

## 🟡 Ejercicio 4 — Par o impar
Escribe el pseudocódigo que lea un número e indique si es **par o impar**. (Pista: usa `n % 2`, el resto de dividir entre 2; es par si ese resto es 0.)

## 🟡 Ejercicio 5 — El mayor de dos
Pseudocódigo que lea dos números `a` y `b` y muestre el mayor de los dos. ¿Qué pasa si son iguales? Tenlo en cuenta.

## 🟡 Ejercicio 6 — Diagrama de flujo
Dibuja (en texto-arte, como en los ejemplos) el **diagrama de flujo** de este algoritmo:
```
INICIO
    LEER nota
    SI nota >= 5 ENTONCES
        ESCRIBIR "Aprobado"
    SI NO
        ESCRIBIR "Suspenso"
    FIN SI
FIN
```

## 🟡 Ejercicio 7 — Cuenta atrás
Escribe el pseudocódigo que muestre una cuenta atrás del 10 al 1 y luego escriba `"¡Despegue!"`. (Pista: un `PARA` que vaya hacia abajo, o un `MIENTRAS`.)

## 🔴 Ejercicio 8 — Suma de pares hasta N
Escribe el pseudocódigo que lea un número `N` y calcule la **suma de todos los números pares** desde 2 hasta N. Luego haz la traza para `N = 8` y comprueba que el resultado es 20 (2+4+6+8).

## 🔴 Ejercicio 9 — Validar con MIENTRAS
Escribe el pseudocódigo que pida una contraseña **una y otra vez** hasta que el usuario escriba `"abre"`. Mientras no acierte, debe volver a pedirla. (Pista: el `MIENTRAS` es ideal aquí.)

---
Cuando termines, revisa [[soluciones]]. ⬅️ [[README]]

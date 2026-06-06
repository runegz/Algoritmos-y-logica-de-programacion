# Soluciones · Pseudocódigo y diagramas de flujo

> ⚠️ Intenta los ejercicios antes de mirar. Hay varias formas correctas; lo que importa es que la lógica sea válida y la traza dé el resultado esperado.

---

## Ejercicio 1 — Saludo
```
INICIO
    LEER nombre
    ESCRIBIR "Bienvenido/a,", nombre
FIN
```

## Ejercicio 2 — Doble
```
INICIO
    LEER numero
    doble ← numero * 2
    ESCRIBIR "El doble es:", doble
FIN
```

## Ejercicio 3 — Traza
| Paso | x | y | z |
|---|---|---|---|
| LEER x | 10 | — | — |
| y ← x + 5 | 10 | 15 | — |
| z ← y * 2 | 10 | 15 | 30 |
| ESCRIBIR z | 10 | 15 | muestra **30** |

Se muestra **30**.

## Ejercicio 4 — Par o impar
```
INICIO
    LEER n
    SI n % 2 == 0 ENTONCES
        ESCRIBIR "Es par"
    SI NO
        ESCRIBIR "Es impar"
    FIN SI
FIN
```

## Ejercicio 5 — El mayor de dos
```
INICIO
    LEER a
    LEER b
    SI a > b ENTONCES
        ESCRIBIR "El mayor es:", a
    SI NO
        SI a < b ENTONCES
            ESCRIBIR "El mayor es:", b
        SI NO
            ESCRIBIR "Son iguales"
        FIN SI
    FIN SI
FIN
```
✅ El caso de igualdad es justo el tipo de detalle que se olvida y provoca bugs. Bien hecho si lo contemplaste.

## Ejercicio 6 — Diagrama de flujo
```
        ( Inicio )
            │
      / LEER nota /
            │
     < nota >= 5 ? >
        │Sí      │No
        ▼        ▼
 [ESCRIBIR     [ESCRIBIR
 "Aprobado"]   "Suspenso"]
        │        │
        └───┬────┘
            ▼
         ( Fin )
```

## Ejercicio 7 — Cuenta atrás
```
INICIO
    PARA i DESDE 10 HASTA 1 (descendiendo) HACER
        ESCRIBIR i
    FIN PARA
    ESCRIBIR "¡Despegue!"
FIN
```
Versión con MIENTRAS (igualmente válida):
```
INICIO
    i ← 10
    MIENTRAS i >= 1 HACER
        ESCRIBIR i
        i ← i - 1
    FIN MIENTRAS
    ESCRIBIR "¡Despegue!"
FIN
```

## Ejercicio 8 — Suma de pares hasta N
```
INICIO
    LEER N
    suma ← 0
    PARA i DESDE 2 HASTA N (de 2 en 2) HACER
        suma ← suma + i
    FIN PARA
    ESCRIBIR "La suma de pares es:", suma
FIN
```
Traza con `N = 8`:

| i | suma antes | suma después |
|---|---|---|
| 2 | 0 | 2 |
| 4 | 2 | 6 |
| 6 | 6 | 12 |
| 8 | 12 | **20** |

Resultado: **20**. ✅

## Ejercicio 9 — Validar con MIENTRAS
```
INICIO
    LEER intento
    MIENTRAS intento != "abre" HACER
        ESCRIBIR "Incorrecto, prueba de nuevo"
        LEER intento
    FIN MIENTRAS
    ESCRIBIR "¡Acceso concedido!"
FIN
```
✅ Idea clave: leemos **una vez antes** del bucle y **otra vez dentro**, para que la condición pueda volver a comprobarse. Este patrón ("leer-comprobar-repetir") es utilísimo y lo verás mucho en el Módulo 05.

---
🎉 **¡Módulo 02 completado!** Ya hablas el idioma de los algoritmos. Marca la casilla en el [[../../README|índice]] y a por el [[../03 - Variables, tipos y operadores/README|Módulo 03]], donde por fin tocamos Python de verdad.

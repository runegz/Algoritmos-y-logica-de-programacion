# Ejemplos · Pseudocódigo y diagramas de flujo

> Cada ejemplo muestra el **pseudocódigo** y, cuando ayuda, su **traza**. Al final ves cómo el mismo algoritmo se parece ya muchísimo al Python que escribiremos.

## Ejemplo 1 · Área de un rectángulo

```
INICIO
    LEER base
    LEER altura
    area ← base * altura
    ESCRIBIR "El área es:", area
FIN
```

Traza con `base = 5`, `altura = 3`:

| Paso | base | altura | area |
|---|---|---|---|
| LEER base | 5 | — | — |
| LEER altura | 5 | 3 | — |
| area ← base*altura | 5 | 3 | 15 |
| ESCRIBIR | 5 | 3 | muestra **15** |

## Ejemplo 2 · ¿Mayor de edad? (selección)

```
INICIO
    LEER edad
    SI edad >= 18 ENTONCES
        ESCRIBIR "Eres mayor de edad"
    SI NO
        ESCRIBIR "Eres menor de edad"
    FIN SI
FIN
```

- Con `edad = 20` → la condición `20 >= 18` es **verdadera** → muestra "Eres mayor de edad".
- Con `edad = 15` → `15 >= 18` es **falsa** → entra en `SI NO` → muestra "Eres menor de edad".

## Ejemplo 3 · Contar del 1 al 5 (repetición)

```
INICIO
    PARA i DESDE 1 HASTA 5 HACER
        ESCRIBIR i
    FIN PARA
FIN
```

Traza de la variable `i`: toma 1, luego 2, 3, 4, 5. En cada vuelta se escribe su valor. Salida:
```
1
2
3
4
5
```

## Ejemplo 4 · Sumar los números del 1 al 100 (acumulador + repetición)

```
INICIO
    suma ← 0
    PARA i DESDE 1 HASTA 100 HACER
        suma ← suma + i
    FIN PARA
    ESCRIBIR "La suma total es:", suma
FIN
```

La variable `suma` es un **acumulador**: empieza en 0 y en cada vuelta crece. Traza de las primeras vueltas:

| i | suma antes | suma ← suma + i |
|---|---|---|
| 1 | 0 | 1 |
| 2 | 1 | 3 |
| 3 | 3 | 6 |
| 4 | 6 | 10 |
| … | … | … |
| 100 | 4950 | **5050** |

## Ejemplo 5 · El mismo algoritmo, en pseudocódigo y en Python

Fíjate en lo parecidos que son. El de la izquierda lo entiende un humano; el de la derecha, además, lo ejecuta el ordenador.

**Pseudocódigo:**
```
INICIO
    LEER nombre
    ESCRIBIR "Hola,", nombre
FIN
```

**Python (lo veremos pronto):**
```python
nombre = input("¿Cómo te llamas? ")
print("Hola,", nombre)
```

👉 `LEER` → `input()`, `ESCRIBIR` → `print()`. La **lógica es idéntica**; solo cambia el vocabulario. Por eso dominar pseudocódigo hace trivial aprender el lenguaje.

## Ejemplo 6 · Diagrama de flujo de un login simple

```
        ( Inicio )
            │
     / LEER clave /
            │
   < clave == "1234" ? >
       │Sí        │No
       ▼          ▼
 [ESCRIBIR     [ESCRIBIR
  "Acceso       "Acceso
  concedido"]   denegado"]
       │          │
       └────┬─────┘
            ▼
         ( Fin )
```

Su pseudocódigo equivalente:
```
INICIO
    LEER clave
    SI clave == "1234" ENTONCES
        ESCRIBIR "Acceso concedido"
    SI NO
        ESCRIBIR "Acceso denegado"
    FIN SI
FIN
```

---
➡️ Tu turno: [[ejercicios]].

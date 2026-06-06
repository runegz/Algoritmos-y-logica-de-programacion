# Teoría · Pseudocódigo y diagramas de flujo

## 1. ¿Por qué pseudocódigo?

Imagina que diseñas un algoritmo y quieres compartirlo con alguien que programa en Java, otro en Python y otro en C. Si lo escribes en Python, los demás tienen que traducirlo. El **pseudocódigo** resuelve esto: es un lenguaje neutral, legible por cualquier humano, que captura la **lógica** sin atarte a la sintaxis de ningún lenguaje.

Ventajas:
- Te concentras en **resolver el problema**, no en comas y paréntesis.
- Es fácil de leer y de corregir.
- Traducirlo a Python (o cualquier lenguaje) después es casi mecánico.

> 💡 En la universidad y en los libros de algoritmos clásicos, los algoritmos se publican en pseudocódigo precisamente por esto.

## 2. El pseudocódigo del curso (nuestro convenio)

No hay un pseudocódigo "oficial" universal, así que fijamos el nuestro. Usaremos estas palabras clave:

| Acción | Palabra clave | Ejemplo |
|---|---|---|
| Empezar / terminar | `INICIO` … `FIN` | |
| Pedir un dato al usuario | `LEER` | `LEER edad` |
| Mostrar algo | `ESCRIBIR` | `ESCRIBIR "Hola"` |
| Guardar un valor | `←` (asignar) | `total ← 0` |
| Decidir | `SI` … `ENTONCES` … `SI NO` … `FIN SI` | |
| Repetir un nº de veces | `PARA` … `FIN PARA` | |
| Repetir mientras se cumpla algo | `MIENTRAS` … `FIN MIENTRAS` | |

La **asignación** `←` es clave: `x ← 5` significa "guarda el valor 5 en la caja llamada x". Se lee "x toma el valor 5".

Ejemplo completo — sumar dos números que pide el usuario:

```
INICIO
    LEER a
    LEER b
    suma ← a + b
    ESCRIBIR "La suma es:", suma
FIN
```

Léelo en voz alta: "pide a, pide b, guarda su suma, muestra el resultado". Limpio, ¿verdad?

## 3. Las 3 estructuras de control universales

**Cualquier** programa del mundo, por complejo que sea, se construye combinando solo **tres** estructuras (esto es un teorema, el de Böhm-Jacopini):

### a) Secuencia
Instrucciones una detrás de otra, en orden. Ya la conoces del Módulo 01.
```
paso 1
paso 2
paso 3
```

### b) Selección (decisión)
Elegir un camino u otro según una condición. La estudiaremos a fondo en el [[../04 - Condicionales/README|Módulo 04]].
```
SI hace frío ENTONCES
    ESCRIBIR "Coge abrigo"
SI NO
    ESCRIBIR "Coge gafas de sol"
FIN SI
```

### c) Repetición (bucle)
Repetir pasos varias veces. La estudiaremos en el [[../05 - Bucles e iteracion/README|Módulo 05]].
```
PARA i DESDE 1 HASTA 3 HACER
    ESCRIBIR "Hola"
FIN PARA
```
(Esto escribe "Hola" tres veces.)

> 🧠 **Idea poderosa:** secuencia + selección + repetición = todo. Photoshop, WhatsApp, el navegador con el que lees esto... todo está hecho, en el fondo, con estas tres piezas. Las vas a dominar una a una.

## 4. Diagramas de flujo

Un diagrama de flujo dibuja el algoritmo con símbolos conectados por flechas. Símbolos estándar:

| Símbolo | Forma | Significado |
|---|---|---|
| Óvalo | `(  )` | Inicio o Fin |
| Rectángulo | `[  ]` | Proceso / acción (ej. una asignación) |
| Romboide / paralelogramo | `/  /` | Entrada o salida (LEER / ESCRIBIR) |
| Rombo | `<  >` | Decisión (pregunta con respuesta Sí/No) |
| Flecha | `→` | El orden / flujo |

Ejemplo: "¿es par un número?" representado en texto-arte:

```
        ( Inicio )
            │
       / LEER n /
            │
     < n % 2 == 0 ? >
        │Sí      │No
        ▼        ▼
 [ESCRIBIR    [ESCRIBIR
   "par"]      "impar"]
        │        │
        └────┬───┘
             ▼
          ( Fin )
```

(`n % 2` es el **resto** de dividir n entre 2; si es 0, el número es par. Veremos el operador `%` en el Módulo 03.)

Las flechas que salen de un **rombo** siempre van etiquetadas con `Sí`/`No`. Un diagrama bien hecho tiene **un único Inicio** y normalmente un único Fin.

## 5. La traza: ejecutar a mano

**Trazar** un algoritmo es hacer de ordenador: coger valores concretos y seguir los pasos uno a uno, anotando cómo cambia cada variable. Es la herramienta nº1 para encontrar errores.

Trazamos el algoritmo de la suma con `a = 4`, `b = 7`:

| Paso | Acción | a | b | suma |
|---|---|---|---|---|
| 1 | LEER a | 4 | — | — |
| 2 | LEER b | 4 | 7 | — |
| 3 | suma ← a + b | 4 | 7 | 11 |
| 4 | ESCRIBIR suma | 4 | 7 | 11 → muestra **11** |

Si el resultado de la traza es el esperado, vas bien. Si no, la propia tabla te enseña *en qué paso* se torció. **Hazlo siempre antes de dar por bueno un algoritmo.**

## Resumen
- **Pseudocódigo** = lógica del algoritmo en lenguaje neutral; `←` es asignar.
- **Diagrama de flujo** = la misma lógica, en versión visual con símbolos.
- Todo programa se construye con **secuencia + selección + repetición**.
- La **traza** (ejecutar a mano con valores concretos) es tu detector de errores.

➡️ Sigue con [[ejemplos]].

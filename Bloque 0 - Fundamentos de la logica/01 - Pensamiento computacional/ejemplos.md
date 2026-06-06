# Ejemplos · Pensamiento computacional

> En este módulo todavía no escribimos Python: entrenamos la cabeza. Los ejemplos son algoritmos escritos en **lenguaje natural ordenado**. Léelos despacio y fíjate en la precisión de cada paso.

## Ejemplo 1 · Descomponer un problema

**Problema:** preparar un bocadillo de jamón y queso.

**Descomposición** (problema grande → pasos pequeños):

```
1. Coger dos rebanadas de pan.
2. Abrir el paquete de jamón.
3. Poner 2 lonchas de jamón sobre una rebanada.
4. Abrir el paquete de queso.
5. Poner 2 lonchas de queso encima del jamón.
6. Tapar con la otra rebanada de pan.
```

👉 Observa: ningún paso es ambiguo, hay un orden claro y termina. Es un algoritmo válido.

## Ejemplo 2 · El orden importa

**Problema:** entrar en casa.

```
❌ Versión con el orden mal
1. Entrar por la puerta.
2. Abrir la puerta con la llave.

✅ Versión correcta
1. Sacar la llave del bolsillo.
2. Abrir la puerta con la llave.
3. Entrar por la puerta.
4. Cerrar la puerta.
```

👉 La versión de arriba es imposible: no puedes entrar antes de abrir. El ordenador no "deduce" el orden lógico; lo sigue tal cual. **Ese rigor es lo que practicamos.**

## Ejemplo 3 · Precisión: el ordenador es literal

**Problema mal definido:** "dibuja un cuadrado".
Para un humano es obvio. Para una máquina hay que precisarlo:

```
1. Avanza 100 pasos hacia delante.
2. Gira 90 grados a la derecha.
3. Avanza 100 pasos hacia delante.
4. Gira 90 grados a la derecha.
5. Avanza 100 pasos hacia delante.
6. Gira 90 grados a la derecha.
7. Avanza 100 pasos hacia delante.
```

👉 ¿Ves el **patrón**? "Avanza 100, gira 90" se repite 4 veces. Reconocer ese patrón es el primer paso hacia los bucles (Módulo 05), donde escribiremos: *"repite 4 veces: avanza 100, gira 90"*.

## Ejemplo 4 · Abstracción: quedarse con lo esencial

**Problema:** explicarle a alguien cómo encontrar el libro más caro de una estantería.

No necesitamos saber el color del libro, ni su autor, ni de qué trata. Solo importa **el precio**. Abstrayendo todo lo demás:

```
1. Mira el primer libro y recuerda su precio como "el más caro hasta ahora".
2. Para cada libro siguiente en la estantería:
     - Si su precio es mayor que "el más caro hasta ahora",
       entonces ese pasa a ser "el más caro hasta ahora".
3. Cuando no queden más libros, "el más caro hasta ahora" es la respuesta.
```

👉 Este es, literalmente, el algoritmo para **encontrar el máximo** que programarás en Python dentro de pocos módulos. Acabas de diseñarlo sin código.

## Ejemplo 5 · Encontrar el fallo de lógica

**Problema:** cruzar la calle de forma segura.

```
1. Mira a ambos lados.
2. Cruza la calle.
3. Comprueba si vienen coches.
```

👉 ¿El fallo? El paso 3 está **después** de cruzar — comprobar si vienen coches *cuando ya has cruzado* no sirve de nada. La lógica correcta es comprobar **antes** y solo cruzar si está despejado. Detectar este tipo de errores de orden y de lógica es media batalla en programación.

---

➡️ Ahora te toca a ti: [[ejercicios]].

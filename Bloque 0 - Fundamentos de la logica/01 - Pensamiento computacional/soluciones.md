# Soluciones · Pensamiento computacional

> ⚠️ **Solo mira esto después de intentar los ejercicios.** En muchos hay más de una respuesta válida; lo importante es que la tuya sea **precisa, finita y ordenada**.

---

## Ejercicio 1 — Lavarse los dientes (ejemplo de solución)
```
1. Coger el cepillo de dientes.
2. Abrir el tubo de pasta.
3. Poner pasta sobre el cepillo.
4. Cerrar el tubo.
5. Cepillar los dientes durante 2 minutos.
6. Enjuagarse la boca con agua.
7. Enjuagar el cepillo y guardarlo.
```
✅ Cualquier versión clara, ordenada y finita es correcta. Si alguno de tus pasos era vago ("limpia un poco"), hazlo más preciso.

## Ejercicio 2 — Tortilla ordenada
```
1. Cascar el huevo.
2. Batir el huevo en un bol.
3. Calentar la sartén con aceite.
4. Echar el huevo batido a la sartén.
5. Doblar la tortilla y servir.
```

## Ejercicio 3 — El paso ambiguo
El paso **2, "Caliéntala un rato"**, es ambiguo: ¿cuánto es "un rato"? Versión precisa:
```
2. Caliéntala hasta que el agua hierva (burbujas constantes).
```
💡 Nota avanzada: "hasta que el agua hierva" es una **condición de parada**. Acabas de usar, sin saberlo, la idea de un bucle con condición (Módulo 05).

## Ejercicio 4 — Descomposición de "estudiar para un examen" (ejemplo)
- Reunir todo el material (apuntes, libro, ejercicios).
- Identificar qué temas entran en el examen.
- Hacer un calendario de estudio por días.
- Estudiar/resumir cada tema.
- Hacer ejercicios de práctica.
- Repasar lo flojo el día antes.
✅ Lo importante es que partiste un problema grande en trozos manejables.

## Ejercicio 5 — El patrón
(a) El patrón que se repite es: **"sube el pie derecho, luego el izquierdo"**. Se repite **4 veces** (una por escalón).
(b) En una frase:
> **Repite 4 veces:** sube el pie derecho un escalón y luego el izquierdo al mismo escalón.

## Ejercicio 6 — El fallo de lógica
El orden está mal: **compra (paso 2) antes de comprobar si tiene dinero (paso 3)**. Comprobar después no sirve. Correcto:
```
1. Mira el precio del producto.
2. Comprueba si tienes suficiente dinero.
3. Si tienes suficiente, cómpralo. Si no, no lo compres.
```
💡 El "si... entonces... si no..." del paso 3 es un **condicional** (Módulo 04).

## Ejercicio 7 — Contar mayores de edad
```
1. Crear un contador y ponerlo a 0.
2. Para cada edad en la lista:
     - Si la edad es mayor o igual a 18,
       sumar 1 al contador.
3. Cuando no queden más edades, el contador es la respuesta:
   el número de personas mayores de edad.
```
✅ Tres ideas clave que reaparecerán todo el curso: **un acumulador/contador** (paso 1), **recorrer una lista** (paso 2) y un **condicional** (el "si"). Lo programarás tal cual en Python muy pronto.

## Ejercicio 8 — El robot literal
El robot mira al **norte**. Una solución (primero avanza al norte, luego gira al este):
```
1. AVANZA          (1 al norte)
2. AVANZA          (2 al norte)
3. AVANZA          (3 al norte)
4. GIRA_DERECHA    (ahora mira al este)
5. AVANZA          (1 al este)
6. AVANZA          (2 al este)
7. COGE_OBJETO
```
✅ También vale hacer primero el este y luego el norte, siempre que la cuenta de casillas (2 este, 3 norte) sea correcta y gires en el sentido adecuado. Verifica tu secuencia "ejecutándola" mentalmente casilla a casilla: esa técnica se llama **traza** y la usarás siempre para depurar.

---
🎉 **¡Módulo 01 completado!** Has aprendido a pensar antes de programar. Marca la casilla en el [[../../README|índice]] y sigue con [[../02 - Pseudocodigo y diagramas de flujo/README|el Módulo 02]].

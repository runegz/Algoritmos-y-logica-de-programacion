# Teoría · Pensamiento computacional

## 1. ¿Qué es un algoritmo?

Un **algoritmo** es una secuencia ordenada y finita de pasos, sin ambigüedad, que resuelve un problema o realiza una tarea.

Suena técnico, pero lo haces a diario. Mira esta receta para hacer un café:

```
1. Llenar la cafetera de agua.
2. Poner café molido en el filtro.
3. Encender la cafetera.
4. Esperar a que termine.
5. Servir en una taza.
```

Eso es un algoritmo. Tiene:
- Un **inicio** y un **final** (es *finito*).
- Pasos **ordenados** (no puedes servir antes de encender).
- Instrucciones **claras** (cada paso se entiende sin discusión).

> 💡 **Idea clave:** programar no es saber un lenguaje raro. Es saber describir *exactamente* cómo se resuelve algo. El lenguaje (Python) viene después; es solo el idioma en el que le cuentas tu algoritmo a la máquina.

## 2. Las 3 características de un buen algoritmo

Un ordenador es **literal y tonto**: hace exactamente lo que le dices, ni más ni menos. Por eso un algoritmo debe ser:

| Característica | Qué significa | Ejemplo de fallo |
|---|---|---|
| **Preciso** | Cada paso dice exactamente qué hacer | "Pon un poco de sal" → ¿cuánto es "un poco"? |
| **Finito** | Termina en algún momento | "Sigue sumando 1 para siempre" → nunca acaba |
| **Definido** | El mismo input siempre da el mismo resultado | Pasos que dependen del azar sin control |

Si le dices a una persona "ve a la tienda y compra leche", lo entiende. Si se lo dices a un ordenador, te preguntará: ¿qué tienda? ¿cómo llego? ¿qué hago si está cerrada? ¿qué es "leche"? **Esa obsesión por el detalle es la mentalidad que vas a desarrollar.**

## 3. Los 4 pilares del pensamiento computacional

Para atacar cualquier problema usamos cuatro herramientas mentales:

### 🧩 a) Descomposición
Partir un problema grande en problemas pequeños y manejables.

> Problema: "organizar una fiesta de cumpleaños".
> Descompuesto: invitados → comida → bebida → música → decoración → lugar.
> Cada trozo es más fácil de resolver que el todo.

### 🔁 b) Reconocimiento de patrones
Detectar cosas que se repiten o se parecen, para no reinventar la rueda.

> Si ya sabes ordenar una baraja de cartas, ese mismo método sirve para ordenar fichas de dominó, libros por altura o números. **El patrón "ordenar" se repite.**

### 🎭 c) Abstracción
Ignorar los detalles irrelevantes y quedarte con lo esencial.

> Un mapa de metro no muestra calles, ríos ni edificios reales. Solo muestra lo que importa para moverte: estaciones y líneas. Eso es abstracción: ocultar el ruido.

### 📜 d) Diseño de algoritmos
Crear la secuencia de pasos concreta que resuelve cada trozo.

Estos cuatro pilares se usan juntos, una y otra vez, durante toda tu carrera.

## 4. La secuencia: el orden importa (y mucho)

Los pasos de un algoritmo se ejecutan **uno tras otro, de arriba a abajo**, salvo que digamos lo contrario (eso lo veremos con condicionales y bucles).

Cambiar el orden cambia el resultado. Compara:

```
Algoritmo A              Algoritmo B
1. Ponte los calcetines  1. Ponte los zapatos
2. Ponte los zapatos     2. Ponte los calcetines
```

Mismos pasos, **orden distinto, resultado absurdo** en B. El ordenador no te avisará de que algo va mal: ejecutará B tal cual y te dejará con los calcetines por fuera. Tu trabajo es pensar el orden correcto.

## 5. El "qué" frente al "cómo"

- El **qué** es el problema: "quiero el número más grande de esta lista".
- El **cómo** es el algoritmo: "miro el primero, lo guardo como 'el mayor por ahora', y voy comparando con el resto; si encuentro uno más grande, actualizo".

Empezar por entender bien el **qué** (el problema, con todos sus casos) antes de lanzarte al **cómo** (la solución) es lo que distingue a un buen programador. Mucha gente escribe código antes de haber entendido el problema, y por eso falla.

> 🧠 **Regla de oro de este curso:** *Primero piensa, luego programa.* El código es la última parte, no la primera.

## Resumen

- Un **algoritmo** = pasos ordenados, finitos y sin ambigüedad para resolver algo.
- Debe ser **preciso, finito y definido**.
- Pensamiento computacional = **descomponer + reconocer patrones + abstraer + diseñar algoritmos**.
- El **orden** de los pasos cambia el resultado.
- **Primero el qué (problema), luego el cómo (solución).**

➡️ Sigue con [[ejemplos]].

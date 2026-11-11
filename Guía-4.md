<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Funciones en ANSI C</h1>
<p>Guía de estudio del cuarto examen de Introducción a la programación.
Universidad Autónoma de la Ciudad de México.</p>
<p>Los ejercicios de esta guía se encuentran en un documento PDF aparte.</p>
<h2>Contenido</h2>
<ol>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#por-qu%C3%A9-usar-funciones">Por qué usar funciones</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#sintaxis-de-una-funci%C3%B3n-prototipo-definici%C3%B3n-y-llamada">Sintaxis de una función: prototipo, definición y llamada</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#tipos-de-funciones-seg%C3%BAn-sus-par%C3%A1metros-y-su-retorno">Tipos de funciones según sus parámetros y su retorno</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#paso-de-par%C3%A1metros-por-valor">Paso de parámetros por valor</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#paso-de-par%C3%A1metros-por-direcci%C3%B3n">Paso de parámetros por dirección</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#%C3%A1mbito-y-vida-de-las-variables">Ámbito y vida de las variables</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#recursi%C3%B3n">Recursión</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#dise%C3%B1o-codificaci%C3%B3n-prueba-y-correcci%C3%B3n-con-funciones">Diseño, codificación, prueba y corrección con funciones</a></li>
<li><a href="https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#manejo-de-cadenas-de-caracteres">Manejo de cadenas de caracteres</a></li>
</ol>
<hr>
<h2>Por qué usar funciones</h2>
<p>Hasta ahora todos los programas vivían dentro de <code>main</code>. Con 20 líneas funciona, pero un programa de 500 líneas en un solo bloque es muy difícil de leer, de probar y de corregir. Si además se necesita el mismo cálculo en tres lugares, habría que copiarlo (y corregirlo) tres veces.</p>
<p>Una <strong>función</strong> es un bloque de instrucciones con nombre que resuelve una sola tarea. Se escribe una vez y se usa (se <strong>llama</strong>) cuantas veces haga falta. Desde la primera guía ya se usan funciones: <code>printf</code>, <code>scanf</code>, <code>sqrt</code> y <code>pow</code> las escribió alguien más. Ahora se escribirán funciones propias.</p>
<p>Dividir un problema grande en problemas pequeños se llama <strong>programación modular</strong> (divide y vencerás). Funciona como un restaurante que reparte el trabajo entre cocinero, mesero y cajero: cada quien hace una cosa y la hace bien.</p>
<hr>
<h2>Sintaxis de una función: prototipo, definición y llamada</h2>
<p>Toda función pasa por tres momentos: se <strong>declara</strong> (prototipo), se <strong>implementa</strong> (su cuerpo) y se <strong>llama</strong> (se usa). La ejecución siempre empieza en <code>main</code>, y <code>main</code> llama a las demás funciones.</p>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int cuadrado(int x);               /* 1. DECLARACION (lleva ; al final)      */

int main(void)
{
    int r;

    r = cuadrado(5);               /* 3. LLAMADA: 5 es el argumento          */
    printf("%d\n", r);             /* imprime 25                             */
    return 0;
}

int cuadrado(int x)                /* 2. IMPLEMENTACION: encabezado SIN ;    */
{
    return x * x;                  /* cuerpo: devuelve el resultado          */
}
</code></pre>
<h3>Partes de una función</h3>

Parte | Ejemplo | Descripción
-- | -- | --
Tipo de retorno | int | Tipo del valor que la función devuelve. Si no devuelve nada se escribe void.
Nombre | cuadrado | Identificador (mismas reglas que las variables). Debe describir la tarea.
Parámetros formales | int x | Variables locales de la función que reciben los datos; cada una con su tipo, separadas por comas. Si no hay datos: (void).
Argumentos | 5 | Los valores que se escriben en la llamada. Se copian a los parámetros, en orden.
Cuerpo | { ... } | Las instrucciones de la función; sus variables propias se declaran al inicio.
return | return x * x; | Termina la función de inmediato y entrega un solo valor a quien la llamó.


<h3>Reglas de las cadenas</h3>
<ul>
<li>No se comparan con <code>==</code>: <code>a == b</code> compara direcciones de memoria, no el texto. Se usa <code>strcmp(a, b) == 0</code>.</li>
<li>No se asignan con <code>=</code>: <code>nombre = "Ana";</code> es un error de compilación. Se usa <code>strcpy(nombre, "Ana");</code>.</li>
<li>Hay que verificar que el destino de <code>strcpy</code> y <code>strcat</code> tenga espacio suficiente, incluyendo el <code>'\0'</code>. Si no, se desborda y el programa falla.</li>
<li><code>'A'</code> (comillas simples) es un carácter, un número. <code>"A"</code> (comillas dobles) es una cadena de 2 bytes: <code>'A'</code> y <code>'\0'</code>.</li>
<li>Un arreglo se pasa a una función por dirección: la función trabaja con el original y puede modificarlo. Si solo debe leerlo, se declara el parámetro como <code>const char cad[]</code>.</li>
</ul>
<h3>Recorrer cadenas dentro de funciones</h3>
<p>El <code>'\0'</code> funciona como centinela: recorrer una cadena es un ciclo que se repite mientras no se llegue al <code>'\0'</code>, igual que en la guía de iteración.</p>
<pre><code class="language-c">int mi_strlen(const char cad[])
{
    int i = 0;

    while (cad[i] != '\0')
        i++;
    return i;
}

void reemplazar(char cad[], char viejo, char nuevo)
{
    int i;

    for (i = 0; cad[i] != '\0'; i++)
    {
        if (cad[i] == viejo)
            cad[i] = nuevo;
    }
}

/* uso:  mi_strlen("Programa") devuelve 8;
         con char f[] = "hola mundo"; reemplazar(f, ' ', '_'); queda "hola_mundo" */
</code></pre>
<hr>
<p>Profesor Jacobo Díaz, jacobo.diaz@uacm.edu.mx</p></body></html><!--EndFragment-->
</body>
</html># Funciones en ANSI C

Guía de estudio del cuarto examen de Introducción a la programación.
Universidad Autónoma de la Ciudad de México.

Los ejercicios de esta guía se encuentran en un documento PDF aparte.

## Contenido

1. [[Por qué usar funciones](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#por-qu%C3%A9-usar-funciones)](#por-qué-usar-funciones)
2. [[Sintaxis de una función: prototipo, definición y llamada](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#sintaxis-de-una-funci%C3%B3n-prototipo-definici%C3%B3n-y-llamada)](#sintaxis-de-una-función-prototipo-definición-y-llamada)
3. [[Tipos de funciones según sus parámetros y su retorno](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#tipos-de-funciones-seg%C3%BAn-sus-par%C3%A1metros-y-su-retorno)](#tipos-de-funciones-según-sus-parámetros-y-su-retorno)
4. [[Paso de parámetros por valor](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#paso-de-par%C3%A1metros-por-valor)](#paso-de-parámetros-por-valor)
5. [[Paso de parámetros por dirección](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#paso-de-par%C3%A1metros-por-direcci%C3%B3n)](#paso-de-parámetros-por-dirección)
6. [[Ámbito y vida de las variables](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#%C3%A1mbito-y-vida-de-las-variables)](#ámbito-y-vida-de-las-variables)
7. [[Recursión](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#recursi%C3%B3n)](#recursión)
8. [[Diseño, codificación, prueba y corrección con funciones](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#dise%C3%B1o-codificaci%C3%B3n-prueba-y-correcci%C3%B3n-con-funciones)](#diseño-codificación-prueba-y-corrección-con-funciones)
9. [[Manejo de cadenas de caracteres](https://claude.ai/chat/c870cfcc-cb49-4413-a427-76b9f57c0843#manejo-de-cadenas-de-caracteres)](#manejo-de-cadenas-de-caracteres)

---

## Por qué usar funciones

Hasta ahora todos los programas vivían dentro de `main`. Con 20 líneas funciona, pero un programa de 500 líneas en un solo bloque es muy difícil de leer, de probar y de corregir. Si además se necesita el mismo cálculo en tres lugares, habría que copiarlo (y corregirlo) tres veces.

Una **función** es un bloque de instrucciones con nombre que resuelve una sola tarea. Se escribe una vez y se usa (se **llama**) cuantas veces haga falta. Desde la primera guía ya se usan funciones: `printf`, `scanf`, `sqrt` y `pow` las escribió alguien más. Ahora se escribirán funciones propias.

Dividir un problema grande en problemas pequeños se llama **programación modular** (divide y vencerás). Funciona como un restaurante que reparte el trabajo entre cocinero, mesero y cajero: cada quien hace una cosa y la hace bien.

---

## Sintaxis de una función: prototipo, definición y llamada

Toda función pasa por tres momentos: se **declara** (prototipo), se **implementa** (su cuerpo) y se **llama** (se usa). La ejecución siempre empieza en `main`, y `main` llama a las demás funciones.

```c
#include <stdio.h>

int cuadrado(int x);               /* 1. DECLARACION (lleva ; al final)      */

int main(void)
{
    int r;

    r = cuadrado(5);               /* 3. LLAMADA: 5 es el argumento          */
    printf("%d\n", r);             /* imprime 25                             */
    return 0;
}

int cuadrado(int x)                /* 2. IMPLEMENTACION: encabezado SIN ;    */
{
    return x * x;                  /* cuerpo: devuelve el resultado          */
}
```

### Partes de una función

| Parte | Ejemplo | Descripción |
| --- | --- | --- |
| Tipo de retorno | `int` | Tipo del valor que la función devuelve. Si no devuelve nada se escribe `void`. |
| Nombre | `cuadrado` | Identificador (mismas reglas que las variables). Debe describir la tarea. |
| Parámetros formales | `int x` | Variables locales de la función que reciben los datos; cada una con su tipo, separadas por comas. Si no hay datos: `(void)`. |
| Argumentos | `5` | Los valores que se escriben en la llamada. Se copian a los parámetros, en orden. |
| Cuerpo | `{ ... }` | Las instrucciones de la función; sus variables propias se declaran al inicio. |
| `return` | `return x * x;` | Termina la función de inmediato y entrega un solo valor a quien la llamó. |

### Pseudocódigo y su equivalente en C

| Pseudocódigo | Código en C |
| --- | --- |
| `Función cuadrado(x: entero) devuelve entero`<br>`    Regresar x * x`<br>`Fin Función` | `int cuadrado(int x)`<br>`{`<br>`    return x * x;`<br>`}` |
| `Procedimiento saludar()`<br>`    ...`<br>`Fin Procedimiento` | `void saludar(void)`<br>`{`<br>`    ...`<br>`}` |
| `r ← cuadrado(5)` | `r = cuadrado(5);` |
| `Llamar saludar()` | `saludar();` |

### Reglas de las funciones

- El **prototipo** termina con `;`. La **definición** no lleva `;` después del encabezado.
- El tipo y el orden de los parámetros deben coincidir en el prototipo, la definición y la llamada.
- En el prototipo los nombres de los parámetros son opcionales: `int cuadrado(int);` es válido.
- El compilador lee de arriba hacia abajo, por lo que debe conocer el nombre, el tipo de retorno y los parámetros antes de ver la llamada. Sin prototipo, en ANSI C supone que la función devuelve `int` y puede dar resultados equivocados.
- `return` envía un solo valor y sale de inmediato: lo que esté después no se ejecuta.
- Una función `void` no se puede usar dentro de una expresión: `r = saludar();` es un error.
- En C no se puede definir una función dentro de otra.

---

## Tipos de funciones según sus parámetros y su retorno

| Tipo | Ejemplo de prototipo | Cuándo usarla |
| --- | --- | --- |
| Sin parámetros, sin retorno | `void mostrar_menu(void);` | Una tarea fija: imprimir un menú o una línea de guiones. |
| Con parámetros, sin retorno | `void mostrar_tabla(int n);` | Hace algo con los datos, pero no entrega un resultado. |
| Sin parámetros, con retorno | `int leer_edad(void);` | Obtiene un dato (por ejemplo, lo lee y lo valida). |
| Con parámetros, con retorno | `float promedio(float a, float b);` | Calcula y entrega un resultado. Es la más común. |

### Regla práctica

Si la función **calcula** algo, debe devolverlo con `return` y dejar que quien la llamó decida si lo imprime. Si su trabajo es **mostrar** algo, debe ser `void`. Mezclar ambas cosas (calcular e imprimir en la misma función) la hace difícil de reutilizar y de probar.

---

## Paso de parámetros por valor

Cuando se llama una función, C **copia** el valor de cada argumento en su parámetro. La función trabaja con la copia: lo que le pase a la copia no afecta a la variable original de quien la llamó.

```c
void intercambiar_valor(int a, int b)
{
    int t;

    t = a;
    a = b;
    b = t;
}

/* en main:  x = 3, y = 8;  intercambiar_valor(x, y);  printf("%d %d", x, y);  */
```

En este ejemplo existen cuatro variables en memoria mientras la función se ejecuta: `x` y `y` pertenecen a `main`, y `a` y `b` son copias que pertenecen a `intercambiar_valor`. Al terminar la función, `a` y `b` desaparecen y `x` y `y` conservan sus valores originales. Una función con parámetros por valor trabaja con fotocopias, no con los originales.

---

## Paso de parámetros por dirección

Para que una función modifique las variables de quien la llama, no se le entrega el valor sino la **dirección** (el lugar de memoria) donde vive la variable. Se necesitan tres piezas:

| Símbolo | Dónde se escribe | Significa | Ejemplo |
| --- | --- | --- | --- |
| `&x` | En la llamada | La dirección de `x` | `sumar10(&x);` |
| `int *p` | En el parámetro | `p` guarda la dirección de un entero | `void sumar10(int *p)` |
| `*p` | En el cuerpo | Lo que hay guardado en esa dirección | `*p = *p + 10;` |

```c
void sumar10(int *p)
{
    *p = *p + 10;
}

void intercambiar_dir(int *a, int *b)
{
    int t;

    t = *a;
    *a = *b;
    *b = t;
}

void dividir(int a, int b, int *cociente, int *residuo)
{
    *cociente = a / b;
    *residuo = a % b;
}

/* uso:  intercambiar_dir(&x, &y);
         dividir(17, 5, &c, &r);   */
```

### Comparación

| | Por valor | Por dirección |
| --- | --- | --- |
| ¿Qué recibe la función? | Una copia del valor | La dirección de la variable original |
| ¿Modifica la variable original? | No | Sí |
| En la llamada | `f(x)` | `f(&x)` |
| En el parámetro | `int a` | `int *a` |
| Uso típico | Datos de entrada | Resultados de salida o datos que deben cambiar |

### Relación con scanf

Por eso `scanf("%d", &edad);` lleva `&`: `scanf` es una función que necesita la dirección de `edad` para poder guardar ahí el dato.

Además, una función con `return` solo devuelve un valor. Con apuntadores puede "devolver" varios, como `dividir`, que entrega cociente y residuo a la vez.

---

## Ámbito y vida de las variables

| Tipo | Dónde se declara | Quién la ve | Cuánto vive |
| --- | --- | --- | --- |
| Local | Dentro de una función o bloque (los parámetros también son locales) | Solo esa función | Nace al entrar a la función y muere al salir: pierde su valor |
| Global | Fuera de todas las funciones | Todas las funciones | Todo el programa |
| `static` local | Dentro de una función, con la palabra `static` | Solo esa función | Todo el programa: conserva su valor entre llamadas |

```c
int g = 10;                     /* global */

int contar(void)
{
    static int veces = 0;       /* se inicializa UNA sola vez */
    veces++;
    return veces;
}

void f(void)
{
    int g = 5;                  /* local: "tapa" a la global  */
    g++;
    printf("%d ", g);
}

void h(void)
{
    g++;                        /* usa la global              */
    printf("%d ", g);
}
```

### Reglas del ámbito

- Si una variable local tiene el mismo nombre que una global, dentro de su función la local "tapa" a la global.
- Una variable local sin inicializar contiene "basura".
- Una variable `static` se inicializa una sola vez (y vale 0 si no se le da valor).
- Conviene evitar las globales: cualquier función puede cambiarlas y rastrear un error se vuelve muy difícil. Es mejor pasar los datos por parámetros.

---

## Recursión

Una función es **recursiva** cuando se llama a sí misma. Sirve para problemas que se expresan con una versión más pequeña del mismo problema: n! = n × (n − 1)!. Toda función recursiva necesita dos partes:

- **Caso base:** la situación más simple, que se resuelve directamente sin llamarse. Es lo que detiene la recursión.
- **Caso recursivo:** la función se llama a sí misma con un problema más pequeño, acercándose al caso base.

Si falta el caso base (o nunca se alcanza), las llamadas no terminan y el programa se cae por desbordamiento de la pila ("Segmentation fault"). Es el equivalente al ciclo infinito.

```c
long factorial_rec(int n)
{
    if (n <= 1)                        /* caso base      */
        return 1;
    return n * factorial_rec(n - 1);   /* caso recursivo */
}

int suma_rec(int n)                    /* 1 + 2 + ... + n */
{
    if (n == 0)                        /* caso base      */
        return 0;
    return n + suma_rec(n - 1);        /* caso recursivo */
}

/* La misma idea con ciclo (version iterativa): */
long factorial(int n)
{
    long fac = 1;
    int i;

    for (i = 2; i <= n; i++)
        fac *= i;
    return fac;
}
```

### Iteración y recursión

| | Iterativa (ciclo) | Recursiva |
| --- | --- | --- |
| Repite con | `while`, `do-while`, `for` | Llamadas a sí misma |
| Se detiene cuando | La condición del ciclo es falsa | Se llega al caso base |
| Memoria | Poca | Cada llamada pendiente ocupa memoria en la pila |
| Conviene cuando | Se sabe el número de vueltas (suele ser más eficiente) | El problema es naturalmente recursivo (factorial, Fibonacci, torres de Hanoi) |

---

## Diseño, codificación, prueba y corrección con funciones

Una función se prueba por separado, antes de integrarla al programa: se llama con valores normales, con 0, con 1 y con los valores frontera.

Ruta de trabajo:

1. Análisis E-P-S (entrada, proceso, salida) de cada función.
2. Diagrama de flujo (uno para `main` y uno por función).
3. Pseudocódigo.
4. Código en C (prototipos arriba, `main`, definiciones).
5. Tabla de casos de prueba.
6. Corrección.

Ejemplo de función probada por separado:

```c
int es_primo(int n)                  /* devuelve 1 si n es primo, 0 si no */
{
    int d;

    if (n < 2)
        return 0;
    for (d = 2; d * d <= n; d++)
    {
        if (n % d == 0)
            return 0;                /* encontro un divisor: no es primo */
    }
    return 1;
}
```

### Errores clásicos

| Error | Qué lo provoca | Cómo evitarlo |
| --- | --- | --- |
| Falta el prototipo | Llamar la función antes de declararla: el compilador supone que devuelve `int` | Escribir los prototipos antes de `main` |
| `;` en el encabezado de la definición | `int f(int x);` seguido de `{` es error de sintaxis | Solo el prototipo lleva `;` |
| Olvidar el `return` | La función devuelve basura | Toda función no `void` debe terminar en `return` en todos sus caminos |
| Argumentos en desorden o de más o de menos | No coinciden con el prototipo | Comparar la llamada con el prototipo |
| Esperar que cambie la variable (por valor) | Se modificó una copia | Usar apuntadores: `&` en la llamada y `*` en la función |
| `r = funcion_void();` | `void` no devuelve ningún valor | Solo llamarla: `funcion_void();` |
| División entera dentro de la función | `(a + b) / 2` con enteros trunca el resultado | Usar `2.0` o parámetros `float` |
| Recursión sin caso base | Las llamadas nunca terminan | Escribir primero el caso base y verificar que se alcanza |

---

## Manejo de cadenas de caracteres

Propósito: representar y manipular texto en ANSI C mediante arreglos de caracteres, usar las funciones de `string.h` y `ctype.h`, y escribir funciones que reciben cadenas como parámetro.

### Una cadena es un arreglo de char terminado en '\0'

C no tiene un tipo "cadena". Una **cadena** es un arreglo de caracteres que termina con el **carácter nulo** `'\0'` (código ASCII 0), que marca dónde acaba el texto. Por eso un arreglo para guardar n caracteres debe medir **n + 1**. Cada carácter es un número: su código ASCII, como se vio en la Unidad 1.

```c
char nombre[20];               /* espacio para 19 caracteres + '\0'     */
char saludo[] = "Hola";        /* C calcula el tamano: 5 (H o l a \0)   */
char palabra[8] = "Hola";      /* tamano 8: el resto se llena de '\0'   */
```

Contenido en memoria de `palabra`:

| Posición | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Carácter | `'H'` | `'o'` | `'l'` | `'a'` | `'\0'` | `'\0'` | `'\0'` | `'\0'` |
| Código ASCII | 72 | 111 | 108 | 97 | 0 | 0 | 0 | 0 |

El arreglo `palabra` mide 8, pero la cadena que contiene solo tiene 4 caracteres: `strlen(palabra)` vale 4 y `sizeof(palabra)` vale 8.

### Leer y mostrar cadenas

| Instrucción | Qué hace | Observaciones |
| --- | --- | --- |
| `scanf("%s", nombre);` | Lee una palabra: se detiene en el primer espacio | Sin `&` (el nombre del arreglo ya es una dirección). No revisa el tamaño: si se escribe más de lo que cabe, se desborda. Es mejor `scanf("%19s", nombre);` |
| `fgets(nombre, 20, stdin);` | Lee una línea completa (con espacios), máximo 19 caracteres | Guarda también el salto de línea `'\n'` si cupo |
| `printf("%s", nombre);` | Muestra la cadena hasta el `'\0'` | |
| `printf("%c", nombre[0]);` | Muestra un carácter | Se usa `%c`, no `%s` |

Nunca se debe usar `gets`: no controla el tamaño y fue eliminada del estándar actual de C.

### Funciones de string.h y ctype.h

| Función | Qué hace | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `strlen(c)` | Número de caracteres antes del `'\0'` (no lo cuenta) | `strlen("Hola")` | 4 |
| `strcpy(dest, orig)` | Copia `orig` en `dest` (incluye el `'\0'`) | `strcpy(a, "sol");` | `a` vale `"sol"` |
| `strcat(dest, orig)` | Pega `orig` al final de `dest` | Con `a = "sol"`: `strcat(a, "es");` | `a` vale `"soles"` |
| `strcmp(c1, c2)` | Compara en orden alfabético (ASCII): 0 si son iguales, negativo si `c1` va antes, positivo si `c1` va después | `strcmp("perro", "gato")` | Positivo |
| `toupper(c)` / `tolower(c)` | Convierten un carácter a mayúscula o minúscula (`ctype.h`) | `toupper('a')` | `'A'` |
| `isdigit(c)` / `isalpha(c)` | Distinguen si un carácter es dígito o letra; devuelven 0 (no) o distinto de 0 (sí) | `isdigit('7')` | Distinto de 0 |

### Reglas de las cadenas

- No se comparan con `==`: `a == b` compara direcciones de memoria, no el texto. Se usa `strcmp(a, b) == 0`.
- No se asignan con `=`: `nombre = "Ana";` es un error de compilación. Se usa `strcpy(nombre, "Ana");`.
- Hay que verificar que el destino de `strcpy` y `strcat` tenga espacio suficiente, incluyendo el `'\0'`. Si no, se desborda y el programa falla.
- `'A'` (comillas simples) es un carácter, un número. `"A"` (comillas dobles) es una cadena de 2 bytes: `'A'` y `'\0'`.
- Un arreglo se pasa a una función por dirección: la función trabaja con el original y puede modificarlo. Si solo debe leerlo, se declara el parámetro como `const char cad[]`.

### Recorrer cadenas dentro de funciones

El `'\0'` funciona como centinela: recorrer una cadena es un ciclo que se repite mientras no se llegue al `'\0'`, igual que en la guía de iteración.

```c
int mi_strlen(const char cad[])
{
    int i = 0;

    while (cad[i] != '\0')
        i++;
    return i;
}

void reemplazar(char cad[], char viejo, char nuevo)
{
    int i;

    for (i = 0; cad[i] != '\0'; i++)
    {
        if (cad[i] == viejo)
            cad[i] = nuevo;
    }
}

/* uso:  mi_strlen("Programa") devuelve 8;
         con char f[] = "hola mundo"; reemplazar(f, ' ', '_'); queda "hola_mundo" */
```

---

Profesor Jacobo Díaz, jacobo.diaz@uacm.edu.mx
# 3.5 Corrutinas

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Explicar qué es una corrutina y qué problema resuelve frente a los hilos y los *callbacks*.
- Definir y llamar funciones `suspend`.
- Explicar qué es un ámbito (`CoroutineScope`) y la concurrencia estructurada, y usar los ámbitos de Android: `viewModelScope` y `lifecycleScope`.
- Lanzar corrutinas con los constructores `launch`, `async` y `runBlocking`, y saber cuándo usar cada uno.
- Elegir el *dispatcher* adecuado (`Main`, `IO`, `Default`) y cambiar de hilo con `withContext`.

---

En el apartado anterior Room se negó a insertar una tarea desde el hilo principal, y lo resolvimos con un parche (`allowMainThreadQueries()`). Para hacerlo bien necesitamos ejecutar código **en segundo plano** y, cuando termine, **volver al hilo principal** para actualizar la interfaz. La herramienta que ofrece Kotlin para ello son las **corrutinas**.

Las corrutinas no son exclusivas de Room ni de Android: sirven para **cualquier tarea que tarde** (leer un fichero, descargar datos de internet, un cálculo pesado…). Por eso las estudiamos primero por separado y en el apartado 3.6 las aplicamos a la base de datos.

---

## 1. Qué es una corrutina

### 1.1 El problema: tareas largas

Ya sabemos que el hilo principal no debe bloquearse (apartado 3.4). La solución clásica es crear **otro hilo** para la tarea larga y, al terminar, pedir al hilo principal que actualice la interfaz:

```kotlin
// Forma clásica: hilos y callbacks
Thread {
    val tareas = dao.obtenerTodasLista()        // en un hilo secundario
    runOnUiThread {                             // vuelta al hilo principal
        adapter.actualizar(tareas)
    }
}.start()
```

Funciona, pero tiene problemas:

- Los **hilos son caros**: cada uno consume memoria y el sistema no puede crear miles.
- Con varias tareas encadenadas, el código se llena de *callbacks* anidados, difíciles de leer (el llamado ***callback hell***).
- **Nadie cancela el hilo** si el usuario sale de la pantalla: seguirá trabajando para nada y, al terminar, intentará actualizar una interfaz que ya no existe.

### 1.2 La solución: corrutinas

Una **corrutina** es una **tarea que puede suspenderse y reanudarse** más tarde, sin bloquear el hilo en el que se ejecuta. Mientras una corrutina está suspendida (esperando a la base de datos, por ejemplo), el hilo queda **libre** para hacer otras cosas, como dibujar la interfaz.

El mismo ejemplo con corrutinas:

```kotlin
viewModelScope.launch {                         // se lanza una corrutina
    val tareas = repositorio.obtenerTodas()     // se suspende sin bloquear
    _tareas.value = tareas                      // se reanuda aquí al terminar
}
```

Ventajas:

- **Código secuencial**: se lee de arriba abajo, como si fuera síncrono, sin *callbacks*.
- **Ligeras**: se pueden lanzar miles de corrutinas sobre unos pocos hilos.
- **Cancelación automática**: se asocian a un ámbito (la pantalla, el ViewModel) y se cancelan solas cuando este termina.

> 📝 **Para probar los ejemplos** de Kotlin puro de este apartado (los que tienen `fun main()`), usa el **Kotlin Playground** (play.kotlinlang.org), que ya incluye la biblioteca de corrutinas. En los proyectos Android, la biblioteca llega con las dependencias de `lifecycle` y `room-ktx`.

La documentación de Android las describe como un **patrón de diseño de concurrencia** que permite ejecutar código de forma asíncrona. La de Kotlin añade que una corrutina se parece a un hilo, porque es un bloque de código que se ejecuta a la vez que el resto, pero **no está ligada a ningún hilo concreto**: puede suspenderse en un hilo y **reanudarse en otro**.

> 📝 Las corrutinas no son la única forma de hacer trabajo asíncrono en Android. También se usan **LiveData** (como las consultas de Room del apartado 3.3), los **flujos** (`Flow`) y bibliotecas como **RxJava** o **Guava** (`ListenableFuture`). Las corrutinas son la opción recomendada hoy en Kotlin, y es la que usaremos.

### 1.3 Funciones `suspend`

Una **función de suspensión** se declara con la palabra clave **`suspend`**. Puede **suspender** la corrutina que la llama (por ejemplo, para esperar un resultado) sin bloquear el hilo:

```kotlin
suspend fun descargarNoticia(): String {
    delay(2000)                     // espera 2 s SIN bloquear el hilo
    return "Noticia descargada"
}
```

Reglas:

- Una función `suspend` **solo puede llamarse desde una corrutina o desde otra función `suspend`**. Si la llamas desde una función normal (por ejemplo, un `setOnClickListener`), el código no compila.
- `delay()` es la versión `suspend` de `Thread.sleep()`: **suspende** la corrutina, pero el hilo sigue libre. `Thread.sleep()` **bloquea** el hilo entero.
- Android Studio marca con un icono en el margen (una flecha con una línea curva) cada llamada a una función `suspend`.

---

## 2. Un primer ejemplo

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    println("1. Inicio")

    launch {
        delay(1000)
        println("3. Dentro de la corrutina")
    }

    println("2. Después de launch")
}
```

Salida:

```
1. Inicio
2. Después de launch
3. Dentro de la corrutina
```

`launch` **lanza** una corrutina y **continúa inmediatamente** con la línea siguiente, sin esperar a que termine. Un segundo después, la corrutina se reanuda e imprime su mensaje.

En este ejemplo aparecen los tres conceptos clave del apartado:

| Concepto | En el ejemplo | Pregunta que responde |
|----------|---------------|------------------------|
| **Ámbito** (*scope*) | El que crea `runBlocking` | ¿**Cuánto tiempo vive** la corrutina y quién la cancela? |
| **Constructor** (*builder*) | `runBlocking`, `launch` | ¿**Cómo se lanza** y qué devuelve? |
| **Dispatcher** | El hilo por defecto | ¿**En qué hilo** se ejecuta? |

---

## 3. Ámbito: `CoroutineScope`

Toda corrutina se lanza **dentro de un ámbito** (`CoroutineScope`). El ámbito **controla la vida** de las corrutinas que se lanzan en él: cuando el ámbito se **cancela**, se cancelan **todas** sus corrutinas.

Esto se llama **concurrencia estructurada**: las corrutinas no quedan "sueltas", sino que pertenecen a algo (una pantalla, un ViewModel) y terminan con él. Así se evita que sigan trabajando cuando ya no sirven.

### 3.1 Ámbitos de Android

Los componentes de arquitectura proporcionan ámbitos ya preparados y ligados al ciclo de vida:

| Ámbito | Dónde | Se cancela… | Uso |
|--------|-------|-------------|-----|
| **`viewModelScope`** | Dentro de un `ViewModel` | Cuando el ViewModel se destruye (`onCleared()`). | **El más habitual**: operaciones con datos (base de datos, red). Sobrevive al giro de pantalla. |
| `lifecycleScope` | En una actividad o fragmento | Cuando la actividad o el fragmento se destruye. | Tareas ligadas a la pantalla. |
| `viewLifecycleOwner.lifecycleScope` | En un fragmento | Cuando se destruye la **vista** del fragmento. | Tareas que tocan las vistas de un fragmento. |

```kotlin
class TareaViewModel(...) : ViewModel() {

    fun cargarDatos() {
        viewModelScope.launch {
            // Si el usuario sale de la pantalla, esta corrutina se cancela sola
        }
    }
}
```

> ✅ **En MVVM, las corrutinas se lanzan casi siempre en `viewModelScope`.** Si el usuario gira el dispositivo, la operación continúa (el ViewModel sobrevive); si sale de la pantalla, se cancela.

> ⚠️ **Evita `GlobalScope`.** Es un ámbito que vive mientras viva la app y que nunca se cancela: sus corrutinas quedan sueltas, que es justo lo que la concurrencia estructurada quiere evitar.

### 3.2 Cancelación

Al cancelar una corrutina (o su ámbito), las funciones `suspend` como `delay()` lanzan una `CancellationException` y la corrutina termina:

```kotlin
fun main() = runBlocking {
    val trabajo = launch {
        repeat(10) { i ->
            println("Trabajando $i")
            delay(300)
        }
    }
    delay(1000)
    trabajo.cancel()            // cancelamos la corrutina
    println("Cancelado")
}
```

Salida:

```
Trabajando 0
Trabajando 1
Trabajando 2
Trabajando 3
Cancelado
```

Con `viewModelScope` no hace falta llamar a `cancel()`: lo hace Android al destruir el ViewModel.

---

## 4. Constructores: `launch`, `async` y `runBlocking`

Un **constructor de corrutinas** (*coroutine builder*) es una función que **crea y lanza** una corrutina. Son la puerta de entrada desde el código normal al mundo de las corrutinas.

### 4.1 `launch`: lanzar y olvidar

Lanza una corrutina que **no devuelve ningún resultado** y continúa sin esperar. Devuelve un objeto **`Job`**, con el que se puede esperar a que termine (`join()`) o cancelarla (`cancel()`).

```kotlin
val trabajo: Job = viewModelScope.launch {
    repositorio.insertar(tarea)
}
```

Es el constructor que más usaremos: **insertar, actualizar, borrar**… operaciones de las que no necesitamos un resultado (la interfaz ya se enterará por el `LiveData`).

### 4.2 `async`: lanzar y obtener un resultado

Lanza una corrutina que **calcula un resultado**. Devuelve un objeto **`Deferred<T>`** (un resultado "diferido"), cuyo valor se obtiene con **`await()`**, que suspende hasta que esté listo.

Su gran utilidad es hacer **varias tareas en paralelo**:

```kotlin
import kotlinx.coroutines.*
import kotlin.system.measureTimeMillis

suspend fun obtenerPrecio(): Int { delay(1000); return 20 }
suspend fun obtenerUnidades(): Int { delay(1000); return 5 }

fun main() = runBlocking {
    // Una detrás de otra: unos 2000 ms
    val secuencial = measureTimeMillis {
        val precio = obtenerPrecio()
        val unidades = obtenerUnidades()
        println("Total: ${precio * unidades}")
    }
    println("Secuencial: $secuencial ms")

    // A la vez, con async: unos 1000 ms
    val paralelo = measureTimeMillis {
        val precio = async { obtenerPrecio() }
        val unidades = async { obtenerUnidades() }
        println("Total: ${precio.await() * unidades.await()}")
    }
    println("En paralelo: $paralelo ms")
}
```

### 4.3 `runBlocking`: solo fuera de Android

Lanza una corrutina y **bloquea el hilo actual** hasta que termina. Sirve para conectar el mundo normal con el de las corrutinas en una función `main` (como en nuestros ejemplos) o en **pruebas**.

> ⚠️ **Nunca uses `runBlocking` en el código de una app Android**: bloquearía el hilo principal, que es justo lo que queremos evitar.

### 4.4 Resumen de constructores

| Constructor | Devuelve | ¿Espera? | Uso |
|-------------|----------|----------|-----|
| `launch` | `Job` | No | Tareas sin resultado: guardar, borrar, actualizar. |
| `async` | `Deferred<T>` → `await()` | No (hasta `await()`) | Tareas con resultado, sobre todo varias en paralelo. |
| `runBlocking` | El resultado del bloque | **Sí, bloquea el hilo** | `main` y pruebas. Nunca en la app. |

> 📝 También existe la función `coroutineScope { ... }` (con minúscula), que **crea un ámbito dentro de una función `suspend`** y espera a que terminen todas las corrutinas lanzadas en él, sin bloquear el hilo. Se usa para agrupar varias subtareas con `async`.

---

## 5. Dispatchers y `withContext`

### 5.1 Dispatchers

Un **dispatcher** decide **en qué hilo o grupo de hilos** se ejecuta una corrutina. Hay tres principales:

| Dispatcher | Hilos | Para qué |
|------------|-------|----------|
| **`Dispatchers.Main`** | El **hilo principal** | Actualizar la interfaz y llamar a funciones `suspend` que no bloquean. Es el **predeterminado** de `viewModelScope` y `lifecycleScope`. |
| **`Dispatchers.IO`** | Un grupo de hilos para **entrada/salida** | Operaciones que **esperan**: base de datos, ficheros, red. |
| **`Dispatchers.Default`** | Un grupo de hilos para **cálculo** (tantos como núcleos) | Operaciones que **usan la CPU**: ordenar una lista enorme, procesar una imagen, cálculos pesados. |

Dos detalles más:

- **`Dispatchers.IO`** puede usar por defecto **hasta 64 hilos** (o tantos como núcleos tenga la CPU, si son más), porque sus tareas pasan la mayor parte del tiempo esperando.
- **`Dispatchers.Default`** es el que se usa **por defecto** cuando el ámbito no indica ningún dispatcher (por ejemplo, en `GlobalScope`). En cambio, `viewModelScope` y `lifecycleScope` usan `Dispatchers.Main`.

> 📝 Existe también `Dispatchers.Unconfined`, para casos muy específicos. No lo usaremos.

Se puede indicar el dispatcher al lanzar la corrutina:

```kotlin
viewModelScope.launch(Dispatchers.IO) {
    // todo este bloque se ejecuta en un hilo de IO
}
```

Pero esto tiene un problema: si al final hay que **actualizar la interfaz**, estamos en el hilo equivocado. Para eso existe `withContext`.

### 5.2 `withContext`: cambiar de hilo y volver

**`withContext(dispatcher) { ... }`** ejecuta un bloque en **otro dispatcher**, **suspende** la corrutina hasta que termina, **devuelve su resultado** y **vuelve** al dispatcher original:

```kotlin
viewModelScope.launch {                              // empieza en Main
    _cargando.value = true                           // Main: tocamos la interfaz

    val primos = withContext(Dispatchers.Default) {  // cambiamos a Default
        contarPrimosHasta(5_000_000)                 // cálculo pesado, fuera de Main
    }                                                // volvemos a Main con el resultado

    _resultado.value = primos                        // Main: actualizamos el estado
    _cargando.value = false
}
```

Es la forma idiomática: **la corrutina empieza y termina en el hilo principal**, y solo la parte pesada se ejecuta en otro hilo.

```mermaid
sequenceDiagram
    participant M as Hilo principal (Main)
    participant D as Hilo de cálculo (Default)
    M->>M: _cargando.value = true
    M->>D: withContext(Dispatchers.Default)
    Note over M: libre: dibuja la interfaz<br/>y responde al usuario
    D->>D: contarPrimosHasta(5_000_000)
    D-->>M: devuelve el resultado
    M->>M: _resultado.value = primos
```

> 📝 En otros materiales verás este mismo esquema escrito con `GlobalScope.launch(Dispatchers.Main) { val r = withContext(Dispatchers.Default) { ... } }`. La idea es idéntica: la corrutina empieza en el hilo principal y solo la parte costosa cambia de contexto. Pero en una app, sustituye `GlobalScope` por `viewModelScope` (o `lifecycleScope`), para que la corrutina se cancele cuando ya no sea necesaria.

### 5.3 Funciones *main-safe*

Una buena práctica es que **cada función `suspend` se encargue de su propio hilo** usando `withContext` por dentro. Así, quien la llame puede hacerlo tranquilamente desde el hilo principal: se dice que la función es ***main-safe***.

```kotlin
// En un repositorio: quien llame a esta función no tiene que preocuparse del hilo
suspend fun leerFichero(fichero: File): String = withContext(Dispatchers.IO) {
    fichero.readText()
}
```

> 📌 **Buena noticia para el apartado 3.6:** los métodos `suspend` de un DAO de Room **ya son *main-safe***. Room los ejecuta por sí mismo en un hilo de fondo, así que **no hace falta** envolverlos en `withContext(Dispatchers.IO)`.

---

## 6. Practica

**Parte A · Kotlin Playground**

1. Escribe un `main` con `runBlocking` que lance **tres** corrutinas con `launch`, con `delay` de 300, 100 y 200 ms, que impriman "A", "B" y "C". Antes de ejecutar, escribe en qué orden crees que aparecerán. Comprueba.
2. Repite el ejemplo de `async` del apartado 4.2 y comprueba los tiempos. Añade una tercera función `obtenerDescuento()` que tarde 1500 ms. ¿Cuánto tarda la versión secuencial? ¿Y la paralela?
3. Lanza una corrutina que imprima un contador cada 200 ms y cancélala a los 1100 ms. ¿Cuántos números imprime?
4. Imprime `Thread.currentThread().name` dentro de `launch(Dispatchers.Default)`, de `launch(Dispatchers.IO)` y dentro y fuera de un `withContext(Dispatchers.Default)`. Anota qué hilos aparecen.

**Parte B · Android**

Usa el proyecto **ContadorMVVM** del apartado 2.1:

5. Añade un botón **+1 lento** que llame a un método `incrementarLento()` del ViewModel. Este lanzará una corrutina en `viewModelScope` que espere 3 segundos con `delay` y después incremente el contador. Mientras espera, el botón debe estar deshabilitado (usa un `LiveData<Boolean>` `ocupado`).
6. Pulsa **+1 lento** y **gira el dispositivo** antes de que pasen los 3 segundos. ¿Se incrementa el contador? ¿Por qué?
7. Pulsa **+1 lento** y sal de la app con **Atrás** antes de los 3 segundos. Comprueba con un `Log.d` dentro de un `try { ... } finally { ... }` que la corrutina se ha cancelado.
8. Añade un botón **Contar primos** que cuente los números primos menores que 5 000 000. Hazlo primero **directamente** en el `setOnClickListener` (sin corrutinas) y observa cómo se congela la interfaz. Después muévelo al ViewModel con `viewModelScope.launch` y `withContext(Dispatchers.Default)` y muestra el resultado en un `TextView`.

---

## 7. Autoevaluación

1. ¿Qué es una corrutina? ¿Qué ventajas tiene frente a crear un `Thread` y usar *callbacks*?
2. ¿Qué es una función `suspend`? ¿Desde dónde se puede llamar?
3. ¿Qué diferencia hay entre `delay(1000)` y `Thread.sleep(1000)`?
4. ¿Qué es un `CoroutineScope`? ¿Qué significa "concurrencia estructurada"?
5. ¿Cuándo se cancelan las corrutinas lanzadas en `viewModelScope`? ¿Y en `lifecycleScope`? ¿Por qué en MVVM se prefiere `viewModelScope`?
6. ¿Qué diferencia hay entre `launch` y `async`? ¿Qué devuelve cada uno?
7. ¿Por qué no debe usarse `runBlocking` en una app Android?
8. ¿Qué dispatcher usarías para: (a) actualizar un `TextView`; (b) leer un fichero; (c) ordenar una lista de un millón de elementos; (d) consultar una base de datos?
9. ¿Qué hace `withContext`? ¿Qué significa que una función `suspend` sea *main-safe*?

---

## 📚 Para saber más (documentación oficial)

- [Corrutinas de Kotlin en Android](https://developer.android.com/kotlin/coroutines?hl=es-419) · Uso de corrutinas en Android: ámbitos, dispatchers y buenas prácticas.
- [Coroutines Basics](https://kotlinlang.org/docs/coroutines-basics.html) · Conceptos básicos de corrutinas en la documentación de Kotlin, con ejemplos ejecutables (en inglés).

---

⬅️ [3.4 Creación de la base de datos](03-4-creacion-base-datos.md) · 🏠 [Índice](../README.md) · ➡️ [3.6 Acceso asíncrono a la base de datos](03-6-acceso-asincrono.md)

# 3.2 Entidades

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Definir una entidad de Room a partir de una `data class` con la anotación `@Entity`.
- Configurar la clave primaria, incluida la autogenerada, y los nombres de tabla y columnas.
- Excluir propiedades de la tabla con `@Ignore` y declarar índices.
- Conocer qué tipos guarda Room directamente y cómo guardar otros con un `TypeConverter`.
- Relacionar dos entidades mediante una clave ajena.

---

Una **entidad** es una clase que representa una **tabla** de la base de datos. Cada **propiedad** de la clase es una **columna**, y cada **objeto** de la clase es una **fila**. Es lo que en SQL haríamos con un `CREATE TABLE`, pero escrito en Kotlin.

---

## 1. La entidad `Tarea`

Partimos de la clase de datos de MisTareas (apartado 2.2):

```kotlin
data class Tarea(
    val id: Int,
    val titulo: String,
    val hecha: Boolean = false
)
```

Para convertirla en entidad solo hay que **anotarla**:

```kotlin
// data/Tarea.kt
@Entity(tableName = "tareas")
data class Tarea(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,

    @ColumnInfo(name = "titulo")
    val titulo: String,

    val hecha: Boolean = false,

    @ColumnInfo(name = "fecha_creacion")
    val fechaCreacion: Long = System.currentTimeMillis()
)
```

A partir de esta clase, Room generará una tabla equivalente a esta:

```sql
CREATE TABLE tareas (
    id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    titulo TEXT NOT NULL,
    hecha INTEGER NOT NULL,
    fecha_creacion INTEGER NOT NULL
);
```

Veamos cada anotación.

---

## 2. Anotaciones de una entidad

### 2.1 `@Entity`: la tabla

Marca la clase como entidad. Sus parámetros más útiles:

| Parámetro | Para qué sirve | Por defecto |
|-----------|----------------|-------------|
| `tableName` | Nombre de la tabla. | El nombre de la clase (`Tarea`). |
| `primaryKeys` | Clave primaria **compuesta** por varias columnas. | — |
| `indices` | Índices para acelerar las búsquedas. | Ninguno |
| `foreignKeys` | Claves ajenas hacia otras tablas. | Ninguna |
| `ignoredColumns` | Propiedades que **no** se guardarán como columnas. Se usa sobre todo con propiedades **heredadas** de una clase padre, que no podemos anotar con `@Ignore`. | Ninguna |

> 💡 Es buena práctica dar a la tabla un nombre **en plural y en minúsculas** (`tareas`) con `tableName`, distinto del de la clase (`Tarea`, en singular, porque cada objeto es **una** tarea).

### 2.2 `@PrimaryKey`: la clave primaria

**Toda entidad necesita una clave primaria.** Se indica anotando la propiedad con `@PrimaryKey`.

Con `autoGenerate = true`, **SQLite asigna el valor** automáticamente al insertar (como `AUTOINCREMENT`). Para que funcione:

- La propiedad debe tener **valor por defecto `0`** (`val id: Int = 0`).
- Al insertar, se crea el objeto **sin indicar el id**: `Tarea(titulo = "Comprar pan")`. Room ve el `0` y entiende que debe generarlo.

```kotlin
val nueva = Tarea(titulo = "Comprar pan")   // id = 0 → Room genera 1, 2, 3...
```

Si la clave está formada por varias columnas, se declara en `@Entity`:

```kotlin
@Entity(tableName = "matriculas", primaryKeys = ["idAlumno", "idModulo"])
data class Matricula(
    val idAlumno: Int,
    val idModulo: Int,
    val nota: Double?
)
```

### 2.3 `@ColumnInfo`: las columnas

Por defecto, cada propiedad se convierte en una columna **con el mismo nombre**. `@ColumnInfo` permite cambiar ese nombre y otros detalles:

| Parámetro | Para qué sirve | Ejemplo |
|-----------|----------------|---------|
| `name` | Nombre de la columna. | `@ColumnInfo(name = "fecha_creacion")` |
| `defaultValue` | Valor por defecto **en SQL** (útil en migraciones). | `@ColumnInfo(defaultValue = "0")` |
| `index` | Crea un índice para esta columna. | `@ColumnInfo(index = true)` |

Así podemos seguir las convenciones de cada mundo: en Kotlin, *camelCase* (`fechaCreacion`); en SQL, *snake_case* (`fecha_creacion`).

> 📝 En SQLite, los nombres de tablas y columnas **no distinguen entre mayúsculas y minúsculas**: `TAREAS`, `Tareas` y `tareas` son la misma tabla.

> ⚠️ Room necesita **leer y escribir** las propiedades de la entidad, así que no pueden ser `private` (en Java, debían ser públicas o tener *getters* y *setters*). En una `data class` de Kotlin, las propiedades del constructor ya son públicas.

> ⚠️ **En las consultas SQL se usan los nombres de la tabla y de las columnas, no los de la clase y sus propiedades.** Con esta entidad escribiremos `SELECT * FROM tareas ORDER BY fecha_creacion`, no `FROM Tarea ORDER BY fechaCreacion`.

### 2.4 Nulos

Room respeta la **nulabilidad** de Kotlin:

- `val titulo: String` → columna `NOT NULL`.
- `val descripcion: String?` → columna que **admite `NULL`**.

### 2.5 `@Ignore`: propiedades que no se guardan

Si una propiedad no debe guardarse en la base de datos (porque se calcula o solo se usa en la interfaz), se marca con `@Ignore`. Debe tener un valor por defecto:

```kotlin
@Entity(tableName = "tareas")
data class Tarea(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val titulo: String,
    val hecha: Boolean = false
) {
    @Ignore
    var seleccionada: Boolean = false     // solo para la interfaz; no es una columna
}
```

> 📝 Una propiedad con `@Ignore` va en el **cuerpo** de la clase (`{ }`), no en el constructor, para que Room pueda crear los objetos usando el constructor con el resto de columnas.

### 2.6 Índices

Un **índice** acelera las búsquedas y ordenaciones por una columna (a costa de algo más de espacio y de inserciones algo más lentas). También permite exigir que un valor sea **único**:

```kotlin
@Entity(
    tableName = "usuarios",
    indices = [Index(value = ["email"], unique = true)]
)
data class Usuario(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val nombre: String,
    val email: String          // no puede haber dos usuarios con el mismo email
)
```

> 💡 En la documentación de Room (*Cómo definir datos con entidades Room*) encontrarás aspectos más avanzados, como las **tablas virtuales FTS** (*Full-Text Search*), que aceleran las búsquedas de texto completo.

---

## 3. Tipos de datos

Room sabe guardar directamente los tipos **básicos** de Kotlin:

| Tipo Kotlin | Tipo SQLite |
|-------------|-------------|
| `Int`, `Long`, `Short`, `Byte` | `INTEGER` |
| `Boolean` | `INTEGER` (0 / 1) |
| `Double`, `Float` | `REAL` |
| `String` | `TEXT` |
| `ByteArray` | `BLOB` |
| `enum class` | `TEXT` (el nombre de la constante) |

Por eso en `Tarea` hemos guardado la fecha como `Long` (milisegundos desde 1970, lo que devuelve `System.currentTimeMillis()`).

### 3.1 Otros tipos: `TypeConverter`

Si queremos usar un tipo que Room no conoce, como `LocalDate`, hay que decirle **cómo convertirlo** a un tipo básico y de vuelta. Para eso se escribe una clase con métodos anotados con `@TypeConverter`:

```kotlin
// data/Convertidores.kt
class Convertidores {

    @TypeConverter
    fun fechaATexto(fecha: LocalDate?): String? = fecha?.toString()      // "2026-12-06"

    @TypeConverter
    fun textoAFecha(texto: String?): LocalDate? = texto?.let { LocalDate.parse(it) }
}
```

Y se registra en la base de datos (apartado 3.4) con `@TypeConverters(Convertidores::class)`. Desde ese momento, cualquier entidad puede tener propiedades de tipo `LocalDate`.

> 📝 `java.time.LocalDate` está disponible directamente a partir de Android 8 (API 26). Si el `minSdk` de tu proyecto es menor, guarda las fechas como `Long`.

---

## 4. Relaciones entre entidades

Las tablas se relacionan con **claves ajenas**, igual que en cualquier base de datos relacional. Por ejemplo, para que cada tarea pertenezca a una categoría:

```kotlin
@Entity(tableName = "categorias")
data class Categoria(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val nombre: String
)

@Entity(
    tableName = "tareas",
    foreignKeys = [
        ForeignKey(
            entity = Categoria::class,
            parentColumns = ["id"],
            childColumns = ["id_categoria"],
            onDelete = ForeignKey.CASCADE      // al borrar la categoría, se borran sus tareas
        )
    ],
    indices = [Index("id_categoria")]          // recomendado en toda clave ajena
)
data class Tarea(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val titulo: String,
    val hecha: Boolean = false,
    @ColumnInfo(name = "id_categoria") val idCategoria: Int
)
```

| Valor de `onDelete` | Qué pasa con las tareas al borrar su categoría |
|---------------------|-----------------------------------------------|
| `ForeignKey.CASCADE` | Se borran también. |
| `ForeignKey.SET_NULL` | Su `id_categoria` pasa a `NULL` (la propiedad debe ser `Int?`). |
| `ForeignKey.RESTRICT` | No se permite borrar la categoría mientras tenga tareas. |
| `ForeignKey.NO_ACTION` (por defecto) | Se comprueba al final de la operación; si queda alguna tarea huérfana, se produce un error. |

> 📝 **Room no guarda objetos dentro de objetos.** Una entidad `Tarea` no puede tener una propiedad `val categoria: Categoria`; tiene el **id** de la categoría. Para obtener una tarea "con su categoría" se hace una consulta con `JOIN` en el DAO o se usan las clases de relación de Room (`@Relation`), que puedes consultar en la documentación.

En MisTareas mantendremos una sola tabla para centrarnos en lo esencial.

---

## 5. Practica

Continúa con el proyecto **MiBiblioteca**:

1. Crea el paquete `data` y, en él, la entidad `Libro` (tabla `libros`) con: `id` autogenerado, `titulo`, `autor`, `anio` (columna `anio_publicacion`), `leido` (por defecto `false`), `valoracion` (`Int?`, de 1 a 5, nula si no se ha leído) y `fechaAlta` (`Long`, columna `fecha_alta`).
2. Escribe el `CREATE TABLE` que generará Room para tu entidad y compáralo con el que escribiste en el apartado 3.1.
3. Añade un índice sobre la columna `autor`, porque será habitual buscar por ella. ¿Por qué no tendría sentido que fuera `unique`?
4. Añade una propiedad `@Ignore` llamada `expandido` (`Boolean`) para usarla más adelante en la interfaz.
5. Crea una entidad `Genero` (`id`, `nombre` único) y relaciona `Libro` con ella mediante una clave ajena `id_genero`, de forma que al borrar un género sus libros queden **sin género** (no se borren). ¿Qué tipo debe tener `idGenero`?
6. **Reto:** cambia `fechaAlta` a `LocalDate` y escribe el `TypeConverter` necesario.

---

## 6. Autoevaluación

1. ¿Qué representan en la base de datos una clase entidad, una de sus propiedades y uno de sus objetos?
2. ¿Qué dos condiciones hay que cumplir para que funcione `@PrimaryKey(autoGenerate = true)`? ¿Cómo se crea entonces una tarea nueva?
3. En una consulta SQL sobre la entidad `Tarea` de este apartado, ¿se escribe `FROM Tarea` o `FROM tareas`? ¿Y `fechaCreacion` o `fecha_creacion`? ¿Por qué?
4. ¿Cómo indica Room si una columna admite `NULL`?
5. ¿Para qué sirve `@Ignore` y dónde debe declararse la propiedad?
6. ¿Cómo guarda Room un `Boolean`? ¿Y una fecha de tipo `LocalDate`?
7. ¿Para qué sirve un índice? ¿Qué añade `unique = true`?
8. Explica qué ocurre con las tareas de una categoría al borrarla, según el valor de `onDelete`: `CASCADE`, `SET_NULL` y `RESTRICT`.

---

## 📚 Para saber más (documentación oficial)

- [Cómo definir datos con entidades Room](https://developer.android.com/training/data-storage/room/defining-data?hl=es-419) · Claves primarias, columnas, índices y propiedades ignoradas.
- [Biblioteca de persistencia Room](https://developer.android.com/training/data-storage/room?hl=es-419) · Introducción a Room, configuración y sus tres componentes.

---

⬅️ [3.1 SQLite y Room](03-1-sqlite-y-room.md) · 🏠 [Índice](../README.md) · ➡️ [3.3 Objetos de acceso a datos (DAO)](03-3-dao.md)

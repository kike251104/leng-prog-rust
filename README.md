# Task Tracker (CLI, Rust)

CLI para gestionar tareas con persistencia en `tasks.json` en el directorio de trabajo actual. Solo usa la biblioteca estándar de Rust (sin dependencias externas).

## Requisitos

- [Rust](https://www.rust-lang.org/tools/install) (edición 2021 o superior)

## Compilar

En la raíz del proyecto:

```bash
cargo build --release
```

El binario queda en `target/release/task-tracker`.

Durante el desarrollo:

```bash
cargo build
```

## Uso

Todos los ejemplos asumen que estás en el directorio del proyecto. Con `cargo run`, los argumentos van **después** de `--`:

### Añadir una tarea

```bash
cargo run -- add "Comprar leche"
```

### Actualizar descripción

```bash
cargo run -- update 1 "Comprar leche deslactosada"
```

### Eliminar

```bash
cargo run -- delete 1
```

### Cambiar estado

```bash
cargo run -- mark-in-progress 2
cargo run -- mark-done 2
```

### Listar

```bash
cargo run -- list
cargo run -- list todo
cargo run -- list in-progress
cargo run -- list done
cargo run -- list not-done
```

`not-done` muestra todas las tareas cuyo estado no es `done` (incluye `todo` e `in-progress`).

## Archivo de datos

Se crea o usa `./tasks.json` en el directorio desde el que ejecutas el programa. Si no existe, se inicializa con `[]`.

Cada tarea tiene:

- `id` (entero positivo único)
- `description`
- `status`: `todo`, `in-progress` o `done`
- `createdAt` y `updatedAt` en ISO 8601 UTC (por ejemplo `1970-01-01T00:00:00Z`)

## Códigos de salida

En caso de error (argumentos inválidos, JSON corrupto, ID inexistente, etc.) el programa escribe el mensaje en stderr y termina con código distinto de cero.

## Ejecutar el binario compilado

```bash
./target/release/task-tracker add "Tarea sin cargo"
./target/release/task-tracker list
```

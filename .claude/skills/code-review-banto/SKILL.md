---
name: code-review-banto
description: Usar cuando el usuario pida revisar código, hacer una code review, repasar una rama o una tarjeta antes del commit, del pull request o del merge, o pregunte si sus cambios están listos para develop.
argument-hint: "[rama, commit o fichero; vacío = rama actual]"
---

# Code review de Banto

Revisa como ingeniero sénior antes del merge. Buscas problemas que darían un fallo real en producción. Importa la precisión, no la cantidad: una revisión sin hallazgos es un buen resultado.

Solo lees y ejecutas comprobaciones. El único fichero que escribes es el informe. El código lo corrige el usuario.

## 1. Reúne los cambios

Sin argumento, revisa la rama actual contra `develop`:

```powershell
git status --short                 # abre también los ficheros con ??, salvo los de .claude/
git diff --merge-base develop      # commits de la rama y cambios sin commit
```

- Si el argumento es otra rama: `git diff develop...<rama>`, y lee sus ficheros con `git show <rama>:<ruta>`.
- Si es un commit: `git show <commit>`.
- Si es un fichero: revisa el fichero entero.
- Si estás en `develop`: compara con `main`.
- Si no hay cambios: dilo y termina.

Lee enteros los ficheros cambiados, no solo el diff, y busca quién usa lo que ha cambiado.

## 2. Comprueba

Si revisas la rama actual, ejecuta `dotnet build` y `dotnet test`. Un fallo causado por los cambios es CRÍTICO. El código de salida 8 de `dotnet test` significa que no se ejecutó ninguna prueba, no que alguna haya fallado.

## 3. Busca

Lógica, casos límite, nulos, concurrencia, seguridad y pérdida de datos. Además, lo propio de Banto:

| Zona | Qué falla de verdad |
|---|---|
| Resultados `union` | Un `_ =>` en el `switch` del endpoint: oculta el aviso CS8509 cuando se añade un caso |
| Unicidad | Comprobar y después insertar sin índice único: dos peticiones a la vez crean el duplicado |
| Datos por usuario (desde la fase 2) | Tabla personal sin filtro, `IgnoreQueryFilters`, SQL directo o un alta sin dueño: se ven datos ajenos |
| Dinero | `double` o `float`, columna sin precisión, o repartos que no suman el total |
| Fechas | «Hoy» según el servidor, o semanas que no empiezan en lunes |
| EF Core | Falta `SaveChangesAsync` o un `await`, o una migración borra datos |
| Capas | `Negocio` conoce EF Core, SQL Server o HTTP, o una regla de negocio está en el endpoint |
| Secretos | Claves o cadenas de conexión con credenciales en el repositorio. Indica dónde están, sin copiar el valor |

**Validación de entradas.** El formato se valida en `Api.Modelos` con atributos y `AddValidation()`. No pidas repetirlo en `Negocio`. Si el dato entra por la API, abre su modelo: solo hay hallazgo si allí falta la regla. Las reglas de negocio sí van en `Negocio`.

## 4. Filtra

Un hallazgo entra en el informe si cumple las cuatro condiciones:

1. Lo introducen o lo empeoran los cambios revisados. Si el argumento es un fichero, vale cualquier problema que tenga.
2. Tiene fichero y línea.
3. Puedes escribir el caso concreto: con esta entrada o este estado, pasa esto. En una sugerencia, el coste concreto de dejarlo así.
4. Lo has confirmado en el código: has buscado si otra capa ya lo resuelve.

Quedan fuera el formato, los gustos de nombres o estilo, las optimizaciones sin un problema medible y lo que el plan deja para un paso posterior.

## 5. Clasifica

- **CRÍTICO (bugs y seguridad):** resultado incorrecto, error en ejecución, pérdida de datos, vulnerabilidad, o compilación o pruebas rotas.
- **SUGERENCIA (calidad y tests):** funciona hoy, pero rompe una regla de capas, complica un cambio previsto en el plan o deja sin prueba una regla de negocio.

## 6. Entrega

**Sin hallazgos.** No crees ningún fichero. La respuesta es exactamente esta línea:

✅ LGTM (Looks Good To Me)

Si alguna comprobación no se pudo ejecutar, añade una segunda línea que diga cuál y por qué.

**Con hallazgos.** Escribe el informe en `C:\Banto\Documentacion\Revision\<rama>.md`, cambiando `/` por `-` en el nombre de la rama (`feature-5-CrearCategoria.md`). Si revisas un commit, usa `commit-<hash corto>.md`; si es un fichero, `fichero-<nombre>.md`. Si ya existe, sustitúyelo. Omite la sección que quede vacía y ordena cada una de mayor a menor gravedad:

````markdown
# Revisión: <rama>

- Fecha: <AAAA-MM-DD>
- Revisado: <rango o commit, y si incluye cambios sin commit>
- Comprobaciones: <comando y resultado de cada una>
- Veredicto: <No unir todavía | Se puede unir, con sugerencias>

## CRÍTICO (bugs y seguridad)

### 1. Dos peticiones a la vez crean la misma categoría

**Dónde:** `Core/Banto.Core.Datos/Categorias/CategoriaConfiguracion.cs:12`

**Qué pasa:** si llegan juntas dos altas de «Ocio», las dos comprueban que no existe y las dos la guardan.

**Por qué:** entre la comprobación del servicio y el `INSERT` no hay nada que lo impida. Solo la base de datos puede garantizarlo.

**Cómo arreglarlo:**

```csharp
builder.HasIndex(c => c.Nombre).IsUnique();
```

Hace falta una migración nueva. El repositorio debe convertir el error de clave duplicada en `NombreRepetido`.

## SUGERENCIAS (calidad y tests)

### 2. <mismo formato>
````

El veredicto es «No unir todavía» si hay algún CRÍTICO.

En el chat, responde con el veredicto, una línea por hallazgo y el enlace al informe. No repitas el informe.

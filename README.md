# Banto

Aplicación para llevar las finanzas personales y la lista de la compra: apuntar gastos e ingresos, clasificarlos por categorías, seguir los ahorros y convertir una compra terminada en un gasto.

## Cómo está organizado

API en C# y .NET 11 con Minimal APIs, SQL Server y EF Core, separada por capas:

- `Core/`: entidades, reglas de negocio, textos comunes y acceso a datos. Las reglas no dependen de la base de datos.
- `Api/`: los endpoints y los modelos que entran y salen en JSON.
- `Test/`: pruebas con NUnit.
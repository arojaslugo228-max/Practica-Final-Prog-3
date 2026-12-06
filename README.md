# Proyecto Final - Programación 3

Aplicación de consola en C# que simula el **listado diario de ventas** de una empresa (ABC Company). Modela clientes, productos y facturas a partir de un archivo de ejemplo en Excel, aplicando los pilares de la **Programación Orientada a Objetos** y los principios **SOLID**.

## Qué hace

- Registra clientes, productos y formas de pago en memoria (sin base de datos).
- Crea facturas con varios detalles (producto, cantidad, precio).
- Calcula el monto de cada línea y el total de la factura según la forma de pago.
- Muestra los datos en consola.

## Entidades

`Cliente`, `Direccion`, `Provincia`, `Municipio`, `Sector`, `TipoTelefono`, `Telefono`, `Correo`, `Marca`, `TipoProducto`, `Producto`, `FormaPago`, `Factura` y `DetalleDeFactura`.

Las relaciones se manejan con llaves foráneas (Ids), como en una base de datos relacional.

## Pilares de la POO

- **Encapsulamiento:** propiedades con validación (por ejemplo, el precio no puede ser negativo).
- **Herencia:** `EntidadBase` → `CatalogoBase` → entidades como `Provincia`, `Marca` o `Producto`.
- **Abstracción:** clases base abstractas e interfaces.
- **Polimorfismo:** `MostrarDescripcion()` se implementa distinto en cada entidad, y cada forma de pago calcula el total a su manera.

## Principios SOLID

- **S:** las entidades guardan datos y `FacturaServicio` se encarga de calcular las facturas.
- **O:** se pueden agregar formas de pago nuevas implementando `IMetodoPago`, sin modificar el servicio.
- **L:** cualquier implementación de `IMetodoPago` o hija de `CatalogoBase` puede usarse donde se espera su base.
- **I:** interfaces pequeñas (`IRepositorio<T>` e `IMetodoPago`).
- **D:** el servicio depende de interfaces recibidas por constructor, no de clases concretas.

## Estructura

```
Proyecto-final/
├── Entidades/       Clases del modelo
├── Interfaces/      IRepositorio<T>, IMetodoPago
├── Repositorios/    Repositorio genérico en memoria
├── Servicios/       FacturaServicio y formas de pago
└── Program.cs       Datos de prueba y salida en consola
```

## Cómo ejecutarlo

1. Clona el repositorio:
   ```
   git clone [(https://github.com/arojaslugo228-max/Practica-Final-Prog-3)]
   ```
2. Abre la solución en **Visual Studio** (.NET 10).
3. Ejecuta con **Ctrl + F5**.

## Autor

[Angel Rojas] - [SD-2025-02129] - Programación 3 - [Universidad Ufhec]

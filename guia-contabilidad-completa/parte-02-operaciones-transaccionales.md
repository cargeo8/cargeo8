# Parte 02: Operaciones Transaccionales

## 1) Ciclo de Venta al Contado
### Entradas Contables
- Se registran las ventas en efectivo, afectando las cuentas de ingresos y caja.
- **Código de Cuenta**: 401 (Ventas), 101 (Caja).

### Procedimiento Almacenado SQL: sp_RegistrarVentaContado
```sql
CREATE PROCEDURE sp_RegistrarVentaContado
    @monto DECIMAL(10,2),
    @fecha DATE
AS
BEGIN
    INSERT INTO Ventas (Monto, Fecha, Tipo)
    VALUES (@monto, @fecha, 'Contado');
    UPDATE Cuentas
    SET Saldo = Saldo + @monto
    WHERE Codigo = 101;
END
```

### Ejemplo Práctico
- Si se vende un producto por $100, se registrarían las siguientes entradas contables:
  - Debe: Caja (101) $100
  - Haber: Ventas (401) $100

## 2) Ciclo de Venta al Crédito
### Entradas Contables
- Se registran las ventas a crédito afectando las cuentas de ingresos y cuentas por cobrar.
- **Código de Cuenta**: 401 (Ventas), 120 (Cuentas por Cobrar).

### Generación de Plan de Pagos
- Se genera un plan de pagos mensual con intereses aplicados.

### Procedimiento Almacenado SQL: sp_GenerarPlanPagos
```sql
CREATE PROCEDURE sp_GenerarPlanPagos
    @monto DECIMAL(10,2),
    @tasaInteres DECIMAL(5,2),
    @numCuotas INT
AS
BEGIN
    DECLARE @cuota DECIMAL(10,2);
    SET @cuota = @monto / @numCuotas + (@monto * @tasaInteres / 100);
    -- Lógica para registrar cada cuota generada
END
```

### Ejemplo Práctico
- Si se vende un producto por $1,000 a 10 meses con un interés del 5%, la cuota mensual sería:
  - Cuota = ($1,000 / 10) + ($1,000 * 0.05) = $105

## 3) Ciclo de Compras Nacional e Internacional
### Entradas Contables
- Registro de compras afectando cuentas de inventario y proveedores.
- **Código de Cuenta**: 601 (Compras), 201 (Cuentas por Pagar).

### Ejemplo Práctico
- Para una compra de $500 de inventario:
  - Debe: Inventario (601) $500
  - Haber: Cuentas por Pagar (201) $500

## 4) Ciclo de Cobranza e Intereses
### Entradas Contables
- Registro de cobros a clientes y cálculo de intereses.
- **Código de Cuenta**: 120 (Cuentas por Cobrar), 701 (Intereses Ganados).

### Ejemplo Práctico
- Se cobra $100 a un cliente con interés de $5.
  - Debe: Caja (101) $105
  - Haber: Cuentas por Cobrar (120) $100
  - Haber: Intereses Ganados (701) $5

## 5) Ciclo de Pagos a Proveedores
### Entradas Contables
- Registro de pagos a proveedores.
- **Código de Cuenta**: 201 (Cuentas por Pagar), 101 (Caja).

### Ejemplo Práctico
- Se paga $500 a un proveedor:
  - Debe: Cuentas por Pagar (201) $500
  - Haber: Caja (101) $500

## 6) Ciclo de Nómina
### Entradas Contables
- Registro de pagos de nómina afectando cuentas de gastos y caja.
- **Código de Cuenta**: 703 (Gastos de Nómina), 101 (Caja).

### Ejemplo Práctico
- Se paga $1,000 en nómina:
  - Debe: Gastos de Nómina (703) $1,000
  - Haber: Caja (101) $1,000

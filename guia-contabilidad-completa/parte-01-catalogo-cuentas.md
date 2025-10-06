# PARTE 01: ANÁLISIS COMPLETO DEL CATÁLOGO DE CUENTAS

## Introducción
El catálogo de cuentas es una herramienta fundamental en la contabilidad que permite clasificar y organizar todas las cuentas utilizadas en una empresa. En este análisis completo, abordaremos más de 3,200 cuentas contables, estructuradas jerárquicamente en 5 niveles, y un sistema de codificación por rama que mapea más de 25 agencias.

## Estructura Jerárquica
A continuación, se presenta la estructura jerárquica del catálogo de cuentas:

1. Activos
   - 1.1 Activos Corrientes
   - 1.2 Activos No Corrientes
2. Pasivos
   - 2.1 Pasivos Corrientes
   - 2.2 Pasivos No Corrientes
3. Patrimonio
4. Ingresos
5. Gastos
6. Cuentas de Cierre

## Naturaleza de las Cuentas
Las cuentas pueden clasificarse en dos categorías según su naturaleza:
- **Cuentas de Débito**: Activos y Gastos.
- **Cuentas de Crédito**: Pasivos, Patrimonio e Ingresos.

## Desglose de Clases de Cuentas
### Clase 1: Activos
- Ejemplo de cuenta: 1001 - Caja 
- SQL: `SELECT * FROM cuentas WHERE tipo = 'Activo' AND clase = 1;`

### Clase 2: Pasivos
- Ejemplo de cuenta: 2001 - Proveedores 
- SQL: `SELECT * FROM cuentas WHERE tipo = 'Pasivo' AND clase = 2;`

### Clase 3: Patrimonio
- Ejemplo de cuenta: 3001 - Capital Social 
- SQL: `SELECT * FROM cuentas WHERE tipo = 'Patrimonio' AND clase = 3;`

### Clase 4: Ingresos
- Ejemplo de cuenta: 4001 - Ventas 
- SQL: `SELECT * FROM cuentas WHERE tipo = 'Ingreso' AND clase = 4;`

### Clase 5: Gastos
- Ejemplo de cuenta: 5001 - Gastos de Administración 
- SQL: `SELECT * FROM cuentas WHERE tipo = 'Gasto' AND clase = 5;`

### Clase 6: Cuentas de Cierre
- Ejemplo de cuenta: 6001 - Pérdidas y Ganancias 
- SQL: `SELECT * FROM cuentas WHERE tipo = 'Cierre' AND clase = 6;`

## Ejemplos Prácticos
A continuación, se presentan ejemplos de transacciones reales:
- **Ejemplo 1**: Compra de mercancía a crédito.
- **Ejemplo 2**: Pago de servicios públicos.

## Diagramas Visuales
Se incluirán diagramas ASCII para ilustrar la relación entre las diferentes cuentas y su clasificación.

## Conclusión
El análisis del catálogo de cuentas es esencial para la correcta gestión financiera de una empresa. Esta herramienta permite una mejor toma de decisiones y un control más efectivo sobre las cuentas contables.
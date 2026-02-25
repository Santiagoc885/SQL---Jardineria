#### By: Developer Román Santiago Chaparro
# Consultas Básicas

## 1 Oficinas

Devuelve el código de oficina y la ciudad

`
SELECT codigo_oficina, ciudad
    FROM oficina;
`



## 2 Oficinas en España

Ciudad y teléfono de las oficinas en España

`
SELECT ciudad, telefono
    FROM oficina
        WHERE pais = 'España';
`



## 3 Empleados y Jefes

Empleados cuyo jefe tiene código 7

`
SELECT nombre, apellido1, apellido2, email
    FROM empleado
        WHERE codigo_jefe = 7;
`



## 4 El Gran Jefe

Jefe de la empresa (sin jefe asignado)

`
SELECT puesto, nombre, apellido1, apellido2, email
    FROM empleado
        WHERE codigo_jefe IS NULL;
`


## 5 No Comerciales

Empleados que no sean "Representante Ventas"

`
SELECT nombre, apellido1, apellido2, puesto
    FROM empleado
        WHERE puesto <> 'Representante Ventas';
`



## 6 Clientes Nacionales

Clientes españoles

`
SELECT nombre_cliente
    FROM cliente
        WHERE pais = 'España';
`



## 7 Estados de Pedido

Estados distintos de los pedidos

`
SELECT DISTINCT estado
    FROM pedido;
`



## 8 Pagos 2008

Clientes que realizaron pagos en 2008 (sin repetir)

`
SELECT DISTINCT codigo_cliente
    FROM pago
        WHERE YEAR(fecha_pago) = 2008;
`



## 9 Pedidos Rechazados

Pedidos rechazados en 2009

`
SELECT *
    FROM pedido
        WHERE estado = 'Rechazado'
            AND YEAR(fecha_pedido) = 2009;
`



## 10 Entregas de Enero

Pedidos entregados en enero de cualquier año

`
SELECT *
    FROM pedido
        WHERE MONTH(fecha_entrega) = 1;
`



## 11 Paypal 2008

Pagos realizados en 2008 vía PayPal, ordenados de mayor a menor

`
SELECT *
    FROM pago
        WHERE forma_pago = 'PayPal'
            AND YEAR(fecha_pago) = 2008
        ORDER BY total DESC;
`



## 12 Formas de Pago

Formas de pago sin repetir

`
SELECT DISTINCT forma_pago
    FROM pago;
`



## 13 Stock Ornamental

Productos ornamentales con stock mayor a 100, ordenados por precio
descendente

`
SELECT nombre, cantidad_en_stock, precio_venta
    FROM producto
        WHERE gama = 'Ornamentales'
            AND cantidad_en_stock > 100
        ORDER BY precio_venta DESC;
`



## 14 Clientes Madrid

Clientes de Madrid cuyo representante tenga código 11 o 30

`
SELECT nombre_cliente
    FROM cliente
        WHERE ciudad = 'Madrid'
            AND codigo_empleado_rep_ventas IN (11, 30);
`

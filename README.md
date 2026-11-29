# Registro de Ventas en Solana con PDAs

## Descripción del proyecto

Este proyecto consiste en un sistema de registro de ventas desarrollado en Solana utilizando Rust, Anchor y Program Derived Addresses (PDAs).

Su función principal es permitir el registro de un negocio, la administración de clientes y el control de las ventas realizadas.

## Objetivo

Desarrollar un programa que permita organizar la información de un negocio mediante cuentas en la blockchain de Solana, utilizando PDAs para almacenar y relacionar los datos del registro, los clientes y las ventas.

## Tecnologías utilizadas

- Solana
- Rust
- Anchor Framework
- Solana Playground
- GitHub

## Funcionalidades principales

El programa cuenta con las siguientes instrucciones:

- `crear_registro`: permite crear un registro para un negocio.
- `crear_cliente`: permite agregar clientes al registro.
- `registrar_venta`: permite guardar una venta asociada a un cliente.
- `hacer_devolucion`: permite realizar una devolución.
- `cambiar_monto`: permite modificar el monto de una venta.
- `eliminar_cliente`: permite eliminar un cliente cuando cumple con las condiciones establecidas.

## Mejora implementada

Se agregó la instrucción `eliminar_cliente` como una mejora al funcionamiento original del proyecto.

Esta modificación permite eliminar un cliente únicamente cuando no tiene compras registradas ni información en su historial de ventas.

Antes de realizar la eliminación, el programa comprueba que se cumplan ambas condiciones. Si el cliente todavía tiene ventas registradas, la operación se rechaza y muestra el error correspondiente.

También se actualiza la lista de clientes del registro para mantener la información organizada.

### Validaciones agregadas

- `ClienteConVentas`: se genera cuando se intenta eliminar un cliente que todavía tiene ventas registradas.
- `ClienteNoRegistrado`: se genera cuando el cliente no se encuentra dentro del registro.

## Compilación

El programa fue compilado utilizando Solana Playground.

El resultado obtenido fue:

`Build successful`

Esto confirma que el código pudo compilar correctamente.

## Red y despliegue

**Red prevista:** Solana Devnet.

**Program ID generado:**

`GLoMvawgu7S665HBaVqnvh32cwHkH5T5dVbsCfHa3Scb`

**Estado del despliegue:** Desplegado y verificado correctamente en Solana Devnet..

## Evidencias

En este apartado se agregarán capturas de pantalla que permitan comprobar:

- La compilación exitosa del programa.
- El despliegue en Solana Devnet.
- El registro de clientes y ventas.
- La validación que impide eliminar clientes que tienen ventas registradas.

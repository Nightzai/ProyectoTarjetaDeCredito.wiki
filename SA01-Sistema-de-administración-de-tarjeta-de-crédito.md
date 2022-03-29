### Sistema de administración de tarjeta de crédito

## Identificación 

| Campo| Información|
| -----| ---- |
| Autor | Emmanuel Carrillo - 29/03/2022 |
| Nombre | Sistema de administración de tarjeta de crédito |
| Descripción | Crear una aplicación para administrar una Tarjeta de crédito, para crear se requiere tipo de identificación, nombres completos y el salario actual. Automáticamente se asigna un número de tarjeta que puede ser VISA o MASTER de 16 dígitos, una fecha de creación, y el salario. Se asigna automáticamente un cupo deberá ser el doble o el triple del salario. Se tiene que permitir realizar compras que disminuyen el cupo y pagar a la tarjeta. |
| Datos entrada| Número de identificación, nombres completos, el salario actual, valor de compra y valor a ingresar a la tarjeta.|
| Datos salida| Número de tarjeta que puede ser VISA o MASTER de 16 dígitos, la fecha de creación, el salario mas el cupo asignado a la tarjeta, salario después de compra y salario después de pago. |
| Actor | Usuario |
| Requerimiento  base  | RQ01 RQ02|
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup| ![Mockup](https://user-images.githubusercontent.com/99364432/160251052-a98c6592-6745-4a8c-a752-ca7622d0ed5b.PNG)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada. |  |
| 2. Hacer Click en botón Crear tarjeta. | 3. Validar que los datos no estén vacíos. |
| | 4. Generar numero de tarjeta de 16 dígitos, fecha de creación y asignar salario más cuota permitida. |
| | 5. Imprimir los datos del número de la tarjeta, fecha de creación y salario más cuota permitida. |
| 6. Registrar valor de la compra. |
| 7. Hacer Click en botón comprar. |
| | 8. Validar que los datos no estén vacíos. |
| | 9. Validar que los datos no superen lo permitido. |
| | 10. Generar resta de valores entre saldo y el de la compra. |
| | 11. Imprimir nuevo saldo de tarjeta. |
| 12. Registrar valor de pago a tarjeta. |
| 13. Hacer Click en botón pagar. |
| | 14. Validar datos no estén vacíos. |
| | 15. Sumar pago al saldo de la tarjeta. |
| | 16. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno. |
|  | 3.2. Mensaje en pantalla "Datos vacíos". |
|  | 3.3. Volver a la pantalla de crear tarjeta de crédito. |
| 8. Los datos no son vacíos. | 8.1. No almaceno. |
|  | 8.2. Mensaje en pantalla "Datos vacíos". |
|  | 8.3. Volver a la pantalla de realizar compra. |
| 9. La compra supere lo permitido. | 9.1. Compra supera el monto permitido de la tarjeta. |
|  | 9.2. Mensaje en pantalla “El monto a gastar supera lo permitido”. |
|  | 9.3. Volver a pantalla de digitación de precio de la compra. |
| 14. Los datos no son vacíos. | 14.1. No almaceno. |
|  | 14.2. Mensaje en pantalla "Datos vacíos". |
|  | 14.3. Volver a la pantalla de pago de tarjeta. |




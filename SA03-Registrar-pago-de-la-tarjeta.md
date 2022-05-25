### Pagar la Tarjeta

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Registrar pago la tarjeta |
| Descripción | Se debe permitir pagar a la tarjeta, si la tarjeta existe se permite digitar el valor a pagar a la tarjeta, se adiciona el valor del pago al cupo de la tarjeta, no puede ser cero el monto ingresado ni puede ser negativo, el valor a pagar ingresado no debe ser mayor a la deuda que posea la tarjeta. |
| Datos entrada| Identificación, tipo de identificación y valor a ingresar a la tarjeta.|
| Datos salida| Cupo disponible después de realizar el pago y valor de la deuda. |
| Actor | Usuario |
| Requerimiento  base  | RQ03|
| Precondiciones  | Generación de la tarjeta de crédito, generación de deuda y validación de la existencia de la tarjeta. |
| Postcondiciones | Regresar a la pantalla principal |
| Mockup| ![image](https://user-images.githubusercontent.com/99364432/170124729-9ee4bc55-5d94-4d99-9d70-9a70d2ff43b6.png)|
| Autor| Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón pagar. |
| | 2. Validar datos no estén vacíos, sean negativos, sean cero o la deuda sea cero. |
| | 3. Sumar pago al saldo de la tarjeta y restar pago a la deuda. |
| | 4. Imprimir nuevo saldo de tarjeta y nuevo valor de la deuda. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Los datos no son vacíos, son negativos o son cero | 2.1. No almaceno, es cero o es negativo o la deuda es cero. |
|  | 2.2. Mensaje en pantalla "No se puede proceder con el pago" ó "No hay deuda a pagar" ó "No se puede proceder con el pago, valor no valido". |
|  | 2.3. Volver a la pantalla principal. |





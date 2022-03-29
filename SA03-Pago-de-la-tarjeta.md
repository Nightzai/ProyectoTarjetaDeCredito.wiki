### Pagar la Tarjeta

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Pagar la Tarjeta |
| Autor| Emmanuel Carrillo - 29/03/2022 |
| Descripción | Se debe permitir pagar a la tarjeta. Se adiciona el valor del pago al de la tarjeta, puede ser cero el monto ingresado, pero no puede ser negativo. |
| Datos entrada| Monto a ingresar a la tarjeta.|
| Datos salida| Cupo disponible después de realizar después de pago. |
| Actor | Usuario |
| Requerimiento  base  | RQ03|
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup| ![Mockup](https://user-images.githubusercontent.com/99364432/160251052-a98c6592-6745-4a8c-a752-ca7622d0ed5b.PNG)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón pagar. |
| | 2. Validar datos no estén vacíos o sean negativos. |
| | 3. Sumar pago al saldo de la tarjeta. |
| | 4. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos o son negativos | 3.1. No almaceno o es negativo. |
|  | 3.2. Mensaje en pantalla "Datos no validos". |
|  | 3.3. Volver a la pantalla de pago de tarjeta. |





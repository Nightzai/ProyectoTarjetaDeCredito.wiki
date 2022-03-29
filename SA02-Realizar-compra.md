### Realizar compra 

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Realizar compra |
| Autor | Emmanuel Carrillo - 29/03/2022 |
| Descripción | Se tiene que permitir realizar compras que disminuyan el cupo, esto por medio de una diferencia entre el cupo actual y el valor de la compra, puede ser el valor de la compra cero, pero no puede ser negativo. |
| Datos entrada| Valor de compra|
| Datos salida| Cupo actual después de compra. |
| Actor | Usuario |
| Requerimiento  base  |RQ02|
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup| ![Mockup](https://user-images.githubusercontent.com/99364432/160251052-a98c6592-6745-4a8c-a752-ca7622d0ed5b.PNG)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón comprar. |
| | 2. Validar que los datos no estén vacíos o no sean negativos. |
| | 3. Validar que los datos no superen lo permitido. |
| | 4. Generar diferencia entre el cupo actual y el de la compra. |
| | 5. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Los datos son vacíos o son negativos. | 2.1. No almaceno o son datos negativos. |
|  | 2.2. Mensaje en pantalla "Datos no validos". |
|  | 2.3. Volver a la pantalla de realizar compra. |
| 3. La compra supere lo permitido. | 3.1. Compra supera el monto permitido de la tarjeta. |
|  | 3.2. Mensaje en pantalla “El monto a gastar supera lo permitido”. |
|  | 3.3. Volver a pantalla de digitación de precio de la compra. |



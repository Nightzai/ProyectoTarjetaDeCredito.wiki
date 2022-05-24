### Registrar compras 

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Registrar compras |
| Descripción | Se tiene que permitir realizar compras que disminuyan el cupo, se ingresa el valor de la compra y por medio de una diferencia entre el cupo actual en la tarjeta y el valor de la compra se genera el nuevo valor del cupo en la tarjeta, la compra no puede ser cero, no puede ser negativo y que la compra no debe superar el cupo disponible. |
| Datos entrada| Valor de compra|
| Datos salida| Cupo actual después de compra y deuda. |
| Actor | Usuario |
| Requerimiento  base  |RQ02|
| Precondiciones  | Generación de la tarjeta de crédito, validación de la existencia de la tarjeta. |
| Postcondiciones | Regresar a la pantalla principal |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/170125011-13f350c3-4a3c-4f66-9fc0-5e4d16605e6c.png)|
| Autor | Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón comprar. |
| | 2. Validar que los datos no estén vacíos, no sea cero o no sean negativos. |
| | 3. Validar que los datos no superen lo permitido o que no este sin cupo la tarjeta. |
| | 4. Generar diferencia entre el cupo actual y el de la compra. |
| | 5. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Los datos son vacíos, son negativos o son cero. | 2.1. No almaceno, son datos negativos ó son cero. |
|  | 2.2. Mensaje en pantalla "No se puede proceder con la compra, valor no valido" ó "No se puede proceder con la compra". |
|  | 2.3. Volver a la pantalla principal. |
| 3. La compra supera el cupo disponible en la tarjeta. | 3.1. Compra supera el cupo disponible en la tarjeta. |
|  | 3.2. Mensaje en pantalla “No se puede proceder con la compra” ó "La tarjeta no tiene cupo". |
|  | 3.3. Volver a la pantalla principal. |



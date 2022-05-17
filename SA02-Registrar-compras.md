### Registrar compras 

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Registrar compras |
| Descripción | Se tiene que permitir realizar compras que disminuyan el cupo, esto por medio de una diferencia entre el cupo actual en la tarjeta y el valor de la compra, puede ser el valor de la compra cero, pero no puede ser negativo y que la compra no supere el cupo permitido. |
| Datos entrada| Valor de compra|
| Datos salida| Cupo actual después de compra. |
| Actor | Usuario |
| Requerimiento  base  |RQ02|
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/164356058-8be8b999-6fe6-43c2-83b6-0cf0dbfd80c5.png)|
| Autor | Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón comprar. |
| | 2. Validar que los datos no estén vacíos o no sean negativos. |
| | 3. Validar que los datos no superen lo permitido o que no este sin cupo la tarjeta. |
| | 4. Generar diferencia entre el cupo actual y el de la compra. |
| | 5. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Los datos son vacíos o son negativos. | 2.1. No almaceno o son datos negativos. |
|  | 2.2. Mensaje en pantalla "Datos no validos". |
|  | 2.3. Volver a la pantalla de realizar compra. |
| 3. La compra supera el cupo disponible en la tarjeta. | 3.1. Compra supera el cupo disponible en la tarjeta. |
|  | 3.2. Mensaje en pantalla “No se puede proceder con la compra”. |
|  | 3.3. Volver a la pantalla de realizar compra. |



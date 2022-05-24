### Registrar compras 

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Registrar compras |
| Descripción | Se busca si la tarjeta existe, si existe muestra el cupo disponible y con este se tiene que permitir realizar compras que disminuyan el cupo, se ingresa el valor de la compra y por medio de una diferencia entre el cupo actual en la tarjeta y el valor de la compra se genera el nuevo valor del cupo en la tarjeta, la compra no puede ser cero, no puede ser negativo y que la compra no debe superar el cupo disponible. |
| Datos entrada| Identificación, tipo de identificación y valor de compra|
| Datos salida| Cupo actual después de compra. |
| Actor | Usuario |
| Requerimiento  base  |RQ02|
| Precondiciones  | Generación de la tarjeta de crédito, validación de la existencia de la tarjeta. |
| Postcondiciones | Regresar a la pantalla principal |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/164356058-8be8b999-6fe6-43c2-83b6-0cf0dbfd80c5.png)|
| Autor | Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón comprar. |
| | 2. Buscar si la tarjeta de crédito existe. |
| | 3. Validar que los datos no estén vacíos, no sea cero o no sean negativos. |
| | 4. Validar que los datos no superen lo permitido o que no este sin cupo la tarjeta. |
| | 5. Generar diferencia entre el cupo actual y el de la compra. |
| | 6. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Buscar si la tarjeta existe. | 2.1. La tarjeta no existe. |
|  | 2.2. Mensaje en pantalla "La tarjeta no existe, por favor, cree la tarjeta". |
|  | 2.3. Volver a la pantalla de crear tarjeta. |
| 3. Los datos son vacíos, son negativos o son cero. | 2.1. No almaceno, son datos negativos o son cero. |
|  | 3.2. Mensaje en pantalla "Datos no validos". |
|  | 3.3. Volver a la pantalla de realizar compra. |
| 4. La compra supera el cupo disponible en la tarjeta. | 3.1. Compra supera el cupo disponible en la tarjeta. |
|  | 4.2. Mensaje en pantalla “No se puede proceder con la compra”. |
|  | 4.3. Volver a la pantalla de realizar compra. |



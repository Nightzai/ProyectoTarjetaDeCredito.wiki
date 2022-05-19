### Pagar la Tarjeta

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Registrar pago la tarjeta |
| Descripción | Se debe permitir pagar a la tarjeta, para ello se busca si la tarjeta existe, si existe se permite digitar el valor a pagar a la tarjeta, se adiciona el valor del pago al cupo de la tarjeta, no puede ser cero el monto ingresado ni puede ser negativo, el valor a pagar ingresado no debe ser mayor a la deuda que posea la tarjeta. |
| Datos entrada| Identificación, tipo de identificación y valor a ingresar a la tarjeta.|
| Datos salida| Cupo disponible después de realizar el pago. |
| Actor | Usuario |
| Requerimiento  base  | RQ03|
| Precondiciones  | Generación de la tarjeta de crédito y generación de deuda. |
| Postcondiciones | Regresar a la pantalla principal |
| Mockup| ![image](https://user-images.githubusercontent.com/99364432/164356092-4c7963a9-4149-4093-bd4d-795359fb3961.png)|
| Autor| Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click en botón pagar. |
| | 2. Buscar si la tarjeta existe. |
| | 3. Validar datos no estén vacíos, sean negativos o cero. |
| | 4. Sumar pago al saldo de la tarjeta. |
| | 5. Imprimir nuevo saldo de tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Buscar la tarjeta | 2.1. La tarjeta no existe. |
|  | 2.2. Mensaje en pantalla "La tarjeta no existe, por favor cree la tarjeta". |
|  | 2.3. Volver a la pantalla de crear tarjeta. |
| 3. Los datos no son vacíos, son negativos o son cero | 3.1. No almaceno, es cero o es negativo. |
|  | 3.2. Mensaje en pantalla "No se puede proceder con el pago". |
|  | 3.3. Volver a la pantalla de pago de tarjeta. |





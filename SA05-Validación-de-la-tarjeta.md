### Validar existencia de la tarjeta
## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Registrar compras |
| Descripción | Se valida la existencia de la tarjeta con el numero de identificación y se selecciona el tipo, se compara con tarjetas almacenadas, si existe se permite realizar compras o pagos relacionados a las deudas y cupos de las respectivas tarjetas. |
| Datos entrada| Numero de identificación, tipo de identificación|
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  |RQ05|
| Precondiciones  | Generación de la tarjeta de crédito. |
| Postcondiciones | Regresar a la pantalla principal. |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/170125011-13f350c3-4a3c-4f66-9fc0-5e4d16605e6c.png)|
| Autor | Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos de identificación. |
| 2. Hacer click en botón Comprobar Tarjeta. |
| | 3. Validar que los datos no estén vacíos. |
| | 4. Validar que los datos esten vinculados a una tarjeta existente. |
| | 5. Activar funciones de pago y compra. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos. | 3.1. No se digitaron o seleccionaron datos. |
|  | 3.2. Mensaje en pantalla "Por favor digite su identificación" ó "Por favor seleccione un  tipo de tarjeta". |
|  | 3.3. Volver a la pantalla principal. |
| 4. La tarjeta no existe. | 4.1. La identificación digitada no esta vinculada a ninguna tarjeta |
|  | 4.2. Mensaje en pantalla “No hay tarjetas vinculadas a la identificación digitada, por favor cree la tarjeta”. |
|  | 4.3. Volver a la pantalla principal. |



### Sistema de administración de tarjeta de crédito

## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Crear tarjeta de credito |
| Autor| Emmanuel Carrillo - 29/03/2022 |
| Descripción | Crear una aplicación para administrar una Tarjeta de crédito, para crear se requiere tipo de identificación, nombres completos y el salario actual. Automáticamente se asigna un número de tarjeta que puede ser VISA o MASTER de 16 dígitos, una fecha de creación, y el salario. Se asigna automáticamente un cupo deberá ser el doble o el triple del salario. |
| Datos entrada| Número de identificación, nombres completos, el salario.|
| Datos salida| Número de tarjeta que puede ser VISA o MASTER de 16 dígitos, la fecha de creación, el salario mas el cupo asignado a la tarjeta. |
| Actor | Usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup| ![Mockup](https://user-images.githubusercontent.com/99364432/160251052-a98c6592-6745-4a8c-a752-ca7622d0ed5b.PNG)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada. |  |
| 2. Hacer click en botón Crear tarjeta. | 3. Validar que los datos no estén vacíos. |
| | 4. Generar numero de tarjeta de 16 dígitos, fecha de creación y asignar salario más cuota permitida. |
| | 5. Imprimir los datos del número de la tarjeta, fecha de creación y salario más cuota permitida. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos o salario negativo. | 3.1. No almaceno o salario es negativo. |
|  | 3.2. Mensaje en pantalla "Datos no validos". |
|  | 3.3. Volver a la pantalla de crear tarjeta de crédito. |





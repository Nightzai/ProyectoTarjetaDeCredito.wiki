### Creación de tarjeta de crédito
## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Crear tarjeta de crédito |
| Autor| Emmanuel Carrillo - 29/03/2022 |
| Descripción | Para crear se ingresa el tipo de identificación, nombres completos y el salario. Automáticamente se asigna un número de tarjeta que puede ser VISA o MASTER de 16 dígitos, una fecha de creación, y el cupo en relación al salario. Se asigna automáticamente un cupo deberá ser el doble o el triple del salario, validar si ya se creo una tarjeta con la identificación creada. |
| Datos entrada| Número de identificación, tipo de identificación, nombres completos, el salario, tipo de tarjeta a solicitar.|
| Datos salida| Número de tarjeta que puede ser VISA o MASTER de 16 dígitos, la fecha de creación, el salario mas el cupo asignado a la tarjeta. |
| Actor | Usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/164356024-0f4a9104-be4a-47aa-b7f2-5a6a41fbd31b.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada. |  |
| 2. Hacer click en botón Crear tarjeta. | 3. Validar que los datos no estén vacíos o la identificación ya este asociada a una tarjeta. |
| | 4. Generar numero de tarjeta de 16 dígitos, fecha de creación y asignar salario más cuota permitida. |
| | 5. Imprimir los datos del número de la tarjeta, fecha de creación y salario más cuota permitida. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos o salario negativo o ya la identificación se uso para crear otra tarjeta. | 3.1. No almaceno o salario es negativo o la identificación ya esta asociada a una tarjeta. |
|  | 3.2. Mensaje en pantalla "Datos no validos". |
|  | 3.3. Volver a la pantalla de crear tarjeta de crédito. |





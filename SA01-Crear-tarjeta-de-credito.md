### Creación de la tarjeta de crédito
## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Crear tarjeta de crédito |
| Descripción | Para crear se ingresa la identificación, nombres completos, el salario,  se selecciona el tipo de identificación y el tipo de tarjeta. Automáticamente se asigna un número de tarjeta de 16 dígitos y el tipo de tarjeta puede ser VISA o MASTERCARD dependiendo de lo seleccionado, se genera una fecha de creación y el cupo en relación al salario. El cupo asignado deberá ser el doble o el triple del salario, validar si ya se creo con anterioridad una tarjeta con la identificación digitada. |
| Datos entrada| Número de identificación, tipo de identificación, nombres completos, el salario, tipo de tarjeta a solicitar.|
| Datos salida| Número de tarjeta que puede ser VISA o MASTER de 16 dígitos, la fecha de creación, el salario mas el cupo asignado a la tarjeta. |
| Actor | Usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/164356024-0f4a9104-be4a-47aa-b7f2-5a6a41fbd31b.png)|
| Autor| Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada. |  |
| 2. Hacer click en botón Crear tarjeta. | 3. Validar que los datos no estén vacíos o el salario sea cero. |
| | 4. Generar numero de tarjeta de 16 dígitos, fecha de creación y cuota disponible. |
| | 5. Imprimir los datos del número de la tarjeta, fecha de creación y cupo generado. |
| | 6. Generar archivo plano con los datos de la tarjeta creados. |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos o salario negativo o el salario sea cero. | 3.1. No almaceno o salario es negativo o el salario sea cero. |
|  | 3.2. Mensaje en pantalla "Datos no validos". |
|  | 3.3. Volver a la pantalla de crear tarjeta de crédito. |





### Creación de la tarjeta de crédito
## Identificación 

| Campo| Información|
| -----| ---- |
| Nombre | Crear tarjeta de crédito |
| Descripción | Para crear se ingresa la identificación, nombres completos, el salario, se selecciona el tipo de identificación y el tipo de tarjeta, el salario debe ser mínimo un millón. Automáticamente se asigna un número de tarjeta de 16 dígitos y el tipo de tarjeta puede ser VISA o MASTERCARD dependiendo de lo seleccionado, se genera una fecha de creación y el cupo en relación al salario. El cupo asignado es el triple del salario digitado, se valida si ya se creo con anterioridad una tarjeta con la identificación digitada. |
| Datos entrada| Número de identificación, tipo de identificación, nombres completos, el salario, tipo de tarjeta a solicitar.|
| Datos salida| Número de tarjeta que puede ser VISA o MASTER de 16 dígitos, la fecha de creación, el salario mas el cupo asignado a la tarjeta. |
| Actor | Usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A|
| Postcondiciones | Regresar a la pantalla principal |
| Mockup|![image](https://user-images.githubusercontent.com/99364432/170122773-38922306-def7-423f-83f8-62fd85fee239.png)|
| Autor| Emmanuel Carrillo - 29/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada. |  |
| 2. Hacer click en botón Crear Tarjeta. | 3. Validar que los datos no estén vacíos o el salario sea cero o menor de 1'000.000. |
| | 4. Validar que la identificación no este usada por otra tarjeta.|
| 5. Generar numero de tarjeta de 16 dígitos, fecha de creación y cuota disponible. | 5. Imprimir los datos del número de la tarjeta, fecha de creación y cupo generado. |
| | 6. Generar archivo plano con los datos de la tarjeta creados. |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos o salario negativo o el salario sea cero o menor de 1'000.000. | 3.1. No almaceno o salario es negativo o el salario es cero o menor de 1'000.000. |
|  | 3.2. Mensaje en pantalla "Campos Vacios o Datos no Validos" ó "Minimo debe ingresar un salario de 1'000.000 para solicitar la tarjeta de credito" ó "Elija el tipo de documento" ó "Elija el tipo de tarjeta". |
|  | 3.3. Volver a la pantalla principal. |
|4. Validar que la identificación no este usada| 4.1. La identificación ya esta usada por otra tarjeta. |
|| 4.2. Mensaje en pantalla "Ya existe una tarjeta vinculada a la identificación digitada".
|| 4.3. Volver a la pantalla principal. |





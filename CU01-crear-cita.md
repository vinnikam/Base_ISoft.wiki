### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Vinni - 17/03/2022 |
| Nombre | Crear Cita |
| Descripción | Crear una cita con los datos de nombre, identificación y fecha de Nacimiento del paciente, fecha de la cita y tipo de cita (Odontología, Medicina general y Medicina Pediátrica. ) |
| Datos entrada| nombre, identificación y fecha de Nacimiento del paciente, fecha de la cita y tipo de cita |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad del paciente|
| | 7. Generar el mensaje de creación de la cita. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|
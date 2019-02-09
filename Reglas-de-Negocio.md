# Reglas de Negocio
1. Los vehículos que se manejan son carretas, burros recogedores de basura, triciclos,motocicletas, camionetas y camiones. El formulario para registrar cada vehículo se ajustará al tipo de vehículo que se busca registrar.

2. Todos los usuarios se encuentran registrado con su nombre, correo electrónico y tienen una contraseña. Dicha contraseña **solo puede ser cambiada por el administrador**
## Diagrama de Usuarios
![diagrama-usuarios](https://docs.google.com/drawings/d/e/2PACX-1vR75u6UhbG3O1Cq9B6FKmvvwPN2Xsl48TACSisbQTWFgT1LN25Vwd037ws9IRTgEcMFr_wFYVMsMQoP/pub?w=941&amp;h=554)

3. Para todos los vehículos aplicables siempre se deberá registrar el número de placa

4. Número temporal es único por municipio y en caso de que el número temporal ingresado por el usuario no sea único, el sistema deberá generar un número temporal adecuado

5. El número económico y el número de placas son únicos globalmente

6. El responsable del municipio solo podrá agregar,eliminar y modificar los camiones de su municipio

7. La póliza de seguro es un dato agregado, es decir, no es necesario registrarlo al momento de ingresar un vehículo al sistema

8. Se deberá tener registro de los cambios a la póliza de seguro del vehículo

9. Se tendrá que tener una lista de aseguradoras las cuales serán previamente registradas con su nombre, razón social, teléfono de ventas y teléfono de siniestros. Al momento de registrar una póliza de seguro se escogerá una aseguradora de entre estas.

10. Los corralones en los que se guardan los vehículos tendrán que ser registrados previamente utilizando su número(único dentro del municipio) y su dirección.

11. Cada compartimiento de los vehículos se tendrá que registrar con su tipo y capacidad individual (en cm³), así como el tipo de residuos que lleva adentro(basura orgánica, inorgánica,etc).

12. Al momento de registrar se deberá tener un catálogo de marcas y submarcas

13. En los vehículos como camionetas o camiones se deberá registrar el equipamiento con el que cuentan como GPS o conexión a Internet.


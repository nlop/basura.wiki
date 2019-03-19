# Descripción de los campos de los casos de uso.
|Campo|Descripción|
|-----|-----------|
|ID   |Identificador del caso de uso|
|Nombre|Nombre del caso de uso|
|Descripción|Descripción breve de lo que sucede en el caso de uso|
|Propósito|Intención/objetivo del caso de uso|
|Actor(es)|Actores que participan en el caso de uso|
|Estatus|<ul><li>**Identificado** - Conocemos de la existencia de dicho escenario pero no estamos seguros de que al cliente le sea útil este caso de uso</li><li>**Aprovado** - El cliente ha confirmado que que este caso de uso es útil y se debe continuar con su desarrollo</li><li>**Edición** - El caso de uso se encuentra en desarrollo. Si un caso de uso en estado _Terminado_ tienen observaciones y se requieren realizar cambios, el estado tiene que cambiar de nuevo a _Edición_ </li><li>**Terminado** - la redacción del caso de uso se ha completado</li><li>**Revisado** - el caso ha sido modificado con base en las observaciones realizadas por el analista supervisor (_Todos los casos de uso deben terminar en estado **Revisado**_)</li></ul>|
|Versión|Comienza en `0.1` al momento de alcanzar el estatus de _Terminado_ por primera vez, avanza a `0.2` cuando el analista supervisor realiza la primera revisión, anota observaciones, y el responsable realiza los cambios con base en las observaciones mencionadas anteriormente y finalmente `1.0` cuando el analista responsable no tiene más modificaciones para el caso de uso y le asigna el estatus _Revisado_ |
|Analista responsable|Autor del caso de uso|
|Analista supervisor| Supervisor del caso de uso|
|Requerimientos de Usuario|Requerimientos de usuario que cubre el caso de uso|
|Requerimientos no funcionales|Requerimientos no funcionales del caso de uso|
|Entradas|Datos que se requieren ingresar para llevar a cabo la función del caso de uso|
|Origen|Origen de los datos de entrada _e.g._ teclado|
|Salida|Datos que produce el caso de uso al llevarse a cabo|
|Destino|Destino de los datos de salida|
|Precondiciones|Condiciones que deben cumplirse antes de que se ejecute la acción del caso de uso|
|Postcondiciones|Condiciones que surgen producto de la acción del caso de uso. Estado de las cosas posterior a la acción del caso de uso|
|Errores|Problemas que pueden surgir al momento de realizar la acción del caso de uso|
|Condiciones de término|¿Cómo saber que la operación terminó correctamente?|
|Efectos colaterales|Efectos producidos por la acción del caso de uso|
|Tamaño|Cantidad de trabajo que llevaría hacer el caso de uso. Los valores que puede tener son: **Pequeño/Mediano/Grande**|
|Complejidad|Complejidad lógica que tiene el caso de uso. Los valores que puede tener son: **Muy Alta/Alta/Mediana/Baja/Muy Baja**|
|Prioridad|Que tanto impacto o que tanta necesidad tiene el caso de uso para el usuario o el negocio. Los valores que puede tener son: **Alta/Baja/Mediana**|
|Casos de prueba|Recomendaciones sobre las pruebas que se  podrían realizar al caso de uso|
|Issues|Problemas que se tengan para especificar el requerimiento funcional. Problemas con el cliente que impidan especificar el caso de uso|
|Asumptions|Cosas que se han por hecho para que el caso de uso funcione como se encuentra diseñado. Se utilizan en caso de que halla problemas sin resolver y se tenga que formular el caso de uso|
|Observaciones|Descripciones adicionales sobre el caso de uso. Notas que tenga el supervisor del caso de uso sobre la redacción del caso de uso|
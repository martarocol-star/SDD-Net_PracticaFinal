# Especificación: Eliminación de inmuebles en RealtorWeb

**Rama de funcionalidad**: `017-blazor-delete-property`

**Creada**: 2026-11-28

**Estado**: Implementada

**Descripción de entrada**: Permitir que el operador retire una propiedad existente del catálogo mediante su identificador, con confirmación explícita y feedback del resultado, completando el ciclo de gestión del catálogo Realtor.

## Trazabilidad de estado

- 2026-11-28 Borrador - Especificación creada a partir de la práctica final 017.
- 2026-11-28 Aprobada - Requisitos observables, alcance, criterios de aceptación y conformidad constitucional revisados.
- 2026-11-28 En implementación - Iniciadas las tareas de la iniciativa tras validar prerrequisitos y revisar satisfactoriamente la corrección técnica autorizada.
- 2026-11-28 Implementada - T001–T014 completadas; build, OpenAPI, suites automatizadas y escenarios manuales registrados satisfactoriamente en quickstart.md.

## Contexto y objetivo

El catálogo Realtor ya permite listar, consultar el detalle yregistrar propiedades (especificaciones 003 a 015). Para completar el ciclo de gestión falta permitir la eliminación de una propiedad existente mediante el endpoint público `DELETE /api/properties/{id}` y una acción en la interfaz con confirmación explícita, feedback al usuario y actualización de la vista.

## Aclaraciones

### Sesión 2026-11-28

- La acción de eliminación estará disponible tanto desde el listado de propiedades como desde la página de detalle, y solicitará confirmación explícita en ambos casos.
- La propiedad eliminada deja de aparecer en el catálogo y no está disponible para consulta.
- El recurso apuntado por `imageUrl` no se elimina en esta iniciativa; la limpieza de recursos huérfanos queda fuera de alcance y se abordará en una iniciativa posterior.
- El endpoint es público y no requiere autenticación, en coherencia con los endpoints existentes.
- Mientras una eliminación está en curso, la interfaz deshabilitará el botón para evitar solicitudes duplicadas.
- Q: ¿Cómo debe comportarse el frontend ante un error de red durante la eliminación? → A: La propiedad permanece visible y se muestra un aviso de error, dejando la interfaz en estado consistente.
- Q: Si un timeout o una desconexión deja incierto si la eliminación se completó, ¿cómo debe responder la interfaz? → A: La propiedad permanece visible y se muestra un mensaje de error, sin volver a consultar el estado.

## Escenarios de usuario y pruebas *(obligatorio)*

### Historia de usuario 1 - Eliminar una propiedad (Prioridad: P1)

Como operador del catálogo Realtor, quiero eliminar una propiedad existente mediante su identificador para retirar del sistema aquellos inmuebles que ya no deben publicarse ni estar disponibles para consulta.

**Por qué esta prioridad**: La eliminación por identificador es el objetivo principal de la iniciativa y completa el ciclo CRUD.

**Prueba independiente**: Invocar `DELETE /api/properties/{id}` con un identificador válido de una propiedad existente y comprobar la respuesta `204 No Content` y la ausencia posterior de la propiedad en listado y detalle.

**Escenarios de aceptación**:

1. **Dado** que existe una propiedad con un identificador válido, **cuando** se envía una solicitud para eliminarla, **entonces** el sistema responde `204 No Content` y la propiedad deja de estar disponible en el catálogo.
2. **Dado** que no existe una propiedad con el identificador solicitado, **cuando** se intenta eliminar, **entonces** el sistema responde `404 Not Found` y no se modifica ninguna propiedad.
3. **Dado** un identificador con formato inválido, **cuando** se intenta eliminar, **entonces** el sistema responde `400 Bad Request`.
4. **Dado** un catálogo con varias propiedades, **cuando** se elimina una, **entonces** las demás permanecen disponibles y sin modificaciones.

### Historia de usuario 2 - Eliminar desde la interfaz (Prioridad: P1)

Como operador del catálogo, quiero disponer de una acción de eliminación con confirmación explícita para evitar retiradas accidentales y conocer el resultado de la operación.

**Por qué esta prioridad**: La experiencia de usuario y la prevención de errores son requisitos explícitos de la iniciativa.

**Prueba independiente**: Ejecutar la eliminación desde el listado y desde el detalle, confirmar y cancelar el diálogo, y provocar un error del backend para verificar los mensajes y la consistencia de la vista.

**Escenarios de aceptación**:

1. **Dado** el usuario en el listado de propiedades, **cuando** selecciona la acción Eliminar y confirma la operación, **entonces** la propiedad se elimina, desaparece de la vista y se muestra un mensaje de éxito.
2. **Dado** el usuario en la página de detalle de una propiedad, **cuando** selecciona la acción Eliminar y confirma, **entonces** la propiedad se elimina y se le redirige al listado con un mensaje de éxito.
3. **Dado** el diálogo de confirmación visible, **cuando** el usuario cancela, **entonces** no se envía ninguna solicitud y la propiedad permanece disponible.
4. **Dado** que el usuario confirma la eliminación, **cuando** la operación falla, **entonces** la propiedad permanece visible y la interfaz muestra un mensaje indicando que no pudo completarse.
5. **Dado** que la respuesta se pierde o expira y no se conoce el resultado de la operación, **cuando** la interfaz informa el error, **entonces** la propiedad permanece visible y no se vuelve a consultar su estado.

### Historia de usuario 3 - Integridad y casos límite (Prioridad: P2)

Como operador del catálogo, quiero que la eliminación sea consistente ante solicitudes repetidas o concurrentes y que el resto del catálogo permanezca intacto.

**Por qué esta prioridad**: Garantiza la coherencia del sistema ante condiciones no felices.

**Prueba independiente**: Repetir la eliminación del mismo identificador, ejecutar dos eliminaciones concurrentes y consultar el detalle tras eliminar.

**Escenarios de aceptación**:

1. **Dado** que una propiedad ya fue eliminada por otra solicitud, **cuando** se intenta eliminar de nuevo, **entonces** el sistema responde `404 Not Found`.
2. **Dado** dos eliminaciones concurrentes sobre el mismo identificador, **cuando** ambas se ejecutan, **entonces** una responde `204 No Content` y la otra `404 Not Found`, sin excepciones no controladas.
3. **Dado** que una propiedad fue eliminada, **cuando** se consulta su detalle, **entonces** el sistema responde `404 Not Found`.
4. **Dado** que el usuario ha confirmado una eliminación y la solicitud está en curso, **cuando** intenta enviar otra, **entonces** la interfaz no permite una nueva solicitud de eliminación mientras la primera continúa.

### Casos límite

- Intentar eliminar una propiedad que ya fue eliminada por otra solicitud: la segunda operación responde `404 Not Found`.
- Ejecutar dos eliminaciones concurrentes sobre el mismo identificador: una `204`, la otra `404`.
- Eliminar una propiedad que tenga un valor asociado en `imageUrl`: solo se elimina el registro; el recurso externo queda fuera de alcance.
- Recibir una respuesta de error o perder la conexión durante la operación: la propiedad permanece visible y la interfaz muestra un mensaje de error, incluso cuando no se conoce el resultado de la operación.
- Evitar que el usuario envíe varias solicitudes de eliminación mientras la primera continúa en proceso.
- Intentar consultar el detalle de una propiedad después de haberla eliminado: `404 Not Found`.

## Requisitos *(obligatorio)*

### Requisitos funcionales

- **FR-001**: El sistema DEBE exponer el endpoint público `DELETE /api/properties/{id}` para eliminar una propiedad por su identificador.
- **FR-002**: El sistema DEBE eliminar la propiedad cuyo identificador coincida con el valor recibido en la ruta.
- **FR-003**: Cuando la propiedad se elimine correctamente, el sistema DEBE responder `204 No Content` sin cuerpo.
- **FR-004**: Si no existe una propiedad con el identificador solicitado, el sistema DEBE responder `404 Not Found` sin efectos secundarios.
- **FR-005**: Si el identificador no tiene un formato válido, el sistema DEBE responder `400 Bad Request`.
- **FR-006**: Después de una eliminación exitosa, la propiedad NO DEBE aparecer en el listado ni en la consulta de detalle.
- **FR-007**: La eliminación de una propiedad NO DEBE modificar ni eliminar otras propiedades del catálogo.
- **FR-008**: El endpoint DEBE ser público y no requerir autenticación.
- **FR-009**: El frontend DEBE ofrecer la acción de eliminación desde el listado y desde la página de detalle, invocando la operación mediante el cliente HTTP de la aplicación.
- **FR-010**: Antes de ejecutar la eliminación, el frontend DEBE solicitar confirmación explícita.
- **FR-011**: Después de una eliminación exitosa, el frontend DEBE retirar la propiedad de la vista, evitar que el usuario continúe interactuando con ella y mostrar un mensaje de confirmación.
- **FR-012**: Si la operación falla, incluso por timeout o pérdida de conexión con resultado incierto, el frontend DEBE mantener la propiedad visible y mostrar un aviso de error en la vista, sin volver a consultar su estado.
- **FR-013**: Mientras una eliminación está en curso, el frontend NO DEBE permitir enviar una nueva solicitud de eliminación.

### Reglas de negocio

- **RN-001**: Después de eliminar una propiedad, esta deja de aparecer en el catálogo y no está disponible para consulta.
- **RN-002**: El endpoint no requiere autenticación, en coherencia con el resto de endpoints del catálogo.
- **RN-003**: El recurso apuntado por `imageUrl` no se elimina en esta iniciativa; la limpieza de recursos huérfanos queda fuera de alcance.
- **RN-004**: La eliminación por identificador es idempotente desde la perspectiva del cliente: una segunda solicitud sobre el mismo identificador responde `404 Not Found`.

### Entidades clave

- **Propiedad**: Registro del catálogo con datos descriptivos, precio, estado, características e imagen opcional. Después de eliminarla, deja de aparecer en el catálogo.
- **Solicitud de eliminación**: Invocación del endpoint con el identificador de la propiedad a eliminar.
- **Confirmación de eliminación**: Decisión explícita del usuario antes de retirar una propiedad del catálogo.

## Criterios de éxito *(obligatorio)*

### Resultados medibles

- **SC-001**: En las pruebas de eliminación de una propiedad existente, el endpoint responde `204 No Content` y la propiedad deja de aparecer en el listado y en el detalle.
- **SC-002**: En las pruebas de eliminación de una propiedad inexistente, el endpoint responde `404 Not Found` y ninguna propiedad resulta modificada.
- **SC-003**: En las pruebas con identificador inválido, el endpoint responde `400 Bad Request`.
- **SC-004**: En las pruebas de integridad del catálogo, tras eliminar una propiedad las demás permanecen disponibles y sin modificaciones.
- **SC-005**: En las pruebas de eliminación desde el listado y desde el detalle, se muestra el diálogo de confirmación, se ejecuta la operación y se actualiza la vista con un mensaje de éxito.
- **SC-006**: En las pruebas de cancelación del diálogo, no se envía ninguna solicitud y la propiedad permanece disponible.
- **SC-007**: En las pruebas de error del backend, timeout o pérdida de conexión con resultado incierto, la propiedad permanece visible y la interfaz muestra un aviso de error en la vista sin volver a consultar su estado.
- **SC-008**: En las pruebas de doble envío, la interfaz no permite una segunda solicitud mientras la primera está en curso.
- **SC-009**: En las pruebas de eliminación concurrente del mismo identificador, una solicitud responde `204` y la otra `404`, sin excepciones no controladas.
- **SC-010**: En las pruebas de consulta del detalle tras eliminar, el sistema responde `404 Not Found`.

## Suposiciones y dependencias

- El catálogo permite consultar el listado y el detalle de las propiedades.

## Alcance y exclusiones

- Se incluyen el endpoint `DELETE /api/properties/{id}`, la acción de eliminación en el listado y el detalle, la confirmación explícita, el manejo de errores y la actualización de la vista.
- Se excluyen autenticación y autorización, eliminación en lote, restauración de propiedades eliminadas, gestión del almacenamiento de imágenes y cambios a las operaciones existentes de listado, detalle, alta y actualización más allá del filtrado de eliminadas.

## Aclaraciones pendientes

Ninguna.
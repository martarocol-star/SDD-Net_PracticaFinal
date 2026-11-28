# Tareas: Eliminación de inmuebles en RealtorWeb

**Entrada**: `spec.md`, `plan.md` y `quickstart.md`.

**Prerequisitos**: Spec aprobada; plan aprobado; quickstart presente con evidencia pendiente.

**Pruebas**: Se incluyen pruebas unitarias xUnit solicitadas por los criterios de aceptación y el plan. El cierre ejecuta todos los escenarios del quickstart.

**Organización**: Fases por dependencias y por historia priorizada. Solo se marcan `[P]` las tareas que pueden realizarse en archivos distintos sin dependencias pendientes.

## Fase 1: Preparación

**Propósito**: Completar la guía aprobada con los gates obligatorios de OpenAPI y suite de solución.

- [X] T001 Añadir a `specs/017-blazor-delete-property/quickstart.md` la regeneración de OpenAPI v1 y `dotnet test .\app\Realtor.sln --configuration Debug`, con resultados esperados y filas de evidencia pendientes.

## Fase 2: Fundamentos

**Propósito**: Incorporar el estado de eliminación lógica y preservar compatibilidad con los datos existentes.

- [X] T002 [P] Agregar `IsDeleted`, `DeletedAt` y la transición de dominio a eliminada en `app/backend/src/RealtorApi/Domain/Properties/Property.cs`.
- [X] T003 Mapear ambos campos, configurar `IsDeleted` como token de concurrencia y aplicar el filtro global de activos en `app/backend/src/RealtorApi/Infrastructure/Persistence/Configurations/PropertyConfiguration.cs`.
- [X] T004 Crear una migración única que agregue `is_deleted` con valor predeterminado `false` y `deleted_at` nullable en `app/backend/src/RealtorApi/Infrastructure/Persistence/Migrations/`, incluyendo el diseñador y snapshot EF Core generados.

## Fase 3: Historia de usuario 1 - Eliminar una propiedad (Prioridad: P1)

**Objetivo**: Eliminar por identificador mediante el contrato público acordado y devolver resultados HTTP consistentes.

**Prueba independiente**: Eliminar una propiedad temporal y comprobar `204`, ausencia posterior del listado y detalle, y respuestas `400`/`404` en los casos inválidos o inexistentes.

### Implementación de la historia de usuario 1

- [X] T005 [US1] Implementar request, validador, handler y slice `DELETE /api/properties/{id}` en `app/backend/src/RealtorApi/Features/Properties/DeleteProperty/`, con `204`, ProblemDetails `400`/`404`, sin autenticación y logging conforme a las convenciones existentes.

### Pruebas de la historia de usuario 1

- [X] T006 [P] [US1] Agregar pruebas unitarias de éxito, no encontrada, identificador inválido y traducción de resultados en `app/backend/tests/RealtorApiTests/Features/Properties/DeleteProperty/DeletePropertyHandlerTests.cs` y `app/backend/tests/RealtorApiTests/Features/Properties/DeleteProperty/DeletePropertyMappingTests.cs`.

### Contrato OpenAPI

- [X] T007 [US1] Actualizar `app/backend/tests/RealtorApiTests/Infrastructure/OpenApi/OpenApiDriftTests.cs` para incluir DELETE en el inventario; ejecutar `support/scripts/generate-openapi-v1.ps1`, validar OpenAPI v1 con Redocly y el cliente smoke con NSwag, y versionar únicamente `app/backend/src/RealtorApi/wwwroot/openapi/v1.json` si cambia; dejar `artifacts/openapi-client-smoke/RealtorApiClient.cs` como salida local ignorada por Git.

**Punto de control**: La API responde `204` sin cuerpo al eliminar una propiedad activa, `400` ante identificador inválido y `404` ante una propiedad ausente o ya eliminada.

## Fase 4: Historia de usuario 2 - Eliminar desde la interfaz (Prioridad: P1)

**Objetivo**: Confirmar la acción desde listado y detalle, presentar el resultado y evitar solicitudes duplicadas.

**Prueba independiente**: Cancelar y confirmar una eliminación desde cada vista; comprobar feedback de éxito, doble envío y fallo de red sin ocultar la propiedad.

### Implementación de la historia de usuario 2

- [X] T008 [P] [US2] Agregar la operación DELETE al cliente tipado en `app/frontend/src/RealtorWeb/Features/Properties/List/IPropertiesApi.cs`.
- [X] T009 [P] [US2] Crear la interacción reutilizable de confirmación, cancelación y estado de carga en `app/frontend/src/RealtorWeb/Features/Properties/Delete/DeletePropertyConfirmation.razor`.
- [X] T010 [P] [US2] Integrar la acción y confirmación de eliminación en `app/frontend/src/RealtorWeb/Features/Properties/List/PropertyCard.razor`, `app/frontend/src/RealtorWeb/Features/Properties/List/PropertyList.razor` y `app/frontend/src/RealtorWeb/Features/Properties/List/PropertyListState.cs`, conservando la propiedad y mostrando error ante fallo o resultado incierto.
- [X] T011 [P] [US2] Integrar la acción desde el detalle y el retorno al listado con feedback de éxito en `app/frontend/src/RealtorWeb/Features/Properties/Detail/PropertyDetail.razor`, `app/frontend/src/RealtorWeb/Features/Properties/Detail/PropertyDetailState.cs`, `app/frontend/src/RealtorWeb/Features/Properties/Delete/PropertyDeletionConfirmationState.cs` y su registro en `app/frontend/src/RealtorWeb/Program.cs`.

### Pruebas de la historia de usuario 2

- [X] T012 [US2] Agregar pruebas unitarias de solicitud DELETE en `app/frontend/test/RealtorWeb/Features/Properties/List/PropertiesApiClientTests.cs`, actualización de elementos/totales/página en `app/frontend/test/RealtorWeb/Features/Properties/List/PropertyListStateTests.cs` y estado posterior a eliminación en `app/frontend/test/RealtorWeb/Features/Properties/Detail/PropertyDetailStateTests.cs`.

**Punto de control**: Ambas vistas requieren confirmación; cancelar no envía la solicitud; el éxito actualiza la vista; fallo o timeout mantiene la propiedad visible e informa el error.

## Fase 5: Historia de usuario 3 - Integridad y casos límite (Prioridad: P2)

**Objetivo**: Asegurar repetición y concurrencia coherentes, ocultar eliminadas de listado/detalle y conservar el resto del catálogo.

**Prueba independiente**: Ejecutar eliminaciones repetidas y concurrentes; verificar que una sola solicitud tiene éxito y que las consultas ordinarias excluyen eliminadas.

- [X] T013 [P] [US3] Agregar pruebas unitarias de transición, concurrencia optimista y filtro de eliminadas en `app/backend/tests/RealtorApiTests/Features/Properties/DeleteProperty/PropertySoftDeletionTests.cs`, `app/backend/tests/RealtorApiTests/Features/Properties/ListProperties/ListPropertiesHandlerTests.cs` y `app/backend/tests/RealtorApiTests/Features/Properties/GetPropertyById/GetPropertyByIdHandlerTests.cs`; actualizar `app/backend/tests/RealtorApiTests/Infrastructure/Persistence/PropertyModelTests.cs` para verificar la nueva migración y columnas.

**Punto de control**: Una solicitud concurrente devuelve `204` y la otra `404`; las eliminadas no aparecen en listado ni detalle y las demás propiedades permanecen intactas.

## Fase final: Evidencia y cierre

**Propósito**: Ejecutar todos los escenarios del quickstart y registrar evidencia verificable; no cambiar el estado a Implementada desde esta fase.

- [X] T014 Ejecutar cada escenario de `specs/017-blazor-delete-property/quickstart.md`, incluido build, generación OpenAPI, `dotnet test .\app\Realtor.sln --configuration Debug`, pruebas backend/frontend y validación manual; registrar fecha, comando o acción, resultado observado y esperado en `Evidencia de validación` del mismo archivo.

## Dependencias y orden de ejecución

- T001 está completada y no bloquea cambios de código.
- T002 precede T003; T003 precede T004.
- T005 requiere T004. T006 requiere T003 y puede ejecutarse en paralelo con T005 porque modifica archivos de pruebas distintos.
- T007 requiere T005 para regenerar el contrato actualizado.
- T002, T008 y T009 pueden ejecutarse en paralelo tras T001, porque modifican archivos distintos; T010 y T011 requieren T008 y T009 y pueden ejecutarse en paralelo entre sí.
- T012 requiere T010 y T011.
- T013 requiere T003 y T005; puede avanzar en paralelo con la historia de interfaz una vez disponibles sus dependencias.
- T014 depende de T002 a T013 y cierra todas las validaciones del quickstart.

## Oportunidades de paralelismo

- T002 con T008 y T009 después de T001, porque dominio, cliente e interacción UI modifican archivos distintos.
- T006 con T005 después de T003, porque las pruebas y la implementación modifican archivos distintos.
- T008 y T009 después de T001, porque el cliente tipado y la interacción de confirmación están en archivos distintos.
- T010 con T011 después de T008 y T009, porque listado y detalle son superficies distintas.
- T013 con T008 a T012 después de T003 y T005, porque las pruebas backend de integridad no modifican archivos frontend.

## Estrategia de implementación

### Entrega mínima

1. Completar fundamentos y la historia P1 de eliminación por identificador; validar la API y el contrato generado.
2. Completar la eliminación desde el listado y el detalle, verificando confirmación, feedback y errores por separado.
3. Completar los casos de concurrencia e integridad P2.
4. Ejecutar íntegramente el quickstart y registrar su evidencia antes de cerrar la implementación.

### Notas

- Ningún test se marca como completado antes de ejecutarlo con resultado satisfactorio.
- No se agregan pruebas de integración, frameworks ni paquetes.
- No se elimina el recurso externo de imagen ni se implementan restauración, lotes o autenticación.
- La tarea T014 registra evidencia; la transición a `Implementada` corresponde a `speckit.implement` cuando todas las tareas estén `[X]`.
# Plan de implementación: Eliminación de inmuebles en RealtorWeb

**Rama**: `017-blazor-delete-property` | **Fecha**: 2026-11-28 | **Especificación**: [spec.md](spec.md)

**Entrada**: Especificación de `specs/017-blazor-delete-property/spec.md`.

## Resumen

Agregar la eliminación pública de una propiedad por identificador, con respuesta `204` al completar, `404` cuando no exista o ya esté eliminada y `400` ante un identificador inválido. La persistencia será lógica: se conservará el registro con `IsDeleted` y `DeletedAt`, excluyéndolo de las consultas normales. El frontend ofrecerá confirmación desde el listado y el detalle, mostrará el resultado y evitará solicitudes duplicadas. La imagen asociada no se elimina.

## Contexto técnico

**Lenguaje y versión**: C#; SDK .NET 11 según `global.json`. Los proyectos existentes conservan el TFM `net10.0`, en coherencia con la iniciativa aprobada 015.

**Dependencias principales**: ASP.NET Core Minimal APIs, EF Core 10, Npgsql 10, PostgreSQL, Refit `17.0.0` con `IHttpClientFactory`, FluentValidation, ProblemDetails y Lucide ya presentes. No se agregan paquetes.

**Persistencia**: PostgreSQL mediante EF Core/Npgsql. Una migración agrega `is_deleted` y `deleted_at` a `properties`; los registros existentes quedan activos.

**Pruebas**: Unit tests xUnit v2 en los proyectos existentes backend y frontend, ejecutados en modo VSTest. No se agregan pruebas de integración ni paquetes de prueba. Se complementan con validación manual de la API y las vistas mediante el quickstart.

**Plataforma objetivo**: Aplicación compartida RealtorApi y RealtorWeb en Windows y plataformas compatibles con .NET.

**Tipo de proyecto**: Caso de uso vertical en ASP.NET Core Minimal API y experiencia Blazor Web App.

**Objetivos de rendimiento**: No se fija un SLO nuevo. El listado cuenta y pagina únicamente propiedades activas; no se agrega un índice sin evidencia de necesidad.

**Restricciones**: Mantener la solución y convenciones existentes; usar configuración EF separada; no introducir controllers, frameworks CSS ni lógica de dominio en componentes, endpoints o `DbContext`. No implementar autenticación, restauración, eliminación por lotes ni limpieza de imágenes.

**Alcance**: Slice de eliminación, cambio de dominio/persistencia y migración, filtros de listado y detalle, operación del cliente HTTP tipado, confirmación y feedback en ambas vistas, y pruebas unitarias asociadas. La imagen externa permanece intacta.

## Comprobación de constitución

| Requisito | Estado | Aplicación en el diseño |
|-----------|--------|-------------------------|
| Solución única | Cumple | Se modifica la solución Realtor existente, sin proyectos paralelos. |
| Spec-Driven Development | Cumple | La spec 017 queda aprobada antes de planificar; `tasks.md` corresponde a la fase siguiente. |
| Arquitectura backend | Cumple | El caso de uso se agrega como slice; `Program` conserva el registro y mapeo centralizados. |
| Stack tecnológico | Cumple | SDK .NET 11, Minimal APIs, Blazor, EF Core, Npgsql, PostgreSQL y Refit ya son el stack vigente. Se conserva `net10.0` de los proyectos. |
| Persistencia | Cumple | La configuración de `Property` permanece en `PropertyConfiguration`; se crea una sola migración para ambos campos. |
| Dominio y contratos | Cumple | La entidad controla la transición a eliminada; el handler traduce resultados a los códigos HTTP y ProblemDetails existentes. |
| Calidad de pruebas | Cumple | Se agregan únicamente pruebas unitarias xUnit; la comprobación manual se limita a escenarios del quickstart. |
| Idioma y artefactos | Cumple | Markdown en español; solo se crean los cuatro artefactos canónicos, sin opcionales adicionales. |

**Revisión posterior al diseño**: La ruta y sus códigos son el contrato público de la operación. Las elecciones de Refit, vertical slice y persistencia lógica quedan aquí como diseño; la spec se limita a ese contrato y a resultados observables. No se detectan ampliaciones de alcance ni excepciones constitucionales.

## Estructura de la iniciativa

La iniciativa tendrá `spec.md`, `plan.md`, `tasks.md` y `quickstart.md`. Investigación, modelo de datos y contrato se conservan en este plan; no se requieren artefactos opcionales.

| Artefacto opcional | Necesidad o justificación | Aprobación |
|--------------------|---------------------------|------------|
| `research.md` | Las decisiones se basan en el código y planes vigentes del repositorio y quedan documentadas en este archivo. | No requerido |
| `data-model.md` | El cambio de modelo es acotado y se especifica en la sección de diseño. | No requerido |
| `contracts/` | El contrato HTTP de una operación se documenta en este plan; no se necesita un directorio contractual separado. | No requerido |
| `quickstart.md` | Necesario para validar build, suites unitarias y escenarios manuales; la evidencia se completará durante implementación. | Aprobado |

```text
specs/017-blazor-delete-property/
├── spec.md
├── plan.md
├── tasks.md       (siguiente fase)
└── quickstart.md
```

## Investigación y decisiones

| Tema | Decisión | Justificación | Alternativas consideradas |
|------|----------|---------------|---------------------------|
| Comunicación del frontend | Extender `IPropertiesApi` con la operación de eliminación y conservar el cliente Refit generado existente mediante `IHttpClientFactory`. | Reutiliza el contrato tipado y el registro ya usado por listado, detalle y creación; no agrega dependencias ni un segundo cliente HTTP. | Crear otro cliente o enviar HTTP desde componentes duplicaría infraestructura y convenciones. |
| Organización backend | Implementar el caso de uso como vertical slice de propiedades con request, handler, endpoint y mapeo de errores conforme a los slices actuales. | El backend ya descubre `ISlice` y registra handlers por convención; mantiene el límite de propiedad de la funcionalidad. | Añadir lógica a `Program`, `DbContext` o una carpeta global de servicios contradice la arquitectura vigente. |
| Eliminación lógica | Añadir `IsDeleted` (`bool`, inicializado en `false`) y `DeletedAt` (`DateTime?`, UTC al eliminar). La configuración EF aplica un filtro global para ocultar eliminados. | Conserva el registro y su referencia a imagen, permite excluir de todas las consultas normales y resuelve la regla aprobada sin borrado físico. | El borrado físico haría irreversibles los datos y podría romper referencias; filtrar solo en dos consultas deja otras consultas expuestas. |
| Concurrencia y repetición | Marcar `IsDeleted` como token de concurrencia. El handler convierte `DbUpdateConcurrencyException` en `404`; un registro ya eliminado tampoco se encuentra por el filtro global. | Garantiza que dos solicitudes concurrentes producen una única eliminación exitosa y otra respuesta de no encontrado sin excepción no controlada. | Cargar y guardar sin token permitiría que ambas solicitudes respondan éxito. |
| Migración | Una migración añade `is_deleted NOT NULL DEFAULT false` y `deleted_at NULL` a `properties`; no modifica registros ni assets existentes. | Mantiene activos los datos preexistentes y agrupa ambos campos de la misma decisión funcional. | Borrado físico, migraciones separadas y limpieza automática de imágenes quedan fuera del alcance. |
| Confirmación y feedback | Mantener una única interacción de confirmación reutilizable desde listado y detalle; deshabilitar la confirmación mientras está en curso. Usar estado de feedback acotado a la navegación para anunciar éxito al regresar al listado. | Asegura que ambas entradas soliciten confirmación de forma coherente, evita duplicados y satisface el feedback tras la redirección. | Dos flujos independientes pueden divergir; un mensaje efímero solo en la vista de detalle se perdería al navegar. |
| Error con resultado incierto | En timeout o pérdida de respuesta, conservar la propiedad visible, informar el error y no consultar nuevamente el estado. | Es la decisión confirmada en la aclaración del 2026-11-28. | Reconsultar o retirar optimistamente la propiedad contradice la respuesta confirmada. |
| Imagen | No eliminar el recurso externo cuando se retire la propiedad. | La limpieza de recursos huérfanos está explícitamente fuera del alcance. | Borrar el recurso requiere un contrato de almacenamiento no contemplado. |

## Diseño

### Estructura de proyectos

```text
app/backend/src/RealtorApi/
├── Domain/Properties/Property.cs
├── Features/Properties/DeleteProperty/
│   ├── DeletePropertyRequest.cs
│   ├── DeletePropertyHandler.cs
│   ├── DeletePropertySlice.cs
│   └── DeletePropertyValidator.cs
├── wwwroot/openapi/v1.json (contrato OpenAPI generado)
└── Infrastructure/Persistence/
	├── Configurations/PropertyConfiguration.cs
	└── Migrations/<timestamp>_AddPropertySoftDeletion.cs

app/backend/tests/RealtorApiTests/Features/Properties/DeleteProperty/
├── DeletePropertyHandlerTests.cs
├── DeletePropertyMappingTests.cs
└── PropertySoftDeletionTests.cs

app/frontend/src/RealtorWeb/Features/Properties/
├── List/IPropertiesApi.cs
├── List/PropertyListState.cs
├── List/PropertyCard.razor
├── Detail/PropertyDetailState.cs
├── Detail/PropertyDetail.razor
└── Delete/
	├── DeletePropertyConfirmation.razor
	└── PropertyDeletionConfirmationState.cs

app/frontend/test/RealtorWeb/Features/Properties/Delete/
└── (sin archivos de prueba nuevos; se amplían los tests de cliente y estados existentes)
```

El script `support/scripts/generate-openapi-v1.ps1` también genera el cliente smoke de verificación en `artifacts/openapi-client-smoke/RealtorApiClient.cs`. Esa salida se utiliza solo para validar NSwag y permanece local e ignorada por Git; no es el cliente utilizado por RealtorWeb ni un entregable versionado.

Las rutas son una propuesta de organización dentro de carpetas existentes; `tasks.md` deberá trazar cada cambio concreto. No se crean capas globales ni se agrega lógica de negocio a Razor.

### Modelo de datos

La entidad existente `Property` recibe:

| Propiedad | Persistencia | Regla |
|-----------|-------------|-------|
| `IsDeleted` | `is_deleted`, `boolean`, requerido, valor inicial y predeterminado `false` | Token de concurrencia. Solo cambia de falso a verdadero en esta iniciativa. |
| `DeletedAt` | `deleted_at`, timestamp con zona horaria, nullable | Se establece en UTC al confirmar la eliminación; permanece nulo para propiedades activas. |

`PropertyConfiguration` mapea ambos campos y aplica `HasQueryFilter(property => !property.IsDeleted)`. El filtro cubre el conteo y los elementos del listado, el detalle y las demás consultas ordinarias que usan `Properties`. La migración preserva los datos existentes con `is_deleted = false` y `deleted_at = NULL`. No se añade índice sin evidencia de volumen o regresión.

La entidad expone una transición de dominio para marcarse eliminada y registrar la fecha UTC. El handler carga una propiedad activa, aplica la transición y guarda. Una segunda solicitud que compita contra la misma versión falla por concurrencia; el handler transforma ese resultado en el mismo `404` que una propiedad no encontrada.

### Contratos

| Operación pública | Entrada | Resultado |
|-------------------|---------|-----------|
| `DELETE /api/properties/{id}` | Identificador GUID en la ruta | `204 No Content` si se marca como eliminada; `400 Bad Request` si el identificador es inválido; `404 Not Found` si no existe o ya fue eliminada. Sin autenticación. |

El endpoint no devuelve un cuerpo en caso de éxito. Los errores usan ProblemDetails y las convenciones de validación existentes. Las consultas de listado y detalle no muestran propiedades eliminadas. El cliente Refit incorpora el método DELETE al contrato `IPropertiesApi` y se conserva la configuración base actual.

### Diseño de la interfaz

- El listado y el detalle exponen la misma acción de eliminación y comparten la interacción de confirmación.
- Cancelar cierra la confirmación sin invocar el cliente. Mientras la operación está activa, el control queda deshabilitado.
- En el listado, el éxito quita la propiedad visible y muestra confirmación; en el detalle, el éxito navega al listado y conserva el mensaje mediante estado de navegación acotado.
- Ante error o timeout, se conserva la propiedad visible y se muestra el error. No se reintenta ni se vuelve a consultar automáticamente.
- La imagen asociada no se elimina. Se reutilizan el CSS propio, Lucide y los patrones de estado existentes.

### Pruebas

Solo se agregan pruebas unitarias xUnit a los proyectos existentes:

- Backend: éxito, no encontrada, identificador inválido, eliminación repetida, concurrencia optimista y configuración del filtro/modelo.
- Backend: listado excluye propiedades eliminadas antes de calcular total y páginas; detalle devuelve no encontrado para una eliminada.
- Frontend: pruebas unitarias cubren el DELETE tipado y las transiciones de estado de listado/detalle. La confirmación/cancelación, el control de doble envío y el manejo visual de errores se validan manualmente mediante los escenarios del quickstart; no se agrega una capa de servicio ni pruebas de integración.
- No se agregan pruebas de integración, Testcontainers ni paquetes de test. Las respuestas HTTP se comprueban además en los escenarios manuales de quickstart.

### Decisiones de configuración

- Mantener el registro actual de `IPropertiesApi` con Refit y `IHttpClientFactory`; no registrar un cliente paralelo.
- Mantener FluentValidation y ProblemDetails para validación de GUID y errores esperados; documentar `400`, `404` y `204` en OpenAPI.
- Registrar fallos no controlados con logging estructurado conforme a la infraestructura existente; no loguear datos de conexión ni contenido de imagen.
- Conservar TFM `net10.0` y el SDK definido en `global.json`; no migrar los proyectos como parte de esta iniciativa.

## Guía de validación: `quickstart.md`

`quickstart.md` registra prerrequisitos, build, las dos suites unitarias existentes y los escenarios manuales del contrato y de la interfaz. La sección `Evidencia de validación` quedará pendiente hasta ejecutar las comprobaciones durante implementación.

## Complejidad y excepciones

No hay violaciones de la constitución ni excepciones requeridas.

## Corrección técnica autorizada

- **Fecha**: 2026-11-28.
- **Bloqueo**: T007 exigía versionar `artifacts/openapi-client-smoke/RealtorApiClient.cs`, pero `.gitignore` excluye toda la carpeta `artifacts/` y el archivo no está rastreado.
- **Autorización humana**: versionar el OpenAPI v1 si cambia y mantener el cliente smoke local e ignorado, sin modificar `.gitignore`.
- **Cambios autorizados**: T007 versionará únicamente `app/backend/src/RealtorApi/wwwroot/openapi/v1.json`; el cliente smoke se generará y validará localmente.
- **Validaciones afectadas**: ejecutar el generador OpenAPI, comprobar el documento v1 versionado, validar Redocly/NSwag y confirmar que el cliente smoke permanece excluido por Git.
- **Resultado posterior**: T007 y T014 ejecutaron el generador y validaron Redocly/NSwag; el JSON v1 contiene DELETE y está modificado para versionarse. El cliente smoke se generó localmente y permaneció ignorado. Redocly emitió una advertencia no bloqueante por falta de descripción del tag `DeletePropertySlice`.

### Corrección técnica autorizada durante implementación

- **Fecha**: 2026-11-28.
- **Bloqueo**: la suite backend reveló que `OpenApiDriftTests` no incluía DELETE en el inventario HTTP y que `PropertyModelTests` fijaba el total de migraciones en dos. El nuevo endpoint y la migración aprobados hacen fallar esas dos pruebas aunque la migración y el contrato generado sean correctos.
- **Autorización humana**: actualizar las pruebas existentes afectadas, manteniendo el alcance funcional y sin añadir pruebas de integración.
- **Cambios autorizados**: T007 incluye actualizar el inventario en `app/backend/tests/RealtorApiTests/Infrastructure/OpenApi/OpenApiDriftTests.cs`; T013 incluye actualizar `app/backend/tests/RealtorApiTests/Infrastructure/Persistence/PropertyModelTests.cs` para verificar la tercera migración y las columnas de soft delete.
- **Validaciones afectadas**: pruebas focalizadas `OpenApiDriftTests` y `PropertyModelTests`, suite backend completa y posterior `dotnet test` de la solución.
- **Evidencia previa**: la suite backend ejecutó 199 pruebas, con 197 correctas y 2 fallidas en esos archivos; las 5 pruebas de DeleteProperty pasaron. Tras el nuevo endpoint, el test de drift todavía falla porque su inventario solo incluye GET/POST/PUT/PATCH.
- **Resultado posterior**: `OpenApiDriftTests` pasó 2/2; `PropertyModelTests` pasó 3/3; la suite backend pasó 203/203 y la suite de solución pasó 266/266.

### Corrección técnica autorizada: estrategia de pruebas frontend

- **Fecha**: 2026-11-28.
- **Bloqueo**: T012 mencionaba `DeletePropertyServiceTests.cs`, aunque el diseño aprobado delega directamente en `IPropertiesApi` desde el componente y no define ese servicio. La lógica local de confirmación tampoco tiene una capa independiente para pruebas unitarias.
- **Autorización humana**: conservar el diseño actual, probar unitariamente el cliente y los estados de listado/detalle, y validar cancelación/doble envío manualmente.
- **Cambios autorizados**: T012 se limita a las pruebas unitarias del cliente DELETE y los estados de lista/detalle. El quickstart documenta la comprobación manual de confirmación, cancelación, errores y doble envío; no se agrega servicio ni prueba de integración.
- **Validaciones afectadas**: suite frontend unitaria y recorridos manuales de la sección `Validar la interfaz`.
- **Resultado posterior**: la suite frontend pasó 63/63; los flujos de confirmación/cancelación desde detalle y listado, error de red, reintento manual y doble envío se validaron en navegador con propiedades temporales.

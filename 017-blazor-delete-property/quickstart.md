# Guía de validación: Eliminación de inmuebles en RealtorWeb

## Prerrequisitos

- Windows con PowerShell 7 y VS Code.
- SDK de la línea .NET 11 seleccionado por `global.json`; los proyectos conservan `net10.0`.
- PostgreSQL de desarrollo disponible y configurado sin exponer credenciales en el terminal.
- Dependencias restaurables desde los proyectos existentes.
- Node.js, `npm` y `npx` disponibles para validar OpenAPI con Redocly.
- Para la validación manual, acceso a RealtorApi en `http://localhost:5202` y RealtorWeb en `http://localhost:5221`.
- Crear propiedades de prueba temporales y no usar una propiedad de datos compartidos para los escenarios destructivos.

## Compilar la solución

Desde la raíz del repositorio:

```powershell
dotnet build .\app\Realtor.sln --configuration Debug
```

**Resultado esperado**: compilan RealtorApi, RealtorApiTests, RealtorWeb y RealtorWeb.Tests sin errores.

## Regenerar y validar OpenAPI

Desde la raíz del repositorio:

```powershell
& .\support\scripts\generate-openapi-v1.ps1
```

**Resultado esperado**: se regenera y versiona `app/backend/src/RealtorApi/wwwroot/openapi/v1.json` cuando el contrato cambie; Redocly y NSwag terminan correctamente. `artifacts/openapi-client-smoke/RealtorApiClient.cs` se genera solo para validación local y permanece ignorado por Git.

## Ejecutar la suite de la solución

```powershell
dotnet test .\app\Realtor.sln --configuration Debug
```

**Resultado esperado**: todas las pruebas de la solución pasan, incluidas las comprobaciones de drift OpenAPI.

## Ejecutar las pruebas unitarias

Ejecutar la suite unitaria del backend:

```powershell
dotnet test .\app\backend\tests\RealtorApiTests\RealtorApiTests.csproj --configuration Debug
```

**Resultado esperado**: la suite termina sin fallos; quedan cubiertos el resultado de eliminación, no encontrado, validación del identificador, repetición y concurrencia, además del filtro en listado y detalle.

Ejecutar la suite unitaria del frontend:

```powershell
dotnet test .\app\frontend\test\RealtorWeb\RealtorWeb.Tests.csproj --configuration Debug
```

**Resultado esperado**: la suite termina sin fallos; quedan cubiertos el envío DELETE tipado y las transiciones unitarias de lista/detalle. La confirmación/cancelación, doble envío y manejo visual de errores se comprueban manualmente en la sección de interfaz.

## Validar respuestas HTTP

Iniciar la API con la configuración de desarrollo y preparar una propiedad temporal que pueda eliminarse. Desde PowerShell, sustituir el GUID por el de esa propiedad:

```powershell
$propertyId = 'GUID-DE-LA-PROPIEDAD-TEMPORAL'
$response = Invoke-WebRequest -Method Delete -Uri "http://localhost:5202/api/properties/$propertyId"
$response.StatusCode
```

**Resultado esperado**: `204`. La respuesta no contiene cuerpo. La propiedad ya no aparece en el listado ni en la consulta de detalle.

Repetir la solicitud con el mismo GUID:

```powershell
(Invoke-WebRequest -SkipHttpErrorCheck -Method Delete -Uri "http://localhost:5202/api/properties/$propertyId").StatusCode
```

**Resultado esperado**: `404`; no se modifica ninguna otra propiedad.

Probar un identificador mal formado:

```powershell
(Invoke-WebRequest -SkipHttpErrorCheck -Method Delete -Uri 'http://localhost:5202/api/properties/no-es-guid').StatusCode
```

**Resultado esperado**: `400`.

Probar un GUID válido no asociado a una propiedad:

```powershell
$missingId = [guid]::NewGuid()
(Invoke-WebRequest -SkipHttpErrorCheck -Method Delete -Uri "http://localhost:5202/api/properties/$missingId").StatusCode
```

**Resultado esperado**: `404` y ninguna propiedad del catálogo cambia.

## Validar la interfaz

1. Iniciar RealtorApi y RealtorWeb mediante la tarea existente de VS Code `Realtor: preparar ejecución`.
2. Crear una propiedad temporal desde el flujo existente de alta.
3. Desde el listado, iniciar su eliminación y cancelar la confirmación.

**Resultado esperado**: la propiedad sigue disponible y no se envía la eliminación.

4. Desde el listado, iniciar de nuevo la acción y confirmar.

**Resultado esperado**: la propiedad desaparece del listado y se muestra el mensaje de éxito. Las demás propiedades permanecen.

5. Crear otra propiedad temporal, abrir su detalle e iniciar la eliminación; confirmar.

**Resultado esperado**: se muestra el mensaje de éxito en el listado y el detalle deja de estar disponible.

6. Para comprobar un error de API, conserva abierta la vista con una propiedad temporal, detén RealtorApi desde el control de VS Code y luego confirma la eliminación.

**Resultado esperado**: la propiedad permanece visible, se muestra un aviso de error y la interfaz no reintenta ni consulta automáticamente el estado.

7. Con una propiedad temporal, abre la confirmación y haz doble clic en Confirmar mientras la solicitud está en curso.

**Resultado esperado**: los controles quedan deshabilitados durante la solicitud y solo se registra un intento de eliminación.

## Evidencia de validación

Registrar fecha, comando o acción ejecutada, resultado observado y resultado esperado para cada escenario.

| Escenario | Fecha | Comando o acción ejecutada | Resultado observado | Resultado esperado |
|-----------|-------|----------------------------|--------------------|--------------------|
| Compilación de solución | 2026-11-28 | Ejecutar `dotnet build .\app\Realtor.sln --configuration Debug`. | RealtorApi, RealtorWeb, RealtorApiTests y RealtorWeb.Tests compilaron; 0 errores. | Los cuatro proyectos compilan sin errores. |
| Generación y validación OpenAPI | 2026-11-28 | Ejecutar `& .\support\scripts\generate-openapi-v1.ps1`. | Se generó OpenAPI v1; Redocly y NSwag terminaron correctamente. Redocly emitió 1 advertencia no bloqueante porque `DeletePropertySlice` no declara descripción de tag. El cliente smoke quedó ignorado por Git. | El OpenAPI v1 se regenera y versiona si cambia, Redocly/NSwag pasan y el cliente smoke queda como salida local ignorada. |
| Suite de pruebas de solución | 2026-11-28 | Ejecutar `dotnet test .\app\Realtor.sln --configuration Debug`. | 266 pruebas correctas, 0 errores, 0 omitidas. | Todas las pruebas de la solución, incluidas las de drift OpenAPI, pasan. |
| Suite unitaria backend | 2026-11-28 | Ejecutar `dotnet test .\app\backend\tests\RealtorApiTests\RealtorApiTests.csproj --configuration Debug`. | 203 pruebas correctas, 0 errores, 0 omitidas. | La suite termina sin fallos. |
| Suite unitaria frontend | 2026-11-28 | Ejecutar `dotnet test .\app\frontend\test\RealtorWeb\RealtorWeb.Tests.csproj --configuration Debug`. | 63 pruebas correctas, 0 errores, 0 omitidas. | La suite termina sin fallos. |
| Respuesta HTTP de eliminación | 2026-11-28 | Crear una propiedad temporal por la interfaz; ejecutar DELETE y volver a consultarla. | DELETE inicial `204`; repetición `404`; detalle `404`; la propiedad no aparece en listado. | Primera solicitud `204`; la propiedad queda fuera del catálogo. |
| Identificador inválido y no encontrado | 2026-11-28 | Enviar DELETE con `no-es-guid` y con un GUID aleatorio válido inexistente. | Respuestas `400` y `404`; ninguna otra propiedad cambia. | Respuestas `400` y `404`; ningún otro registro cambia. |
| Confirmación en listado y detalle | 2026-11-28 | En navegador, cancelar y confirmar una temporal desde detalle y otra desde listado. | Cancelar mantuvo cada propiedad; confirmar eliminó ambas, mostró éxito y redirigió desde detalle. | Cancelar conserva la propiedad; confirmar la retira y muestra éxito. |
| Errores y doble envío | 2026-11-28 | Detener RealtorApi y confirmar eliminación de una temporal; reiniciar API y reintentar manualmente. Hacer doble clic en Confirmar para otra temporal y revisar el log HTTP. | Con API detenida, la temporal permaneció visible y apareció el aviso; no hubo reintento automático. El reintento manual tuvo éxito. El doble clic produjo un único DELETE `204`; las temporales quedaron soft-deleted. | La propiedad permanece visible, se muestra un aviso de error, no hay reintento y solo se envía una solicitud. |

### Intento inicial con conexión local

El 2026-11-28 se intentó iniciar RealtorApi contra `127.0.0.1:5432` con la base temporal `realtor_017_validation`. PostgreSQL rechazó la conexión porque requiere contraseña; la aplicación no inició ni modificó datos. Después, por instrucción humana, se usó la cadena `ConnectionStrings:DefaultConnection` configurada para la aplicación: `MigrateAsync()` aplicó `AddPropertySoftDeletion` al arrancar y se ejecutaron los escenarios manuales anteriores. No se registraron credenciales. La validación se realizó con la cadena configurada para la aplicación, conforme a las convenciones del repositorio, y quedó registrada como corrección autorizada en plan.md.



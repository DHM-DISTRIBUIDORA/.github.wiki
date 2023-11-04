# Notificaciones

## Notificaciones sql-Server


Habilitamos los procedimientos Ole con el siguiente script:
```SQL
sp_configure 'show advanced options', 1;  
-- GO  
RECONFIGURE;  
-- GO  
sp_configure 'Ole Automation Procedures', 1;  
-- GO  
RECONFIGURE;  
-- GO  
```

Creamos procedimiento almacenado para realizar peticiones post al server de dhm
```SQL
CREATE PROCEDURE spSendJSONNotification
    @jsonInput NVARCHAR(MAX)
AS
BEGIN
    -- Declaramos una variable entero, para guardar el ID del objeto OLE que crearemos
    DECLARE @Object AS INT;

    -- Una variable cadena para la respuesta
    DECLARE @ResponseText AS VARCHAR(8000);

    -- Creamos un objeto OLE para realizar la petición HTTP
    EXEC sp_OACreate 'MSXML2.XMLHTTP', @Object OUT;

    -- Establecemos la petición como POST, la URL y la asincronía en 'false'
    EXEC sp_OAMethod @Object, 'open', NULL, 'POST', 'https://dhm.servisofts.com/images/api', 'false';

    -- Establecemos el tipo de contenido a 'application/json'
    EXEC sp_OAMethod @Object, 'setRequestHeader', NULL, 'Content-Type', 'application/json';

    -- Enviamos la solicitud con el JSON en el cuerpo
    EXEC sp_OAMethod @Object, 'send', NULL, @jsonInput;

    -- Obtenemos la respuesta
    EXEC sp_OAMethod @Object, 'responseText', @ResponseText OUTPUT;

    -- Imprimimos resultado
    PRINT @ResponseText;

    -- Eliminamos nuestro ID de objeto OLE
    EXEC sp_OADestroy @Object;
END
GO
```

Si quieres utilizar el procedimiento solo ejecuta
```SQL
DECLARE @JSON NVARCHAR(MAX) = N'{service:"notification",component:"notification",type:"send",data:{descripcion:"Notificacion desde sqlserver",observacion:"Primer notificacion desde sqlserver"},tags:{key_usuario:"7929777a-8cea-4c34-aec8-a22bb7439fac"}}';

EXEC spSendJSONNotification @JSON;
```
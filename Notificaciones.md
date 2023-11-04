# Notificaciones

## Notificaciones curl

Para realizar notificaciones por medio de bash usa 
```bash
curl --header "Content-Type: application/json" --data '{
    service:"notification",
    component:"notification",
    type:"send",
    data:{
        descripcion:"asdasd",
        observacion:"aafertg"
    },
    tags:{
        key_usuario:""
    }

}' --request POST https:/dhm.servisofts.com/images/api > .resp

```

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
    @data NVARCHAR(MAX),
    @tags NVARCHAR(MAX)
AS
BEGIN
    -- Declaramos la URL fija
    DECLARE @url VARCHAR(MAX) = 'https://dhm.servisofts.com/images/api';

    -- Declaramos una variable entero, para guardar el ID del objeto OLE que crearemos
    DECLARE @Object AS INT;

    -- Una variable cadena para la respuesta
    DECLARE @ResponseText AS VARCHAR(8000);

    -- Una variable cadena para el JSON que vamos a enviar
    DECLARE @Json NVARCHAR(MAX);

    -- Construimos el JSON que vamos a enviar, integrando los parámetros data y tags
    SET @Json = '{' +
                '"service":"notification",' +
                '"component":"notification",' +
                '"type":"send",' +
                '"data":' + @data + ',' +
                '"tags":' + @tags +
                '}';

    -- Creamos un objeto OLE para realizar la petición HTTP
    EXEC sp_OACreate 'MSXML2.XMLHTTP', @Object OUT;

    -- Establecemos la petición como POST, la URL y la asincronía en 'false'
    EXEC sp_OAMethod @Object, 'open', NULL, 'POST', @url, 'false';

    -- Establecemos el tipo de contenido a 'application/json'
    EXEC sp_OAMethod @Object, 'setRequestHeader', NULL, 'Content-Type', 'application/json';

    -- Enviamos la solicitud con el JSON en el cuerpo
    EXEC sp_OAMethod @Object, 'send', NULL, @Json;

    -- Obtenemos la respuesta
    EXEC sp_OAMethod @Object, 'responseText', @ResponseText OUTPUT;

    -- Imprimimos resultado
    PRINT @ResponseText;

    -- Eliminamos nuestro ID de objeto OLE
    EXEC sp_OADestroy @Object;
END
--GO

```

Si quieres utilizar el procedimiento solo ejecuta
```SQL
EXEC spSendJSONNotification
    @data = N'{"descripcion":"Notificacion desde sqlserver","observacion":"Primer notificacion desde sqlserver"}',
    @tags = N'{"key_usuario":"7929777a-8cea-4c34-aec8-a22bb7439fac"}';
```

## Triguers

### Al registrar tbven
```SQL
CREATE TRIGGER trgAfterInsertOnDm_cabfac
ON tbven
AFTER INSERT
AS
BEGIN
    DECLARE @vdoc NVARCHAR(MAX);
    DECLARE @data NVARCHAR(MAX);
    DECLARE @tags NVARCHAR(MAX);
    DECLARE @vcli VARCHAR(255); -- Ajusta la longitud si es necesario
    DECLARE @clinom VARCHAR(255); -- Ajusta la longitud si es necesario
    DECLARE @idcli INT;

    -- Obtenemos los valores de la fila insertada
    SELECT
	@clinom = tbcli.clinom
        @vcli = inserted.vcli,
	@vdoc = inserted.vdoc,
        @idcli = inserted.idcli
    FROM inserted, tbcli
	where tbcli.idcli = inserted.idcli;

    -- Convertimos el valor entero idcli a NVARCHAR para la concatenación
    SET @data = N'{"descripcion":"Compra aprobada para '+@clinom+'.","observacion":"Registro su compra # '+@vdoc+' ."}';
    SET @tags = N'{"idcli":"' + CAST(@idcli AS NVARCHAR(10)) + '"}'; -- Convierte idcli a NVARCHAR para JSON

    -- Verificamos si hay datos para enviar
    IF @data IS NOT NULL AND @tags IS NOT NULL
    BEGIN
        -- Ejecutamos el procedimiento almacenado
        EXEC spSendJSONNotification @data, @tags;
    END
END;
```
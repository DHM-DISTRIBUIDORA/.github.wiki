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

![logo 1](https://github.com/DHM-DISTRIBUIDORA/.github/assets/7370358/5a64bff1-5c8e-4d50-8ad8-de38b5d9897d)

## 31/07/2023

- En el documento se encuentra el siguiente formato.

#### Registros nuevos 
- Registrar conductor

#### Visitas a tiendas
- Mostrar todas las tiendas por ubicación asignada
- Mostrar en mapa todos los clientes y ruta asignada por vendedor
- Mostrar en mapa todos los clientes que realizaron un pedido

#### Geolocalización
- Asignación de ubicación a los vendedores (levantar pedido)
- Asignación de ubicación a los conductores (cobrar pedidos)
- Mostrar en mapa todos los clientes que no realizaron un pedido
- Mostrar estadística de los productos más vendidos
- Ubicación tiempo real vendedores y conductores.

## Tareas

### 01/08/2023
- ✅ Inicialmente se crea un acceso al mapa de clientes desde el perfil del vendedor (Esto para mejorar el tema de rendimiento al reducir la cantidad de clientes a solo los del vendedor)
- ☣️ El marker contendra un circulo con la cantidad de pedidos pendientes de entrega de cada cliente.
- ☣️ Al dar click en el marker nos direcciona al perfil del cliente en el cual podremos ver:
- ✅ Cantidad de compras
- ✅ Cantidad de pedidos
- ✅ Menor compra
- ✅ Mayor compra
- ✅ Ultima compra
- ✅ Primer compra
- ☣️ Grafico de compras y pedidos


### 02/08/2023
- ☣️ El marker contendra un circulo con la cantidad de pedidos pendientes de entrega de cada cliente.
- ☣️ Al dar click en el marker nos direcciona al perfil del cliente en el cual podremos ver
- ☣️ Grafico de compras y pedidos
- ✅ Cambiar el redireccionamiento desde el listado de clientes del vendedor cambiar del pedido al perfil cliente.
- ✅ Agregar boton de pedido al perfil de cliente.

### 07/08/2023
- ✅ Modificacion del perfil del vendedor con reportes actualizados, mayor venta, mayo pedido.
- ✅ Se corrigio el error al realizar el pedido en el server.

### 08/08/2023
- ✅ Modificacion del perfil del cliente con reportes actualizados, ubicacion, cantidad de compras, etc.

### 09/08/2023
- ✅ Se muestra la ubicacion de las tiendas por zona.
- ✅ Se muestra la ubicacion de las tiendas por vendedor.

### 10/08/2023
- ✅ Se Analiza la base DHM de pedidos y cobranzas

### 11/08/2023
- ✅ Agregando rastreo en backgroud.
- ✅ Iniciando el diseño de los mapas.
- ✅ Perfeccionando el manejo entre ventanas para una mejora en el UX.

### 14/08/2023
- ✅ Inicio de implementacion de grafico de pedidos.
- ✅ Inicio de implementacion de grafico de compras.
- ✅ Inicio de implementacion de grafico de ventas.

### 15/08/2023
- ☣️ Analisis de edicion de cliente. (Faltan ocultar datos)

### 16/08/2023
- ✅ Al editar el cliente, cuando presiones clilat aparece el mapa para cambiar la ubicacion.
- ✅ ☣️ Avance detenido, es necesario resolver los siguientes puntos de la etapa.
     - ☣️ Asignacion de ubicacion a los vendedores (Levantar pedido)
     - ☣️ Asignacion de ubicacion a los conductores (Cobrar pedido)

- ☣️☣️☣️ Segun nuestro entender asignacion de ubicaciones se refiere a un ruteo antes de salir a levantar y cobrar pedidos, es necesario que nos detallen digan el alcande de su sistema, Si tiene la capacidad de realizar ruteos, o la app debera hacerla.


### 18/08/2023
- ☣️ Se intento coordinar una reunion pero no se logro.

### 21/08/2023
- ✅ El marker contendra un circulo con la cantidad de pedidos pendientes de entrega de cada cliente.
- ✅ Al dar click en el marker nos direcciona al perfil del cliente en el cual podremos ver:
- ☣️ Grafico de compras y pedidos

### 22/08/2023
- Se realizo un analisis completo de la base de datos del Adminsis:

TableName | Nombre | RowCounts
-- | -- | --
tbvd | Venta detalle | 150935
tbsucesos | Logs | 142470
tbcob | Cobro | 111119
tbven | Venta | 69813
dm_log |   | 66860
tbvc | Venta Cobro | 66660
dm_cabfac |   | 49941
tbtgac |   | 37451
tbcli | Clientes | 36596
tbtrdet |   | 11736
tbTran |   | 11733
tbiv |   | 5705
tbcd | Compra detalle | 4157
tbtg |   | 2453
tbcbtes |   | 2034
tbcom | Compra | 1323
tbcp | Cobro Pago | 1016
tbprd | Productos | 1014
tbzon | Zonas | 469
tbpag | Pagos | 440
dm_docdet |   | 371
tbCtas |   | 356
tbaj | Ajustes | 321
tbTC | Tipo de cambio | 222
tbemp | Empleados | 143
dm_doccab |   | 116
tbprdlin | Categoria del producto | 94
tbwcols |   | 65
tbtras | Traspaso ede prodctos entre almacen | 49
tbds |   | 47
tbdsd |   | 47
tbcoldes |   | 34
tbcat | ? | 28
tbusc |   | 27
tbprv | Proveedor | 24
tbcanal | Tipo cliente | 22
tbCortes | (Cortes de moneda) | 17
tbbtipp |   | 10
tbvismot | Tipos de estado visita | 8
tbdosif |   | 7
tbbtiptcom |   | 5
tbitemub |   | 5
tbclirg |   | 4
tbalm | Almacen | 4
tbpDet |   | 4
tbbtipt |   | 3
tbbtiptcom2 | Tipo compra | 3
tbvistipo | Tipo de visita | 3
tbvtp | V (Contado / Credito) | 2
tbpro |   | 2
tbbmod | (Contado / Credito) | 2
tbfcom |   | 2
tbloc |   | 1
sysdiagrams |   | 1
tbsuc | Sucursal | 1
tbveh |   |  
tbudet |   |  
tbunicat |   |  
tbusalm |   |  
tbzongr |   |  
tbzp |   |  
tbvenadic |   |  
tbvenobj |   |  
tbvis |   |  
tbac |   |  
tbadic |   |  
tbag |   |  
dm_pago |   |  
dm_visitas |   |  
tbalmlin |   |  
tbap |   |  
tbciu |   |  
tbcliprec |   |  
tbcmp |   |  
tbcmp_prv |   |  
tbcmu |   |  
tbmarcaexp |   |  
tbnef |   |  
tbobj |   |  
tbobjuni |   |  
tbog |   |  
tboi |   |  
tbort |   |  
tbctrgrp |   |  
tbctsret |   |  
tbdep |   |  
tbfcomimp |   |  
tbfven |   |  
tbfvenimp |   |  
tbgastos |   |  
tbica |   |  
tbinicaja |   |  
tbfac |   |  
tbfacpl |   |  
tbprvzon |   |  
tbren |   |  
tbrutadia |   |  
tbse |   |  
tbprdmarca |   |  
tbprdmotor |   |  
tbprdfor |   |  
tbprdgrp |   |  


### 23/08/2023
- Se inicia el manual de uso de la aplicacion. Puedes verlo [aqui](manual).

### 24/08/2023
- Se realizo lo pendiente para la reunion.

### 26/08/2023
- ✅ El día de la raunion es Sabado, la cambiamos para el dia lunes.

### 28/08/2023
- ✅ Se realizó la reunion en las nuevas Oficinas de Dhm, con [Biskmark](Bismark), @ruddypazd y @rickypazd.
- ✅ Se mostró el perfil del vendedor.

### 31/08/2023
- ✅ Reunión con limber para configurar el entorno de pruebas en la api. 
- ✅ Se configuro exitosamente la api a la base de datos de pruebas "DHM 2023 PRUEBA"

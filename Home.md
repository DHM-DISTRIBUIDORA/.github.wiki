# DHM-DISTRIBUIDORA

![logo 1](https://github.com/DHM-DISTRIBUIDORA/.github/assets/7370358/5a64bff1-5c8e-4d50-8ad8-de38b5d9897d)

En esta seccion explicaremos paso a paso el desarrollo del nuevo sistema DHM-DISTRIBUIDORA.

- [Server](server)
- [Base de datos](BaseDeDatos)
- [Ver nuestra web](http://181.188.139.50:9090/DHM/)


## 27/06/2023

- Se firma el [Contrato](https://github.com/DHM-DISTRIBUIDORA/.github/files/11924558/Contrato.Responsabilidades.para.DIB.1.pdf) el dia 27/06/2023.
- Se autorizan las siguientes [etapas](https://github.com/DHM-DISTRIBUIDORA/.github/files/12034354/1_4988093142612837330.pdf)
- En el contrato dice que se inicia el 26/06/2023.
- Se comprometen en pagar el 28/06/2023.

## 28/06/2023

- Se efectua el primer pago.
- Se crea la Organizacion de [DHM-DISTRIBUIDORA](https://github.com/DHM-DISTRIBUIDORA) en github.
- Se crea el [Figma](https://www.figma.com/file/aG0RnrwDoTxHA6pcBHEKj4/Proyecto-DIB---Zaeli?type=design&node-id=0-1&mode=design&t=YfZZguhVXOF1JUMG-0) para iniciar el diseño.

## 29/06/2023

- Se crea server backend Java.
- Se crea la base de datos [Postgres](https://www.postgresql.org/).
- Se crea la App ios y android y las tiendas.

## 30/06/2023
- Se crea esta Wiki.
- Se tiene la primer interaccion con el cliente [Limbert](Limbert)
- El cliente nos Da los permisos para el anydesk y windows.
- Detectamos que su servidor de base de datos es SQLServer 10.50.4000
- Este server contiene 8 Bases de datos: "BDCONF", "DHM 2022", "DHM 2023", "DHM 2023 Junio", "DHM FISCAL 2", "DHM FISCAL 2023", "EJEMPLO", "ZAELI".
- En los archivos php expuestos en el server para la anterior aplicacion se utilizaba la base de datos "DHM 2023" utilizaremos la misma.
- Se instala [docker](https://www.docker.com/) al server para ejecutar un servicio jar que consuma una funcion de la base de datos.
- Se instala VsCode para editar los archivos mas facilmente.
- Se crea un html para que los archivos .php no esten a simple vista [Web](http://181.188.139.50:9090/DHM/)

## 03/07/2023
- Al iniciar el dia despues de configurar el servidor el fin de semana, por haber instalado [VSCode](https://code.visualstudio.com/) se puso como predeterminado y no podian abrir los .sql no habria con [SQL-server](https://www.microsoft.com/en-us/sql-server).
- Se armo una reunion al medio dia para coordinar formas de trabajo, pero quedamos en que [Servisofts](https://servisofts.com/) va a armar su entorno de pruebas, realizamos el desarrollo del robot y se lo instala en produccion con un supervisor.
- Se finalizo el robot y se subio al servidor pero es necesario reiniciar el servidor para que tengan efecto los cambios de docker y levantar el robot.
- Se necesita definir hacia donde va la App.

## 04/07/2023
- 13:00 se reinicio el servidor DHM.
- 14:00 se quedo en los siguientes puntos a tratar.

* Puntos para la App *
1.	Que la aplicación pueda registrar un pedido en sistema
🎗️

2.	Ver los productos o inventario de su almacen
✅

3.	Que se pueda importar la información (en este caso que muestre automáticamente)
✅

4.	Que siga la terminación o numeración actual para la creación de un usuario o cliente, tal cual esta en la base de datos. Ej. Creación de nuevo usuario A0081
🎗️

5.	De ser posible mostrar algo de geolocalización

☣️` Qué cosas vamos a mostrar`


* Para tomar en cuenta:*
1.	Se prevé que el almacen sea dividido en 2 partes; Ej. DHM 1 y DHM 2, DHM 1 solo podrá vender ciertas categorías de productos y de igual manera DHM 2 otras categorías de productos.

☣️ Es necesario saber la relación entre la tabla `dm_categorias` y la tabla `tbalm`. 

☣️ Tienen imagenes de sus productos en su actual sistema? Y si es asi donde las encontramos.

☣️ Es necesario saber para que se utiliza la tabla `dm_cabfac` y porque tiene latitud y longitud. 

Las unicas tablas con latutid y longitud son 
- `dm_cabfac` (Casi todos tienen)
- `dm_clientes` (Ninguno tiene)
- `tb_cli` (Algunos tienen)

## 05/07/2023
- Interaccion con [Limbert](Limbert), nos comenta que van a abrir una nueva sucursal y tienen el problema que no estan en red por lo que necesita la cotizacion de una VPN para su nueva sucursal.

- Se le pregunto sobre levantar el Docker desde la pc local bajo supervision.
- Se le pregunto sobre que cosas vamos a mostrar en lat - long y me dijo que me comunique con [Biskmark](Bismark)

## 06/07/2023
- Se terminó el CI/CD para la automatizacion las app en las tiendas.
- Se realizó un gran avance en el desarrollo de la app.

## 07/07/2023
- ☣️ El proyecto se está retrazando por falta de los siguientes puntos.
- ☣️ No se encuentra en el sistema de DHM ningun pedido registrado. O quiza no logramos encontrar las tablas correctas de los pedidos.
- ☣️ Es necesario encender el docker desde el servidor de manera Fisica.
- Para adelantar estamos avanzando en Usuarios


## 08/07/2023
- ✅ Javier dice que [Limbert](Limbert) ya habilitó la virtualizacion por hadware en el servidor. 
- ⚠️ revisar si levantaron el docker desktop. 
- ☣️ seguimos con el pendiente de la tabla pedido. 
- ☣️ Seguimos sin saber de donde sacan las imágenes. 

## 10/07/2023
- ✅ El servidor ya tiene Docker
- ☣️ seguimos con el pendiente de la tabla pedido. 
- ☣️ Seguimos sin saber de donde sacan las imágenes. 
- Se instalo el robot pero hay un problema al conectar el jar con la base de datos SqlServer

## 11/07/2023
- ✅ El servidor ya tiene Docker
- ☣️ seguimos con el pendiente de la tabla pedido. 
- Se soluciono el problema del Jar (Habia que cambiar el .security en la instalacion del jkd).
- Se inicio el robot de menera exitosa conectado con la base de datos SQlServer. ✅ 🈯️ 💹 ❇️ ✳️ ❎♍️ ♎️🟢🟩
- ☣️ Ocurre un problema, actualmente el router se encuentra haciendo un nateo del puero 9090 hacia el servidor, este puerto es utilizado para acceder a un Servicio Apache Tomcat que expone Un listado de archivos `.php` que vuelven vulnerable la informacion de acceso al servidor.
- Se recomienda desactivar el servicio tomcat (Si no se esta utilizando) y asignar el puerto 9090 al `robot integrador` ♍️
- Otra alternativa seria asignar un nuevo puerto en el ruter (Pero esto dejaria vulnerable el servidor por los archivos php) ⚠️
- ☣️ Seguimos sin saber de donde sacan las imágenes. 
- Ya que no se obtuvo ninguna respuesta sobre la tabla pedido iniciamos nuestra propia investigacion.
- Se leyo la documentacion del sistema ADMINSIS y se encontro una tabla pedido el el modulo de compras, lo que nos da a entender que hacer ordenes de compra y eso son pedidos.
- No existe nigun pedido de ventas en el sistema ADMINSIS.
- Sin embargo en la base de datos se encuentra la tabla `dm_pedido` que lleva un estandar de nomenclatura diferente a la del sistema ADMINSIS que todas sus tablas inician con el nombre `tb`. Segun parece que alguien mas luego de los desarrolladores orginales del software intento generar algun pedido en el sistema. 
- Para poder seguir avanzando en esta etapa es necesario tener claro lo siguiente.

- En el documento en la etapa 1, solicita textualmente `Registrar un pedido en el sistema ADMINSYS`, ☢️☢️☢️ es necesario saber que clace de pedido vamos a realizar, si es un pedido de compra como lo hacen en el sistema ADMINSYS, o es un pedido de venta cosa que no tiene el sistema ADMINSYS pero existe una tabla que alguien creo. Podemos utilizar esa tabla para realizar pedidos de venta si es que estos son los requeridos en el docuemnto. Quedamos a la espera de esta respuesta para continuar con el avance.

## 12/07/2023
- ✅ [Limbert](Limbert) habilito el puerto 9091 para la Api SqlServer.
- ✅ Reunion con DHM para coordinar mañana a las 4pm
- ☣️ Seguimos sin saber de donde sacan las imágenes. 
- ☣️ Seguimos sin saber el tema del pedido
- ☣️ Codigos de tbemp

## 13/07/2023
- ✅ Se realizo la reunion con [Biskmark](Bismark), se mostro que al hacer la venta se hace una nota de venta y esa nota de venta es un pedido. todo esta en video.

## 18/07/2023
- Resultado de analisis pedido.

El pedido es una nota de entrega en el sistema ADMINSIS

![image](https://github.com/DHM-DISTRIBUIDORA/.github/assets/7370358/6c2ed429-5ea2-4baa-9db6-6adf4adc6428)

Al realizar una nota de entrega el sistema ADMINSYS afecta 5 tablas.

- tbvc (Cobranza a una venta)
```json
{
    "vcidcen": 0,
    "idog": 0,
    "vctipo": 0,
    "idpl": 0,
    "vctc": 1,
    "vcdet": "Pago al contado Doc: VD-068302", //✅
    "idcob": 116537,
    "vcidcta": 0,
    "sucreg": 0,
    "idven": 77648, //✅
    "vcimp": 4,
    "fecmod": "2023-07-19 02:22:38.0",
    "vcidg": 0,
    "vcest": 1,
    "vcimpus": 0.5747126405282259, //✅
    "vcidiv": 0,
    "idvc": 117044, //✅
    "usumod": "BISMARK", //✅
    "idcmp": 0
}
```
- tbven (Venta)
```json
{
    "vmpimp": 0,
    "vpint": 0,
    "vmpid": 1,
    "vanudesfin": 0,
    "vdocid": 1,
    "vcuoini": 0,
    "idven": 77648,
    "idcli": 2679, //✅
    "vnit": "2332706020", //✅
    "vemid": 0,
    "vpla": 0,
    "venest": 0,
    "vnau": "0",
    "vcli": "ARMINDA TORREZ", //✅
    "vefa": "V",
    "vtipp": 0,
    "vtipo": "VD",
    "vtog": 0,
    "vmoneda": 0,
    "vtc": 6.96,
    "vnum": 69633, //✅
    "vtipa": 0,
    "vdet": "VENTA", //✅
    "vdesc": 0,
    "sucreg": 0,
    "vanumpimp": 0,
    "fecmod": "2023-07-19 02:22:38.0",
    "vdoc": "068302", //✅
    "vncuo": 0,
    "vfec": "2023-07-19 00:00:00.0", //✅
    "usumod": "BISMARK", //✅
    "idemp": 41, //✅
    "vcon": "0",
    "vidzona": 119  //✅
}
```
- tbcob (Cobranza)
```json
{
    "idac": 0,
    "idcob": 116537,
    "cobidtg": 0,
    "cimpus": 0,
    "bord": 73,
    "idven": 0,
    "idcli": 0,
    "idctabco": 0,
    "cdoc": "VC-068662", //✅
    "cbtc": 0,
    "cnrocon": "0",
    "cimp": 0,
    "cidcen": 0,
    "cest": 1,
    "cfec": "2023-07-19 00:00:00.0", //✅
    "cpagadocon": 4,
    "sucreg": 0,
    "fecmod": "2023-07-19 02:22:38.0", //✅
    "ctipodoc": 0,
    "cbmoneda": 0,
    "usumod": "BISMARK", //✅
    "idiv": 0,
    "cobcambio": 0,
    "idemp": 41,
    "cdet": "Pago al contado Doc: VD-068302", //✅
    "ctipo": 1
}
```
- tbsucesos (Eventos del sistema)
```json
{
    "scsdetalle": "Registro de ventas",
    "scsredpc": "SERVIDORDHM", //✅
    "scsventana": "Facturación", //✅
    "scsversion": "1.0.3667", //✅
    "scsaccion": "NUEVO",
    "scstipo": "S",
    "scshora": "2023-07-19 02:22:38.597", //✅
    "scsiddoc": 77648,
    "scstabla": "tbven,tbvd,tbcob,tbvc",
    "scsusuario": "BISMARK", //✅
    "scsfechadoc": "2023-07-19 00:00:00.0",
    "idscs": 142424,
    "scsnrodoc": "068302"
}
```
- tbvd (Venta detalle)
```json
{
    "vdsercanus": 0,
    "vdanutice": 0,
    "vddesppus": 0,
    "vdanucan": 0,
    "vddesprus": 0,
    "vdanuimp": 0,
    "vdpre": 4,
    "idse": 0,
    "vdcxu": 1,
    "vdpreconus": 0,
    "vdice": 0,
    "vdpreus": 0.5747126405282259, //✅
    "vdtpreus": 0,
    "vdunid": "BOLSA", //✅
    "fecmod": "2023-07-19 02:22:38.0", //✅
    "vddesc": 0,
    "vdidobj": 0,
    "vdest": 0,
    "vdserpreus": 0,
    "vddesotus": 0,
    "idvd": 167848,
    "usumod": "BISMARK", //✅
    "vdimpconus": 0,
    "idcentro": 0,
    "vddescus": 0,
    "vdiceus": 0,
    "vdimpus": 0.5747126405282259,
    "vdtpre": 2,
    "vdcan": 1, //✅
    "vddespp": 0,
    "idprd": 349, //✅
    "idalm": 1,
    "idven": 77648, //✅
    "vddespr": 0,
    "vdpcos": 2.719473,
    "vdanuice": 0,
    "vdpcosus": 0.390728877168804,
    "vdicetus": 0,
    "vdanudes": 0,
    "vdpreofus": 0,
    "vddescaus": 0,
    "vdpreof": 4,
    "sucreg": 0,
    "vdtipo": 0,
    "vdimp": 4,
    "vddesca": 0,
    "vdnfila": 1,
    "vdunitip": 1,
    "vdicet": 0,
    "vddesot": 0
}
```

## 19/07/2023
- ✅ Ya sabiendo como funciona el pedido se inicio con el carrito de compras por parte del cliente.
- ✅ Se arma la [estructura y forma](Estructura-y-forma-del-sistema) del sistema.


## 20/07/2023
- ✅ Se crea el primer pedido afectando a las tablas necesarias, es un pedido (Beta) todavia tenemos campos pendientes por analizar.
- ✅ Se crean los perfiles de Vendedor, Transportista y Cliente

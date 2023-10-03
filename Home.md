![logo 1](https://github.com/DHM-DISTRIBUIDORA/.github/assets/7370358/5a64bff1-5c8e-4d50-8ad8-de38b5d9897d)

En esta seccion explicaremos paso a paso el el sistema DHM-DISTRIBUIDORA.


- [Server](server)
- [Base de datos](BaseDeDatos)
- [Admisis php](http://181.188.139.50:9090/DHM/)
- [Servisofts App](https://dhm.servisofts.com/)

# Introduccion
Basicamente la app a realizar sigue el siguiente proceso.

DHM es una distribuidora mayorista de productos que se encarga de vender y  repartir a las diferentes tiendas de la ciudad de Santa Cruz de la sierra Bolivia.

Al crecer la empresa se toma la desicion de adquirir el sistema AdminSys un sistema de escritorio, con base de datos SQL-Server, que se encarga del manejo contable, compras, ventas, pedidos y distribucion. la problematica es que al evolucionar la empresa, es necesario un mejor manejo de la informacion ya almacenada y al mismo tiempo estar a la vanguardia de la tecnologia.

Es por esto que la app a desarrollar se integra de manera directa a la base de datos del sistema AdminSys sin alterar de ninguna manera la estructura de sus tablas. Solamente haciendo ABMs y exponiendo un puerto en su servidor para la comunicacion de nuestro Robot con los servidores de Servisofts.

Los servidores de servisofts almacenan su propia informacion y se encargan de gestionar los diferentes dispositivos moviles.

Al finalizar la app el objetivo es tener 4 actores.

### Administrador (Hace todo y ...
- Tiene un mapa con la ubicacion de todos sus vendedores activos)
- Tiene un mapa con la ubicacion de todos sus repartidores activos)
- Reporte por analizar


### Vendedor (Sale a realizar ventas 'pedidos' a sus diferentes clientes).
- Listado de clientes
- Mapa con la ubicacion de su cliente
- Puede modificar la ubicacion de su cliente
- Ver el perfil del cliente


### Repartidor (Sale a repartir productos 'pedidos' a sus diferentes clientes).
- 


### Cliente (Realiza pedidos o su vendedor lo puede realizar por ellos).
- Ve las seccion de compra de productos 
- Puede realizar pedidos por medio de un carrito.




# Etapas de desarrollo

- [Etapa 1](Etapa1)
- [Etapa 2](Etapa2)
- [Etapa 3](Etapa3)
- [Etapa 4](Etapa4)
![Imagen Manual Usuario](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/manulUsuario.jpg)

## 1. Introducción

Este manual le permitirá aprender a utilizar las funcionalidades básicas de Bait Videogame Shop.  
Establece los pasos específicos para el uso de un usuario como de un administrador.  

Bait es una aplicación que implementa una tienda online de videojuegos donde los clientes pueden  
registrar y comprar productos. La aplicación también permite acceder como administrador para  
administrar las información, actualizar campos ...

---

## 2. Objetivos

Se pretende mostrar de una manera clara y concisa el funcionamiento de la aplicación paso a paso.

---
## Indice
- <a href="#principal">Pantalla inicial</a>
- <a href="#cliente">Pantalla Cliente.</a>
- <a href="#registro">Registrarse</a>
- <a href="#login">Iniciar Sesión</a>
- <a href="#buscar">Acceder sin cuenta</a>
- <a href="#opcionesCliente">Pantalla de las opciones del Cliente</a>
- <a href="#principalAdmin">Pantalla Administrador</a>
- <a href="#modClientes">Modificar Clientes</a>
- <a href="#modProductos">Modificar Productos</a>
- <a href="#modCategorias">Modificar Categorias</a>
- <a href="#modMarca">Modificar Marcas</a>
- <a href="#modPedidos">Modificar Pedidos</a>
- <a href="#modEnvios">Modificar Envios</a>

# 3. Manual de Opciones

## <a name="principal">3.1 Pantalla inicial</a>

La pantalla de inicio de la aplicación muestra un menú con tres opciones:

![Imagen menu principal](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuPrincipal.PNG)

- Empleado: Esta opción permite acceder como administrador
- Cliente: Esta opción permite acceder como Cliente
- Salir: Esta opción cierra el programa

## <a name="cliente">3.2 Pantalla Cliente</a>

La siguiente pantalla consta del registro del cliente, login si ya dispone de cuenta y acceder sin  
cuenta. La ultima opciones "Salir" vuelve al menú anterior.

![Imagen menu cliente](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuUsuario.PNG)

### <a name="resgistro"> 3.2.1 Registrarse</a>

En esta opción se pedirán los siguientes datos para realizar el registro. En caso de error en alguno  
de los campos provocara un error al registrar el usuario y volverás a la "Pantalla del cliente".

Datos que se pedirán en el registro:

- dni: dni valido de la persona (ej: 80452721D)
- nombre: nombre del cliente
- apellidos: los apellidos del cliente
- email: correo electrónico en formato correcto(ej: caweca9047@gmail.com)
- direccion: dirección de domicilio de la cliente
- telefono: teléfono fijo o móvil del cliente
- pais: Pais de residencia del cliente
- codigo postal: código postal del domicilio del cliente
- provincia: provincia de residencia del cliente
- nombre de usuario: nombre de usuario para acceder a la aplicación
- contraseña: contraseña par acceder a la aplicación

Tras añadir estos campos se accederá directamente a la <a href="opcionesCliente">3.3 Pantalla de opciones del cliente</a>.

### <a name="login">3.2.2 Iniciar Sesión</a>

En esta opción se pedirá el nombre de usuario y la contraseña para acceder como cliente, que te llevará  
a la <a href="#opcionesCliente">3.2.4 Pantalla de opciones del Cliente.</a> En caso de error fallará el  
inicio de sesión y se volverá al menú anterior.

### <a name="buscar">3.2.3 Acceder sin cuenta</a>

Esta opción permite acceder al sistema para ver y consultar los productos que dispone la tienda. Por esta  
vía solo se pueden ver y buscar productos, solo se podrá comprar productos si dispones de cuenta.

En el menú de buscar productos se dispondrán de las siguientes opciones:

![Imagen buscar producto](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/buscarCliente.PNG)

- Buscar producto por nombre: En esta opción podrás añadir una palabra que buscara si la contiene algún  
 producto, y te mostrar los resultado.
- Buscar producto por categoria: en esta opción tendrás que añadir la categoría del producto para ver  
todos los productos relacionados.
- Buscar producto por marca: en esta opción tendrás que añadir la marca para buscar todos los productos  
 relacionados.
- Listar todos: en esta opción se listarán todos los productos de la tienda.
- Salir: sale al menú anterior

<div id='id1' />

### <a name="opcionesCliente">3.2.4 Pantalla de opciones del Cliente.</a>

En esta pantalla contendrá todas las opciones que puede realizar el cliente registrado dentro de la aplicación.

![Imagen menu opciones Cliente](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuOpcionesCliente.PNG)


- Añadir saldo: esta opción te pedirá una cantidad que se añadir a tu monedero par seguir comprando en   
la aplicación
- Realizar pedido: esta opción te permitirá realizar un pedido, introduciendo el id del producto a comprar  
y la cantidad que quieres pedir de ese producto
- Buscar productos: te llevara al menú del producto donde podrás ver y buscar los productos que dispone la tienda
- Ver pedidos: lista los pedidos que has realizado
- Ver envios: lista la envios que has realizado
- Ver mis datos: se mostrará todos los datos del usuario actual
- Editar mis datos: te permite modificar tus datos personales
- Salir: sale a la pantalla anterior

## <a name="principalAdmin">3.3 Pantalla de administrador</a>

Al seleccionar la opción de Administrador en la pantalla principal. Se pedirá:

- nombre de acceso: el nombre de acceso de un administrador
- contraseña: la contraseña para acceder

Si las credenciales estan correctas se accederá al menú de opciones del administrador

![Imagen menú opciones Admin](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/opcionesAdmin.PNG)

### <a name="modClientes">3.3.1 Modificar Clientes</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar clientes. Aparte de la  
opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD Cliente](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuCRUDCliente-Bait.PNG)


### <a name="modProductos">3.3.2 Modificar Productos</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar productos. Aparte de la  
opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD Productos](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuCRUDProducto-Bait.PNG)

### <a name="modCategorias">3.3.3 Modificar Categorías</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar categorías. Aparte de la  
opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD Categoria](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuCRUDCategoria-Bait.PNG)


### <a name="modMarcas">3.3.4 Modificar marcas</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar marcas. Aparte de la opciones  
de salir que te devolverá al menú anterior.

![Imagen menú CRUD marcas](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuCRUDMarca-Bait.PNG)


### <a name="modPedidos">3.3.5 Modificar Pedidos</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar pedidos. Aparte de la opciones  
de salir que te devolverá al menú anterior.

![Imagen menú CRUD pedidos](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/MenuCRUDpEDIDO-Bait.PNG)


### <a name="modEnvios">3.3.6 Modificar Envios</a>

En esta opciones tendrás las opciones de eliminar, modificar o buscar envios. No podrá insertar ya que los envios  
se crean automáticamente. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD administradores](https://github.com/Regnierd/Bait-VideogameShop/blob/master/img/OpcionesEnvios.PNG)
---

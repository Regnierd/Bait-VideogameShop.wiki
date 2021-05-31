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

![Imagen menu principal](https://drive.google.com/uc?export=view&id=190C-Lr-MsDLopBuzyGKpCocbOlbCEgXY)

- Empleado: Esta opción permite acceder como administrador
- Cliente: Esta opción permite acceder como Cliente
- Salir: Esta opción cierra el programa

## <a name="cliente">3.2 Pantalla Cliente</a>

La siguiente pantalla consta del registro del cliente, login si ya dispone de cuenta y acceder sin cuenta. La ultima opciones "Salir" vuelve al menú anterior.

![Imagen menu cliente](https://drive.google.com/uc?export=view&id=11u9OHPTsQqDgLev_fQc-r6EAMIHzpKF2)

### <a name="resgistro"> 3.2.1 Registrarse</a>

En esta opción se pedirán los siguientes datos para realizar el registro. En caso de error en alguno de los campos provocara un error al registrar el usuario y volverás a la "Pantalla del cliente".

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

Tras añadir estos campos se accederá directamente a la "3.3 Pantalla de opciones del cliente" , al salir de este menú deberá seleccionar la opción "3.2.2 Iniciar sesión" e introducir su nombre de usuario y contraseña

### <a name="login">3.2.2 Iniciar Sesión</a>

En esta opción se pedirá el nombre de usuario y la contraseña para acceder como cliente, que te llevara a la [3.2.4 Pantalla de opciones del Cliente](#id1). En caso de error fallara el inicio de sesión y se volverá al menú anterior.

### <a name="buscar">3.2.3 Acceder sin cuenta</a>

Esta opción permite acceder al sistema para ver y consultar los productos que dispone la tienda. Por esta vía solo se pueden ver y buscar productos, solo se podrá comprar productos si dispones de cuenta.

En el menú de buscar productos se dispondrán de las siguientes opciones:

![Imagen buscar producto](https://drive.google.com/uc?export=view&id=1PkXRR-sh9nhJ6HVTv0VEcJhAQzKXTH-w)

- Buscar producto por nombre: En esta opción podrás añadir una palabra que buscara si la contiene algún producto, y te mostrar los resultado.
- Buscar producto por categoria: en esta opción tendrás que añadir la categoría del producto para ver todos los productos relacionados.
- Buscar producto por marca: en esta opción tendrás que añadir la marca para buscar todos los productos relacionados.
- Salir: sale al menú anterior

<div id='id1' />

### <a name="opcionesCliente">3.2.4 Pantalla de opciones del Cliente.</a>

En esta pantalla contendrá todas las opciones que puede realizar el cliente registrado dentro de la aplicación.

![Imagen menu opciones Cliente](https://drive.google.com/uc?export=view&id=1BK_z8qQqavrkBZrutQDmYu78FLPlMOXJ)


- Añadir saldo: esta opción te pedirá una cantidad que se añadir a tu monedero par seguir comprando en la aplicación
- Realizar pedido: esta opción te permitirá realizar un pedido, introduciendo el id del producto a comprar y la cantidad que quieres pedir de ese producto
- Buscar productos: te llevara al menú del producto donde podrás ver y buscar los productos que dispone la tienda
- Ver pedidos: lista los pedidos que has realizado
- Ver compras: lista la compras que has realizado
- Editar mis datos: te permite modificar tus datos personales
- Salir: sale a la pantalla anterior

## <a name="principalAdmin">3.3 Pantalla de administrador</a>

Al seleccionar la opción de empleado en la pantalla inicial. Se pedirá:

- nombre de acceso: el nombre de acceso de un administrador
- contraseña: la contraseña para acceder

Si estas no da errores se accederá al menú de opciones del administrador

En esta pantallas se podrán ver los campos que el administrador puede insertar, modificar, eliminar y buscar.

![Imagen menú opciones Admin](https://drive.google.com/uc?export=view&id=1R1F9wbMaHzEB_mCp1l8qVq-fLQX5JYB8)

### <a name="modClientes">3.3.1 Modificar Clientes</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar clientes. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD Cliente](https://drive.google.com/uc?export=view&id=1qYbhht-6vRNqW5tNp75ccuHCxfyq8JXM)


### <a name="modProductos">3.3.2 Modificar Productos</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar productos. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD Productos](https://drive.google.com/uc?export=view&id=1OEM1V_-benncXZbMTy77d7S3IV-H4dFQ)

### <a name="modCategorias">3.3.3 Modificar Categorías</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar categorías. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD Categoria](https://drive.google.com/uc?export=view&id=1iEzLykcr8u0UKAdYTmHyzmCGJXmi23uy)


### <a name="modMarcas">3.3.4 Modificar marcas</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar marcas. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD marcas](https://drive.google.com/uc?export=view&id=1IHxJ7j-nF8k1Fl7ky9v06HQbXnVew4XU)


### <a name="modPedidos">3.3.5 Modificar Pedidos</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar pedidos. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD pedidos](https://drive.google.com/uc?export=view&id=12OiGXTAEvLSbZS2Z3dq7w4IYTq4_Yc3f)


### <a name="modAdmin">3.3.6 Modificar Administradores</a>

En esta opciones tendrás las opciones de insertar, eliminar, modificar o buscar administradores. Aparte de la opciones de salir que te devolverá al menú anterior.

![Imagen menú CRUD administradores](https://drive.google.com/uc?export=view&id=1HmzdI5mXhSIEKqUL_RmmtirQCeiOXuXY)


---





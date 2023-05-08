# RF005 
Tener un autentificador de doble factor (usuario y clave) para efectuar las transacciones.

## HU012 Autentificador de doble factor
Como usuario, quiero tener un autentificador de doble factor en el momento que realice mi transacción de pago para tener más seguridad y confianza a la hora de efectuar el pago
### Wireframe
![image](https://user-images.githubusercontent.com/132705100/236926307-89030aa0-730e-4f46-8848-aa4d45ca015b.png)
### Criterios de aceptacion
* 	El autentificador corresponderá a un pin de 6 dígitos.
* 	El pin se enviará al correo electrónico asociado con la cuenta.
* 	El campo no puede estar vacío.
* 	El campo corresponderá a datos de tipo numérico
* 	El campo no podrá validarse si hay menos de 6 caracteres numéricos.
* 	Una vez el usuario de click en “autentificar” el sistema deberá verificar el pin.
* 	Una vez se verifique el pin, el sistema completa la transacción.
* 	En caso de que el pin no responda, no se podrá efectuar la transacción.
* 	La interfaz deberá integrarse correctamente con el resto de la página

## HU013 Confirmación vía mail
Como usuario, quiero que después de efectuar una transacción se envíe un mensaje de confirmación de pedido a mi correo electrónico para evitar fraudes en la página y seguir mi pedido
### Wireframe
![image](https://user-images.githubusercontent.com/132705100/236926476-4637084d-9f56-4147-9992-118a39ded0ff.png)
### Criterios de aceptacion.
* 	El mail deberá contener toda la información relacionada con el pedido (id, datos del usuario, tarjeta utilizada, dirección, preferencias de envío y empaquetado
* 	El mail deberá ser enviado al correo electrónico asociado a la cuenta previamente registrada.
* 	El mail deberá enviarse de manera inmediata.



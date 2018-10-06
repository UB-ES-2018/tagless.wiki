Pongo comandos que me han ayudado a que funcionara *de momento* lo de la base de datos.

Primero un install de mysql, luego necesitaremos el server:
`$ sudo apt-get install mysql-server`

Luego, para crear la base de datos en local, accederemos mediante:
`$ sudo mysql -uroot -p1234`
(si no sale contraseña, tendria que salir para crearla)
Luego se entra en el menu de mysql y puedes crear la BD tagless
`$ create database tagless;` (para asegurarse que esta bien creada puedes hacer un show databases; ) 


Como no me detectaba el password y petaba todo el rato, con esto se ha solucionado y por fin arrancaba la BD.
`$ ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';`


(to be continued...) 
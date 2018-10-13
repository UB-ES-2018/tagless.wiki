Se trata de un módulo de ORM (del inglés Object Relational Mapping). Nos facilitará la tarea de tener siempre apunto nuestra base de datos por lo tanto considero que merece la perder algo de tiempo en esta tool. 

¿Setup?

Abre tu consola y ejecuta los siguientes comandos

npm install --save sequelize 

npm install --save mysql2

npm install -g sequelize-cli (¿tienes problemas ejecutando esta instrucción?, entonces dirigite al proyecto y  ejecuta

npm install -D sequelize-cli, esto te permitirá usar cli solo en tu proyecto y no de forma global)

¿Cómo puedo crear un nuevo modelo usando sequelize?

  Una vez realizado el setup (partiendo de la base de que ya se ha inicializado el proyecto con sequelize-cli: esto lo sabrás porque habrá un directiorio migrations, config de environments (por defecto dev, test y production) ) crear nuevos modelos resulta ser una tarea sumamente sencilla.

Ejemplo: Crear la clase Thread, con atributos id (type string), title (type string), description (type string). 
Volvemos a la consola y ejecutamos el siguiente comando

sequelize model:generate --name Thread --attributes title:string,description:string

Un nuevo archivo de migración se incluirá al projecto, así como una clase thread.js en el folder denominado "models".

¿Quieres mapear la nueva entidad a tu base de datos?

Bien pues entonces dirigite al archivo config.json dentro de la carpeta config. Por defecto se usa el entorno de development por lo que cercionate de que está correctamente configurado, esto es: username: "root", password: "1234", database: "tagless", host: "127.0.0.1", dialect: "mysql"... ¿Todo correcto?

Volvemos pues a la consola y ejecutado el siguiente comando:
   >sequelize db:migrate (aplicará las migraciones que estén sin aplicar en tu db) 

Importante: siempre add to Git los archivos de migración o la base de datos de nuestros compañeros no se actualizará
satisfactoriamente. 

[Incluido 13/10/2018]

¿Cómo modifico una entidad?

Ya sea que quieras remover/añadir o modificar el tipo de alguno/s de los atributos de una entidad ya generada por
sequelize-cli será necesario que generes un archivo de migración e implementes la modificación correspondiente usando queryInterface. 

Ejemplo: Tengo la entidad Comment con los siguientes atributos: id (type INTEGER), creationDate (type DATE) y description (type STRING) y quiero incluir un nuevo atributo denominado userId type: INTEGER.
En models/Comment.js incluiría el atributo.
Usando sequelize-cli generaría el archivo de migración con el siguiente comando:

sequelize migration:generate --name [NameMigration]

en este caso [NameMigration] podría ser por ejemplo AddUserIdToComment o similar, cuanto más comprensible mejor.
Una vez ejecutado el comando un nuevo archivo aparecerá en migrations folder. Éste contiene la definiciíon de 
un par de métodos: UP, DOWN. Permiten aplicar la migración y deshacerla respectivamente.

sequelize db:migrate aplica el método UP, sequelize migrate:db:undo por el contrario deshace la migración aplicando el método DOWN. Es por este motivo en este ejemplo UP debe añadir una nueva columna llamada 'userId' del tipo STRING a la table 'Comments' y el método DOWN eliminar dicha columna pues este es el behaviour que se espera.

Dentro de UP hallariamos el siguiente código:

return queryInterface.addColumn('Comments', 'userId', { type: Sequelize.STRING });

Dentro de DOWN hallariamos el siguiente código:

return queryInterface.removeColumn('Comments', 'userId'); 

La documentación sobre sequelize y su uso será extendido próximamente en la WIKI. 

[Webs recomendadas]
https://medium.com/@prajramesh93/getting-started-with-node-express-and-mysql-using-sequelize-ed1225afc3e0
http://docs.sequelizejs.com/


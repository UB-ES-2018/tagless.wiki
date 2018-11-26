Todas las rutas llevaran el prefijo <b>/API</b>.

En el perfil de usuario podreis encontrar la API que se otorga al registrarse. 

Entonces, tenemos en la carpeta API dentro de API-file.js todas las funciones que podran ser usadas:

<li> <b>GET</b> /API/users </li>
<p>Devuelve toda la informacion del usuario conectado a traves de la API key </p>

<li> <b>GET</b> /API/user/:user </li>
<p>Devuelve toda la informacion del usuario conectado a traves de la API key </p>

<li> <b>GET</b> /API/threads
<p>Devuelve todos los threads independientemente del user logueado</p>

<li> <b>GET</b> /API/thread/:id
<p>Devuelve el thread asociado a la id que se pasa</p>

<li> <b>GET</b> /API/thread/:id/comments
<p>Se devuelven todos los comentarios associados a un thread</p>

<li> <b>POST</b> /API/signup </li>
<p>Se registra un usuario a la plataforma. 
As headers we have:
<ul><li>api-key : "Api key provided in the profile"</li>
<li>Content-Type : application/x-www-form-urlencoded</li>
</ul>
As x-www-form-urlencoded data we have 3 keys:
<ul><li>username</li>
<li>email</li>
<li>password</li></ul></p>

<li> <b>POST</b> /API/createThread </li>
<p>Se crea un thread en la plataforma. 
As headers we have:
<ul><li>api-key : "Api key provided in the profile"</li>
<li>Content-Type : application/x-www-form-urlencoded</li>
</ul>
As x-www-form-urlencoded data we have 3 keys:
<ul><li>title</li>
<li>text</li></ul></p>

<li> <b>POST</b> /API/createCommentInThread </li><p>Se crea un commentario asociado a un post. 
As headers we have:
<ul><li>api-key : "Api key provided in the profile"</li>
<li>Content-Type : application/x-www-form-urlencoded</li>
</ul>
As x-www-form-urlencoded data we have 3 keys:
<ul><li>title</li>
<li>text</li></ul></p>

<li> <b></b> /API </li>
<p></p>
<li> <b></b> /API </li>
<p></p>
<li> <b></b> /API </li>
<p></p>
<li> <b></b> /API </li>
<p></p>
<li> <b></b> /API </li>
<p></p>
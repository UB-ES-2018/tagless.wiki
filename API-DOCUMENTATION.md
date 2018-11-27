Todas las rutas llevaran el prefijo <b>/API</b>.

En el perfil de usuario podréis encontrar la API que se otorga al registrarse. 

Entonces, tenemos en la carpeta API dentro de API-file.js todas las funciones que podran ser usadas:
<p><b>USAR API-KEY EN TODAS LAS REQUEST</b></p>
<li> <b>GET</b> /API/user/username/:user </li>
<p>Devuelve toda la informacion del usuario buscado por nombre de usuario :user   </p>

<li> <b>GET</b> /API/user/id/:user </li>
<p>Devuelve toda la informacion del usuario buscado por su identificador :id </p>

<li> <b>GET </b> /API/user/id/:user/activity </li>
<p>Devuelve los threads donde el usuario ha comentado recientemente y ha tenido actividad</p>

<li> <b>GET</b> /API/threads </li>
<p>Devuelve todos los threads independientemente del user logueado</p>

<li> <b>GET</b> /API/user/username/:username/threads </li>
<p>Devuelve todos los threads del usuario :user que se pasa en la url.</p>

<li> <b>GET</b> /API/thread/:id </li>
<p>Devuelve el thread asociado a la id que se pasa</p>

<li> <b>GET</b> /API/thread/:id/likes </li>
<p>Devuelve el thread asociado a la id que se pasa en la url</p>

<li> <b>GET</b> /API/thread/:id/comments </li>
<p>Se devuelven todos los comentarios associados a un thread</p>

<li> <b>GET</b> /API/thread/:id/comments/:comment </li>
<p>Devuelve toda la informacion de un comment dentro de un thread</p>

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

<li> <b>POST</b> /API/updateProfile </li>
<p>Se actualiza la informacion del perfil de un usuario
As headers we have:
<ul><li>api-key : "Api key provided in the profile"</li>
<li>Content-Type : application/x-www-form-urlencoded</li>
</ul>
As x-www-form-urlencoded data we have 3 keys:
<ul><li>description</li>
<li>picturelink</li>
<li>privacity</li></ul></p>




<li> <b></b> /API </li>
<p></p>
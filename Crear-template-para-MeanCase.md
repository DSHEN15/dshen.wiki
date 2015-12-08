## **Manual para el desarrollo de un template**
### **Introducción:**
MeanCase FullStack como se menciona en su documentación ofrece la posibilidad de cambiar nuestro diseños de manera súper fácil pero siempre y cuando cumplan con determinados para metros que vamos a detallar a continuación.

### **Aspectos a tomar en cuenta:**
MeanCaseFullStac ya incluye una propia hoja de estilos “boostrap.css” que no la podemos alterar ya que de esto depende el correcto funcionamiento y su ubicación es (MeanCaseSuperHeroic-master\public\bower_components\bootstrap\dist\css/ boostrap.css) desde la raíz del proyecto.

Para poder utilizarlo es necesario que sea convertido en un archivo.zip para después agregarlo al proyecto ya que est5e ya viene con 9 por defecto.

Se puede elaborar el template y después realizar una copia del mismo para poder utilizarlo en caso de que al momento de colocar lo necesario de MeanCase FullStack se estropee y no funcione correctamente. 

### **Desarrollo**

Empecemos por definir la estructura organizacional a nivel de carpetas claro que esto varía de acuerdo al template que se esté desarrollando o modificando pero la estructura básica debería ser la siguiente:

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645608/e9e8f0a8-9d23-11e5-9c3c-99b5fd893c5d.png)

Adicional a esto yo podría tener mis estilos exclusivos del tema, una carpeta para animaciones, otra para imágenes etc.
Para no el ejemplo yo utilizare un template ya diseñado pero iremos definiendo la estructura general del mismo.

### **Estructura del template:**
Básicamente el Template debe estar dividido en tres partes
* 	El head
* 	Content 
* 	Footer

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645699/b992ed18-9d24-11e5-8081-326acdd41737.png)

Una  vez diseñado el template y ver que cumple con lo esperado es necesario que empecemos a estructurarlo para MeanCaseFullStac.
	* Cambiar la extensión del archivo .html a .ejs

### **Especificaciones para el head**
En el head colocamos todas las referencias del proyecto a los diferentes archivos que se necesitan para el funcionamiento del template.
![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645819/b8ca551e-9d25-11e5-8ca1-27da80d5decc.png)

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645822/c18aa488-9d25-11e5-80d9-b02af6279e91.png)

### **Especificaciones para el body**
El body o cuerpo del template comprende toda la pate de lo que es menús que pueden ir a la parte derecha izquierda, superior despendiendo del diseño; el content o contenido donde se mostrara todo lo relacionado a la aplicación y por último el footer o pie de página que en este caso es de uso exclusivo para roles administrativos ya que ahí se encuentra el cambio de template donde se puede seleccionar los existentes o subir uno nuevo y adicional a esto el crud generator.

Lo antes mencionado del footer el (crud generator) no es exclusivo del mismo ya que también podríamos manejarnos en un menú en la parte derecha, superior o izquierda del template.
 
Para la parte del contenido es necesario que incluyamos lo siguiente en un div y después todo lo demás que el diseño del template lo permite.

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645825/c6baf3a4-9d25-11e5-9b7b-ef026556fd7c.png)

`<div id="wrapper" ng-show="route" ng-controller="bootstrapController">`

Después de copiar el div tal como el ejemplo de arriba podemos seguir con el contenido como el menú ejm:

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645829/c9a2709c-9d25-11e5-91dd-911f3027240b.png)

Es necesario colocar el siguiente código exclusivamente donde va el contenido de la página e decir fuera del menú.

`<section ng-show="route" class="container-fluid">`
	`<ng-view></ng-view>`
`</section>`

Quedaría de la siguiente manera:

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645832/cd802d80-9d25-11e5-9a0d-a52cafdd98ae.png)

Ahora es necesario incluir el código para el login el cual debe estar fuera del `<div id="wrapper" ng-show="route" ng-controller="bootstrapController">` que es el siguiente:

`<section ng-show="!route">`
	`<ng-view></ng-view>`
`</section>`

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645835/d015401c-9d25-11e5-98fb-ce3246cee0aa.png)

Una vez definido todo podemos  colocar el pie de página o footer que es el siguiente

`<footer id="footer" ng-show="route" ng-if="user.rol == 5">`
	`<div class="container-fluid">`
		`<ul class="nav nav-pills">`
			`<li role="presentation"><a href="#"><img class="logoMean" src="../../../setup/public/imgs/meanlogowhite.png" alt="MEANCASE"></a></li>`

			`<li class="dropup" role="presentation">`
				`<a class="btn dropdown-toggle" type="button" id="dropdownMenu2" data-toggle="dropdown"`
				   `aria-haspopup="true" aria-expanded="false">`
					`<i class="fa fa-paint-brush"></i> Templates`
					`<span class="caret"></span>`
				`</a>`
				`<ul class="dropdown-menu" aria-labelledby="dropdownMenu2">`
					`<li><a href="#/uploadTemplates">Upload Template</a></li>`
					`<li><a href="#/selectTemplates">Change Template</a></li>`
				`</ul>`
			`</li>`
			`<li role="presentation"><a href="#/crud"><i class="fa fa-archive"></i> Crud Generator</a></li>`

		`</ul>`
	`</div>`
`</footer>`

Así es como debería verse el footer o simplemente lo colocamos en el menú pero siempre recordando el código `ng-if="user.rol == 5"` para que solo ,lo vea el administrador en la etiqueta li del menú.

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645836/d316e360-9d25-11e5-86f5-a67796d5b84e.png)

Ya elaborado el menú y después de tener la estructura completa del template es necesario que vayamos colocando los datos, etiquetas o codigos necesarios para su funcionamiento y para ello utilizamos lo siguiente.

### **Logout**
Permite cerrar sesión del sistema
`<li><a href="" ng-click='logout()'>Log Out</a></li>`
Donde básicamente `ng-click='logout()'` significa que cierre sesión mediante código de angularjs

### **Menú**
Muestra los diferentes crud elaborados y es necesario que se lo coloque en un menú desplegable.

![estructura-carpetas](https://cloud.githubusercontent.com/assets/15847327/11645839/d8282814-9d25-11e5-92f0-ddbce151d12f.png)

`<li class="dropdown">`
`<a href="" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false">Menu <span class="caret"></span></a>`
`<ul class="dropdown-menu">`
`<li ng-repeat="menu in menus"><a href="#/{{menu.name}}">{{menu.name}}</a></li>`
`</ul>`
`</li>`

Es necesario que la etiqueta li como lo muestra anteriormente se copie de la misma manera `<li ng-repeat="menu in menus"><a href="#/{{menu.name}}">{{menu.name}}</a></li>`

### **User List**
La lista de usuarios la debemops ubicar de la siguiente manera en la etiqueta li
`<li><a  href="#/userList">User List</a></li>`

### **Access Test**
Es necesario para mostrar cómo funciona la parte de acceso a menus que en este caso se realiza mediante coaigo angularjs `(ng-if="user.rol >2")`

`<li class="active" ng-if="user.rol >2"><a href=""> Access Test<span class="sr-only">(current)</span></a></li>`

### **Aspectos a tomar en cuenta:**
1. Antes de generar el archivo .zip para subirlo al MeanCase FulklStack es necesario que el nombre de la carpeta tenga un nombre en minúsculas y no se manejen espacios en el nombre Ejm: admin-blue

2. Es necesario que las referencias a las diferentes carpetas creadas para estilos propios del templete sean cambiadas porque porque al tener una carpeta contendora va a buscar con esa carpeta la ruta y no la tenemos ya que estábamos trabajando dentro del directorio raíz. Ejm:

Antes: `<link rel="stylesheet" href="css/styles.css">`

Corrección: `<link rel="stylesheet" href="admin-blue/css/styles.css">`

3. Para subirlo nos dirigimos hacia templates upload y seleccionamos el template en formato .zip y listo está cargado nuestro template si todo lo hicimos bien debería mostrarnos tal como el html del inicio.

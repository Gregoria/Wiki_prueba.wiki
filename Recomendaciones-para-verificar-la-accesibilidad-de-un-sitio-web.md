Las herramientas que nos ayudarán a revisar la accesibilidad de un sitio web son:
* NVDA
* Firebug (complemento de Firefox 36.0, no compatible con Firefox Quantum).

# Imágenes
1. Todas aquellas imágenes que transmitan contenido tienen que llevar dentro de su atributo `alt` un texto descriptivo adecuado. 
Por ejemplo:


``` html
<img alt="" src="/..."> 
```

2. Cuando se tienen imágenes que no nos transmiten información o cuentan con un contenido ya o bien simplemente su función solo es decorativa, debemos tener en cuenta que el atributo `alt` debe dejarse vacío, ya que de esta manera el lector de pantalla podrá ignorarlas.
Por ejemplo:
![Iphone](https://cdn57.androidauthority.net/wp-content/uploads/2016/09/Apple-iPhone-7-1340x754.jpg)
``` html
<img alt="" src="/..."> 
```
**Nota:** si las imágenes se utilizan como fondos, lo ideal seria que estas estuvieran dentro de una hoja de estilos

3. Cuando en la página se tienen imágenes enlazadas o bien enlaces, se deben revisar que cumplan con los siguientes puntos:
* Los enlaces no llevan el atributo title.
* Si el enlace es una imagen es necesario que en el atributo `alt` exista un texto descriptivo.
Por ejemplo:
![Facebook](https://www.dfs.com/medias/Card-1x1-Facebook-smallr15.png?context=bWFzdGVyfGltYWdlc3w1MDI5fGltYWdlL3BuZ3xpbWFnZXMvaDM0L2hmMi84OTE1OTk4NjM4MTEwLnBuZ3xkY2E1MGEyYjViNDYxNTk4YzdlOTg4OWViYTQ4OGI0MzJiNjhkODRiMzcxZDE2OTdmZjExODNhNjZmZmEzOGIy)
``` html
<a href="#">
 <img alt="Facebook de QuantumIT" src="/..."> 
</a>
```

4. Si en el sitio web existen imágenes complejas es necesario que se ofrezca su descripción detallada referenciada mediante un enlace a otra página.
Por ejemplo:
![Proceso](https://image.freepik.com/free-vector/infographic-template-with-hand-drawn-style_23-2147698024.jpg)


# Formularios
1.Los formularios deben estar agrupados con las etiquetas `<fieldset>` y `<legend>`, las cuales permiten informar a las tecnologías de asistencia el como están organizados los campos del formulario. 
La etiqueta `<legend>` permite agregar un título adecuado al formulario.

2.En accesibilidad se requiere avisar que campos son requeridos con la anotación **“Los campos con * son requeridos”**, la cual debe estar al principio del formulario y debe recibir el foco, esto lo podemos hacer haciendo uso del atributo `tabindex=”0”` y `role=”option”`.
Por otro lado, si se tiene algún aviso o instrucción adicional a esto, también es indispensable que se le avise al usuario al principio del formulario.

4.Las entradas de datos deben venir complementadas por la etiqueta `<label>` la cual debe contener el atributo `for` para ser relacionado con el atributo `id` del `<input>` respectivamente.

5.En accesibilidad no se recomienda el uso de abreviaturas, ya que el usuario podría no conocer su significado, para ello podemos agregar el texto completo o bien hacer uso de la etiqueta `<abbr>` para agregar lo que significa.
 
6.Cuando se manejan contenidos para verificar que el usuario no es un robot (CAPTCHA), se requiere que se emple el reCAPTCHA de Google.
 
**Nota:** El captcha de Google es el más accesible. 

7.En el caso de las validaciones, cuando no se llene algún campo de tipo obligatorio, aunque no esta definido visualmente, es necesario hacérselo saber al usuario, además de que el cursor debe posicionarse en el campo y proporcionarles sugerencias de como llenarlo, por ejemplo: **“Ingrese su nombre, por ejemplo: Raúl”**.

**Nota:** Se puede consultar un ejemplo de validaciones en: 
[Ejemplo de validaciones](http://presentations.cita.illinois.edu/2014-12-iaap/examples/pizza-example-3.html#id-address)


# Tablas

# Frames


# Análisis de sintaxis
Para este punto se requiere evaluar las páginas del sitio en el [Validador de la W3C](https://validator.w3.org/)

**Nota:** En general, debe mantenerse el menor número de errores posibles, ya que entre más errores tenga la página, más difícil será para una tecnología de asistencia interpretar su contenido.


# Contraste de colores
Para este requerimiento nos ayudamos de las siguientes herramientas: 
* [Colour Contrast Analyser](https://developer.paciellogroup.com/resources/contrastanalyser/) 
  (herramienta que se instala en el equipo de cómputo).

* [WCAG Contrast checker](https://addons.mozilla.org/es/firefox/addon/wcag-contrast-checker/)
  (complemento de Firefox, no es complatible con Firefox Quantum, solo para versión 36.0).


# 1. ¿Por qué usamos Route Guards? responde que es, para que sirve, cuando las utilizaremos, riesgos de usarla y no usarla

Route Guards  - es una técnica que nos permite proteger rutas en el programa. Sirve para que solo los usuarios autorizados puedan utilizar estas rutas y que no existieran para otros usuarios no autorizados.

### Riesgos de no usarlas

Si no usamos esta técnica en una aplicación la que tiene partes que contienen alguna información confidencial podemos tener problemas,como por ejemplo si no está protegida la página con información personal de los clientes será  incumplimiento de la ley de protección de datos, o en caso de que contiene algunos datos estadísticos o económicos etc. de la empresa, esa información puede ser robada y usada por competidores, o por otras personas con malas intenciones..lo que puede también suponer pérdida de dinero y clientes. También si hay algunas rutas en las que se puede crear contenido para la página puede ser que las personas no autorizadas puedan crear posts o blogs  o cambiar contenido en la aplicación. Así que el comportamiento del programa puede ser inesperado y cambiado por otras personas.

### Riesgo de usarlas

Se complica un poco el código y hay que saber implementar esta técnica correctamente para que haga su función. Tambien implementación Route Guards puede añadir una carga adicional al productividad de la aplicación

### Ejemplo de uso de técnica Route Guards en un componente App en React

```

import React, { Component } from 'react';
import { BrowserRouter as Router, Switch, Route } from 'react-router-dom';


export default class App extends Component {
  constructor(props) {
    super(props);


    this.state = {
      usuario: "ADMIN"
    };
  }


  paginasAutorizadas() {
    return [
      <Route path="/gestion" component={Gestion} />,
      <Route path="/estadistica" component={Estadistica} />,
      <Route path="/ajustes" component={Ajustes} />
    ];
  }


  render() {
    return (
      <div>
        <Router>
          <Switch>
            {this.state.usuario === "ADMIN" ? (this.paginasAutorizadas()) : null}
          </Switch>
        </Router>
      </div>
    );
  }
}
```

En este ejemplo se muestran unos elementos del componente que enseñan el flujo de la técnica de **Route Guards**. 
Aquí tenemos un componente `App`, en el que están importadas los componentes React y Component de la biblioteca `react` para un correcto funcionamiento del componente de clase, y también los componentes `Browser Router`, `Switch` y `Route `de la biblioteca `“react-router-dom”` para poder crear rutas en este proyecto. 

Como ejemplo tenemos un estado principal `“usuario”` con valor `“ADMIN”`. La lógica de este componente será mostrar algunas rutas solo para usuario con funciones de `Admin` y ocultar y protegerlas de otros usuarios que no sean administradores.

Para esto la función `render()` devuelve un operador ternario en el que hay una condición: si el usuario es `admin.` Si esta condición es verdadera se inicia la función `paginasAutorizadas()` si es falsa no se van a mostrar rutas protegidas. 

La función `paginasAutorizadas()` devuelve una lista de todas rutas, las que queremos proteger. En este caso, las rutas de gestión, estadística y ajustes serán visibles solo para los usuarios administradores.

# 2. ¿Qué es una solicitud `POST`? responde que es, para que sirve, cuando las utilizaremos, riesgos de usarla y no usarla

Una solicitud `POST` – es una solicitud de API la que hacemos para enviar datos al servidor.

### Para qué sirve

Una solicitud post sirve para enviar datos a un servidor en cual los datos pueden ser guardados o reutilizados. Por ejemplo, cuando creamos una nueva cuenta de usuario en redes sociales, al registrar escribimos correo electrónico y contraseña. Estos datos se quedan guardados en base de datos de la red social y la próxima vez, cuando queremos iniciar sesión solo escribimos estos datos en las casillas, el sistema entiende quiénes somos y nos deja entrar al perfil.

### Cuando las utilizaremos

Cuando necesitamos crear una nueva publicación de blog, registrar un nuevo usuario, datos de formulario o realizamos alguna compra en internet e introducimos datos personales para realizar la compra. Osea usamos solicitud POST cuando necesitamos enviar datos al servidor.

### Riesgos de usarla y no usarla

* Riesgos de usar una solicitud `POST`  consiste en qué datos enviados pueden ser robados, si no se utiliza conexión segura, por ejemplo  HTTPS. También si hay gran cantidad de solicitudes al mismo tiempo esto puedes sobrecargar el servidor, especialmente cuando las solicitudes contienen grandes cantidades de datos.

* El riesgo de no usar solicitud `POST` consiste en usar `GET` en vez de `POST`. Esto provoca  bastante problemas, como por ejemplo cuando enviamos información personal o contraseñas finalmente  estos datos se van a mostrar en la URL. Si utilizamos `GET` para operaciones que  crean o modifican datos en el servidor, puede provocar errores y mal funcionamiento de aplicación.

### Ejemplo de solicitud `POST` usando `Axios`

```
import React, { Component } from 'react';
import axios from 'axios';


export default class Formulario extends Component {
  constructor() {
    super();


    this.state = {
      nombre: "",
      apellido: "",
      textoAviso: ""
    };


    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }


  handleChange(event) {
    this.setState({
      [event.target.name]: event.target.value
    });
  }


  handleSubmit(event) {
    axios.post('https://api....enlace para conectarse a API',
      {
        data: {
          nombre: this.state.nombre,
          apellido: this.state.apellido
        }
      },
      { withCredentials: true }
    ) 
    .then(response => {
      this.setState({
        textoAviso: "Los datos se han guardado correctamente"
      })
    }).catch(error => {
      this.setState({
        textoAviso: "Se produjo un error"
      })
    })
    
    event.preventDefault();
  }


  render() {
    return (
      <div>
        <form onSubmit={this.handleSubmit}>
          <input type="text" 
            name="nobmre" 
            placeholder="Nombre"
            value={this.state.nombre}
            onChange={this.handleChange}/>


          <input type="text"
            name="apellido" 
            placeholder="Apellido"
            value={this.state.apellido}
            onChange={this.handleChange} />
        </form>


        <button type='submit'>Guardar</button>
      </div>
    );
  }
}
```

Aquí tenemos un componente de clase llamado `Formulario` y también importada biblioteca Axios para hacer la solicitud `POST.` En constructor tenemos los estados principales de nombre, `apellido`  y `textoAviso`, que son las cadenas vacías. 

Este componente en `render()` tiene un formulario con dos inputs para rellenar con nombre y apellido del usuario. Cuándo el usuario termina e intentará guardar los datos en este momento se inicia la función `handleSubmit()` en la que se hace la solicitud `POST`. 

La estructura básica es: Empieza por `axios.post()`. Entre paréntesis tiene 3 argumentos. Primero es enlace para conectarse con API, segundo argumento - un objeto, que contiene los datos que queremos enviar, y tercer argumento - `{ withCredentials: true }`, que envía cookies, para comprobar si el usuario está autorizado. 
Continúa con `.then()` en el que podemos añadir alguna acción que va a pasar en la página cuando los datos se enviarán correctamente. En este caso simplemente actualizamos estado de textoAviso para mostrar un mensaje de aceptación al usuario. 

Y en caso de que la solicitud falle, con `.catch()` mostrará un mensaje de error para el usuario. Tenemos también `event.preventDefault()`; para prevenir el comportamiento por defecto, para que la página no se recargue de nuevo en el momento de envío.


# 3. ¿Cuáles son algunas cosas que puede hacer para prepararse para las entrevistas de trabajo? 

Para prepararse correctamente para una entrevista de trabajo para un puesto Full Stack Developer, es importante tener conocimientos técnicos, habilidades prácticas y saber expresarse bien en Inglés.

El entendimiento de fundamentos de programación es muy importante, porque desde esa base principal se puede ir desarrollando como programador obteniendo experiencia. Habilidades de hacer diagramas UML, eso ayuda mucho con planificación el trabajo en desarrollo. Saber  trabajar con bases de datos, API, autenticación para poder crear aplicaciones seguras. Es importante tener conocimientos de diseño de UI/UX, esto nos permitirá crear aplicaciones que no solo funcionen bien, sino que también sean estéticamente atractivas y fáciles de usar.

Tener portfolio con proyectos  es una clave para poder demostrar las habilidades. Tenemos que asegurar que nuestros proyectos están bien documentados, son fáciles de entender  y muestran la experiencia técnica  y creatividad. En el caso de no tener portfolio, los proyectos los podemos demostrar en el perfil de GitHub.

Antes de tener la entrevista es recomendable investigar un poco de la empresa enterar de productos y tecnologías que utilizan. Mejorar habilidades de comunicación es imprescindible para poder explicar  de manera clara y efectiva las ideas que tenemos.


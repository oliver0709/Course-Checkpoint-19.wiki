# Course Checkpoint 19

## 1. ¿Qué es Heroku?

Heroku es una plataforma en la nube (PaaS - _Platform as a Service_) que permite a los desarrolladores construir, ejecutar, y operar aplicaciones completamente en la nube. Inicialmente fue desarrollada para soportar aplicaciones en lenguaje Ruby pero posteriormente ha extendido su soporte a numerosos lenguajes y aplicaciones que ofrecen una mayor flexibilidad y agilidad a la hora de construir aplicaciones.

Lo que lo hace destacar es su facilidad para desplegar aplicaciones sin necesidad de preocuparse demasiado por la infraestructura. En ese sentido, al ser una PaaS versátil, la complejidad subyacente como la respuesta a fallos, monitorización de vulnerabilidades de seguridad, planificación de ampliaciones y ampliaciones reales están gestionados por la propia plataforma. Heroku soporta múltiples lenguajes de programación como Node.js, Ruby, Python, Java, PHP, Go, entre otros.

### Cómo funciona Heroku

![Heroku Func](https://techcrunch.com/wp-content/uploads/2013/04/heroku_europe_topology.png)

En primera instancia, el proceso tiene aspectos importantes (desde que escribimos el código de nuestra aplicación hasta que podemos acceder a la misma a traves de una URL) que señalaremos a continuación:

1. **Preparación del Código**

- Desarrollo: Escribimos y preparamos la aplicación en nuestro entorno local.
- Repositorio Git: Hay que asegurarnos de que el código esté en un repositorio Git, ya que Heroku utiliza Git para el despliegue.

2. **Despliegue a Heroku**

- Crear una Aplicación en Heroku: Hay que utilizar el comando `heroku create` para crear una nueva aplicación en Heroku.

- Push a Heroku: Para subir nuestro código a Heroku utilizamos Git con el comando `git push heroku main` (o la rama que estemos utilizando).

3. **Construcción de la Aplicación**

- Buildpacks: Heroku utiliza buildpacks para compilar nuestro código y preparar el entorno de ejecución. Los buildpacks son scripts que automatizan la configuración del entorno necesario para nuestra aplicación. En ese sentido, son los encargados de transformar el código desplegado sobre una aplicación en un _Slug_, para que posteriormente puedan ser ejecutados sobre un dyno.

  > Los _Slugs_ son copias comprimidas y optimizadas de una aplicación y que pueden ser utilizadas para desplegarse sobre otras aplicaciones o para recuperar versiones pasadas de una aplicación.
  
- Dependencias: Heroku instala todas las dependencias especificadas en nuestro archivo de configuración (por ejemplo, `package.json` para Node.js, `Gemfile` para Ruby).

4. **Ejecución en Dynos**

   Una vez que la aplicación está construida, se despliega en contenedores virtualizados llamados dynos. Los dynos son gestionados por la plataforma en la nube de Heroku, que se ejecuta en la infraestructura de Amazon EC2.

   > Los Dynos están diseñados para ejecutar código basado en user-specified command. Son los encargados de soportar la ejecución de las distintas aplicaciones que están desplegadas sobre Heroku Platform.

   Los dynos pueden ser de tres tipos:

  - Web: Se encarga de ejecutar aplicaciones web
  - Worker: Puede encargarse de ejecutar cualquier tipo de proceso que no sea web.
  - One-off: Suelen ser procesos de poca duración o temporales, que pueden funcionar de forma independiente a otros dynos que se encarguen de la ejecución global de la aplicación.
    
    Podemos destacar las siguientes características de los dynos:

- Escalabilidad: La cantidad de Dynos asignados a una aplicación puede ser modificada en cualquier momento a través de la interfaz de comandos en línea de Heroku (Heroku CLI) o a través del dashboard de la aplicación.
- Tamaño de los dynos: Heroku ofrece distintos tipos de dynos con diferentes capacidades de procesamiento y memoria.
- Distribución y aislamiento: Al encontrarse aislados, si se produjera un error en la infraestructura de uno de ellos no afectaría ni a otros dynos ni a la aplicación.
  
5. **Configuración y Variables de Entorno**

- Variables de Entorno: Hay que configurar las variables de entorno necesarias para nuestra aplicación utilizando el comando `heroku config:set`.

- Add-ons: Son componentes adicionales de Heroku que dan soporte a la aplicación en funcionalidades como almacenamiento de datos, monitorización, análisis, procesamiento de datos, registro de logs, control de errores y excepciones, testing y muchas más.

6. **Ruteo del Tráfico**

- Router HTTP de Heroku: El tráfico de los usuarios finales se enruta a los dynos a través del router HTTP de Heroku. Este router distribuye las solicitudes entrantes a los dynos disponibles.

- Dominio: Heroku proporciona un dominio por defecto para nuestra aplicación, pero también se puede configurar un dominio personalizado.

7. **Monitoreo y Logs**

- Logs: Heroku proporciona acceso a los logs de nuestra aplicación para monitorear su rendimiento y solucionar problemas.
- Herramientas de Monitoreo: Se puede utilizar add-ons de monitoreo para obtener métricas detalladas sobre el rendimiento de nuestra aplicación.

8. **Acceso de los Usuarios Finales**

- Acceso Web: Los usuarios finales acceden a nuestra aplicación a través de Internet utilizando el dominio proporcionado por Heroku o nuestro dominio personalizado.

- Escalabilidad Automática: Heroku puede ajustar automáticamente los recursos asignados a nuestra aplicación en función del tráfico y la demanda.

 A continuación, podemos apreciar una síntesis del proceso en la siguiente imagen:

![Heroku](https://ifgeekthen.nttdata.com/cms/delivery/media/MCJBCZZE2LKNCGTFEPOX4LPX6BKY)

### Beneficios de Heroku:

1. **Fácil despliegue**: Se puede desplegar aplicaciones rápidamente utilizando Git.
2. **Escalabilidad**: Las aplicaciones pueden escalar fácilmente con la cantidad de tráfico mediante la adición de dynos.
3. **Soporte multi-lenguaje**: Heroku soporta muchos lenguajes de programación populares.
4. **Add-ons**: Hay muchos complementos y servicios que se puede integrar fácilmente como bases de datos, caché, herramientas de monitorización, etc.
5. **Gestiona la infraestructura**: Heroku se encarga de la infraestructura (servidores, redes), permitiendo a los desarrolladores centrarse solo en la aplicación.

### Desventajas de Heroku:

1. **Coste**: Desde el 28 de noviembre de 2022, Heroku ya no ofrece a sus usuarios un nivel gratuito ni Dynos gratuitos. Por tanto, si consideramos sus planes de pago, hay que tener en cuenta que a medida que escalemos y necesitemos más recursos, el coste puede ser elevado comparado con otras soluciones.
   
2. **Control limitado sobre la infraestructura**: Como Heroku es una plataforma PaaS, no tenemos control directo sobre la infraestructura (servidores, configuración personalizada).

3. **Rendimiento**: Las aplicaciones con alto tráfico pueden experimentar cuellos de botella de rendimiento debido a limitaciones de recursos.
   
4. **Bloqueo del proveedor**: Migrar lejos de Heroku puede ser complejo, lo que potencialmente conduce al bloqueo del proveedor.
   
5. **Opciones de bases de datos limitadas**: Aunque ofrece varios complementos de bases de datos, la personalización avanzada de bases de datos puede ser limitada en comparación con las soluciones alojadas de forma autónoma.


### Otras alternativas a Heroku

La siguiente tabla nos permite apreciar las ventajas y desventajas concernientes a las distintas alternativas existentes actualmente que podemos usar en lugar de Heroku:

| **Plataforma**               | **Descripción**                                                                 | **Ventajas**                                                                                                                                      | **Desventajas**                                                                                                                                    |
|------------------------------|---------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **AWS Elastic Beanstalk**     | Plataforma de AWS para desplegar aplicaciones web y servicios.                   | - Flexibilidad en configuración.<br>- Soporte para muchas tecnologías.<br>- Amplia integración con servicios de AWS.                                | - Curva de aprendizaje pronunciada.<br>- Necesitas gestionar más detalles de la infraestructura que con Heroku.                                      |
| **DigitalOcean App Platform** | PaaS de DigitalOcean para desplegar y escalar aplicaciones.                      | - Interfaz amigable.<br>- Precios más competitivos.<br>- Configuración simple para despliegue de apps.                                               | - Menos "add-ons" comparado con Heroku.<br>- Soporte limitado para algunos lenguajes.                                                              |
| **Google App Engine**         | Plataforma PaaS de Google para desplegar aplicaciones y servicios.               | - Excelente escalabilidad automática.<br>- Integración con los servicios de Google Cloud.<br>- Buen rendimiento.                                     | - Puede ser más complejo de usar que Heroku.<br>- Precios variables dependiendo del uso.                                                            |
| **Microsoft Azure App Service**| Plataforma de Microsoft para aplicaciones web, móviles y API en la nube.        | - Alta integración con el ecosistema de Microsoft.<br>- Amplia gama de lenguajes soportados.<br>- Soporte empresarial.                               | - Puede ser más caro que otras plataformas dependiendo del uso.<br>- Curva de aprendizaje más alta.                                                 |
| **Vercel**                    | Plataforma enfocada en el despliegue de aplicaciones frontend (React, Next.js).  | - Fácil configuración para proyectos de frontend (React, Next.js).<br>- Enfoque en rendimiento.<br>- Despliegues rápidos con CI/CD integrado.        | - No es ideal para proyectos backend complejos.<br>- Limitaciones en características fuera de proyectos de frontend.                                |
| **Netlify**                   | Plataforma para aplicaciones JAMstack (JavaScript, APIs y HTML estático).        | - Fácil configuración para proyectos frontend y JAMstack.<br>- Gran integración con Git.<br>- Despliegues automáticos.                               | - No está diseñado para aplicaciones backend complejas.<br>- Las integraciones backend son limitadas.                                               |
| **Railway**                   | PaaS emergente para el despliegue de aplicaciones.                               | - Muy fácil de usar.<br>- Buena gestión automática de bases de datos.<br>- Precios competitivos.<br>- Rápido para prototipos y MVPs.                 | - Pocas opciones avanzadas de personalización.<br>- No tiene la misma cantidad de integraciones o características como AWS o Google Cloud.          |
| **Fly.io**                    | Plataforma emergente para desplegar microservicios y aplicaciones distribuidas.  | - Optimizado para latencia baja.<br>- Despliegue en múltiples regiones.<br>- Buenos precios.<br>- Buena integración con Docker y microservicios.     | - Ecosistema aún en crecimiento.<br>- Documentación limitada comparado con plataformas más grandes.                                                 |
| **Render**                    | Plataforma moderna de PaaS que simplifica el despliegue de aplicaciones.         | - Despliegue sencillo.<br>- Integración con bases de datos y servicios.<br>- Precios competitivos.<br>- Escalabilidad automática.                    | - Soporte limitado comparado con AWS o Azure.<br>- No tiene todas las características empresariales de plataformas más maduras como AWS o Google.    |
| **Clever Cloud**              | Plataforma europea para desplegar aplicaciones en la nube.                       | - Buen soporte técnico.<br>- Cumplimiento de normativas europeas de privacidad.<br>- Interfaz amigable para desarrolladores.                         | - Menos conocido, lo que significa menos recursos y soporte en comparación con plataformas más grandes.<br>- Menos "add-ons" disponibles.           |


En definitiva, aunque Heroku sigue siendo una opción sólida para desarrolladores que quieren enfocarse en la creación de aplicaciones sin preocuparse por la infraestructura subyacente, hemos visto que también hay muchas alternativas que ofrecen más control, mejores precios en ciertos casos, y escalabilidad más avanzada.



## 2. ¿Qué es Redux?

Redux es una biblioteca de JavaScript para la gestión del estado de aplicaciones. Se utiliza más comúnmente con React, pero puede emplearse en cualquier framework o entorno JavaScript. Está diseñado como un almacén predecible, centralizado, flexible y fácil de debuggear.

En lo que respecta a su funcionamiento, primero hay que comprender el esquema tradicional de manejo de estado en una aplicación web, el cual está basado en cookies. Estas cookies se envían junto con cada petición que se hace al servidor, por lo que es un buen recurso para comunicar y almacenar información del estado de una aplicación. Es a través del esquema de cookies que una aplicación puede recordar si ya visitamos previamente una página, si ya iniciamos sesión, si modificamos una configuración, etc. Es decir, almacena el estado.

Dado que en una aplicación con routing en el cliente, la página se recarga y actualiza localmente, las aplicaciones con routing en el cliente suelen utilizar mecanismos distintos para el almacén del estado.

Para hacer la idea del estado más tangible, imaginemos que tenemos una estructura JSON global, y que toda la información que deseamos comunicar en nuestra aplicación, se guarda en este JSON. Ahí guardaríamos si el usuario ya inició sesión, qué usuario es, si cargo una lista de recursos, si hizo una búsqueda, si uso algunos filtros, si uso dark mode o light mode, etc. Esta estructura se comparte entre todos los componentes de nuestra aplicación, y la llamamos el estado.

Redux es eso, un almacén centralizado de la información que va produciendo el usuario al interactuar con el sistema.

Para manejar la información de la aplicación, Redux propone un flujo que tienen que seguir los cambios sobre el estado, cuyo propósito es el de hacer estos cambios directos, predecibles, y que si algo falla, sea fácil identificar en dónde ocurrió este cambio o fallo.

En resumen, Redux se puede describir como un conjunto de dos cosas: Un almacén centralizado para el estado de la aplicación, y una arquitectura que define cómo fluye la información en la aplicación.


### Beneficios de Redux

1. **Centralización del estado**: El estado de la aplicación se almacena en un solo lugar (el "store"), facilitando el acceso a cualquier parte de la aplicación.

2. **Predecibilidad**: Redux sigue principios muy estrictos para actualizar el estado, lo que ayuda a mantener la lógica predecible y fácil de depurar.

3. **Debugging y herramientas de desarrollo**: Herramientas como Redux DevTools facilitan la visualización de cambios en el estado a lo largo del tiempo, permitiendo revisar cada acción que ha modificado el estado.

4. **Escalabilidad**: Cuando una aplicación crece, Redux puede manejar de manera eficiente estados complejos sin necesidad de pasar el estado por una cadena de props (como en el caso de React).

5. **Inmutabilidad**: Redux fomenta el uso de estados inmutables, lo que evita cambios accidentales y facilita el seguimiento de las actualizaciones.


Bajo esas premisas, el uso de Redux es adecuado en las siguientes situaciones:

- Aplicaciones complejas: Redux es útil en aplicaciones donde hay muchas interacciones entre diferentes partes de la UI o donde varios componentes necesitan compartir el mismo estado.

- Aplicaciones de gran escala: Si el estado de nuestra aplicación se vuelve difícil de gestionar y pasar datos entre muchos componentes en React, Redux nos ayudará a estructurar la aplicación.

- Interacciones con APIs: En aplicaciones que manejan múltiples solicitudes a APIs, Redux centraliza las respuestas y el estado de carga, lo que facilita el seguimiento del flujo de datos.

### Componentes básicos de Redux

La siguiente imagen muestra la relación entre los componentes básicos de Redux:

![Store en Redux](https://www.freecodecamp.org/news/content/images/2022/06/2.png)

1. **Acción** (Action): Es un objeto que describe un cambio en el estado de la aplicación. Tiene al menos una propiedad _type_ que indica el tipo de acción que se está realizando. Puede incluir datos adicionales necesarios para el cambio.

2. **Reducer**: Es una función que toma el estado actual y una acción, y devuelve un nuevo estado. Es una función pura, lo que significa que no debe modificar el estado original ni tener efectos secundarios.

3. **Store**: Es el objeto que contiene el estado de la aplicación. Es creado usando la función `createStore` de Redux y se encarga de gestionar el estado y permitir que los componentes se suscriban a los cambios.

A continuación, podemos ver un ejemplo básico del uso de Redux:

```js
// Define una acción
const increment = () => ({
  type: 'INCREMENT',
});

// Define un reductor (reducer)
const counter = (state = 0, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;
    default:
      return state;
  }
};

// Crea el store
const { createStore } = Redux;
const store = createStore(counter);

// Suscripción a cambios de estado
store.subscribe(() => console.log(store.getState()));

// Despacha acciones
store.dispatch(increment());  // Estado: 1
store.dispatch(increment());  // Estado: 2
```
En este ejemplo:

- Se define una **acción** que indica una intención de cambiar el estado.
- Un **reducer** maneja las actualizaciones del estado según la acción recibida.
- El **store** es donde se guarda y gestiona el estado.

En la siguiente imagen, podemos apreciar que el proceso de interacción en Redux sería asi:

![Store en Redux](https://www.freecodecamp.org/news/content/images/2022/06/4.png)

En ese contexto, los tres principios siguientes rigen el funcionamiento de Redux:

1. El estado global de una aplicación se almacena en un árbol de objetos dentro de un único almacén.
2. La única forma de cambiar el estado es emitir una acción, que es un objeto que describe lo que ha sucedido.
3. Para especificar cómo el árbol de estado es transformado por las acciones, escribimos _reducers_ puros


### Problemas comunes y riesgos

- **Sobrecarga en aplicaciones simples**: Redux añade complejidad y código extra. Si nuestra aplicación es pequeña o no necesita compartir mucho estado entre componentes, es posible que Redux sea innecesario y complique el desarrollo.

- **Curva de aprendizaje**: Aunque los conceptos son simples (acciones, reducers, store), la implementación en aplicaciones grandes puede resultar confusa, especialmente si se introducen conceptos como middleware (por ejemplo, Redux Thunk o Redux Saga).

- **Verbosidad**: Redux puede requerir mucho código boilerplate para cosas sencillas. Acciones, reducers, y la configuración del store pueden volverse repetitivas.

- **Dependencia excesiva**: A veces, los desarrolladores pueden depender demasiado de Redux para gestionar el estado, incluso cuando React con Context API sería suficiente.


En definitiva, Redux es útil para aplicaciones que requieren una gestión de estado global y centralizada, especialmente cuando el flujo de datos entre componentes se vuelve difícil de manejar. Sin embargo, para proyectos más pequeños o con menos interacciones entre estados compartidos, usar solo React sería mas conveniente y adecuado.


## 3.¿Qué es un HOC (Higher-Order Component)?

Un _Higher-Order Component_ (HOC) es una función que toma un componente como entrada y devuelve un nuevo componente con funcionalidades adicionales. Es una técnica de reutilización de lógica entre componentes, permitiendo extender la funcionalidad de los mismos sin modificar su estructura original.

Un HOC no altera el componente original, sino que lo envuelve con uno nuevo que añade características, como manejar la lógica del ciclo de vida, gestionar el estado, o aplicar side-effects.

La convención al importar un HOC es usar camelCase para el nombre de la función del HOC y PascalCase para el componente resultante. Tal y como se muestra a continuación:
```js
import withAuth from './withAuth';
import MyComponent from './MyComponent';

const MyComponentWithAuth = withAuth(MyComponent);
```

- Ejemplo básico de un HOC:
```js
const withExtraProps = (WrappedComponent) => {
  return (props) => {
    // Añadir lógica adicional o props extra
    const newProps = { extraProp: "Soy una prop adicional" };

    // Devolver el componente envuelto con las nuevas props
    return <WrappedComponent {...props} {...newProps} />;
  };
};

// Uso del HOC
const SimpleComponent = ({ extraProp }) => (
  <div>{extraProp}</div>
);

const EnhancedComponent = withExtraProps(SimpleComponent);
```
En este ejemplo:

- `withExtraProps` es el HOC que toma `SimpleComponent` como argumento y lo devuelve con una nueva prop (`extraProp`).

- `EnhancedComponent` es el componente mejorado que tiene acceso a las props adicionales.


### Beneficios de los HOCs

1. **Reutilización de lógica**: Permiten compartir lógica entre varios componentes sin duplicar código. Si varios componentes necesitan la misma funcionalidad (por ejemplo, lógica de autenticación o fetch de datos), se puede usar un HOC para encapsular esta lógica.

2. **Separación de preocupaciones**: Se puede mantener la lógica (fetch de datos, autenticación, etc.) separada de la presentación de los componentes, lo que hace el código más modular y fácil de mantener.

3. **Consistencia**: Al aplicar lógica repetitiva a través de HOCs, nos aseguramos de que cada componente comparta el mismo comportamiento de manera uniforme.
   
4. **Extensibilidad**: Se puede añadir funcionalidades a los componentes existentes sin alterar su código interno, haciendo las aplicaciones más fáciles de escalar.


En ese contexto, sería adecuado usar un HOC en las siguientes situaciones:

- Autenticación: Se puede usar un HOC para verificar si un usuario está autenticado antes de renderizar un componente. Si no está autenticado, se puede redirigir a una página de login.

 Aquí podemos ver un ejemplo de HOC para autenticación:
```js
const withAuth = (WrappedComponent) => {
  return (props) => {
    const isAuthenticated = /* lógica de autenticación */;
    if (!isAuthenticated) {
      return <p>No estás autorizado</p>;
    }
    return <WrappedComponent {...props} />;
  };
};

const ProtectedComponent = () => <div>Contenido protegido</div>;

const AuthProtectedComponent = withAuth(ProtectedComponent);
```

- Gestión de permisos: Se puede aplicar reglas de autorización a componentes específicos envolviéndolos con un HOC que controla el acceso.

- Fetch de datos: Si varios componentes necesitan obtener datos de una API, un HOC puede manejar la lógica de llamada a la API y pasar los resultados como props a los componentes.

### Problemas comunes y riesgos de los HOCs

1. **_Prop drilling_**: En un HOC, las props originales y las props nuevas suelen pasarse a los componentes envueltos mediante el spread operator (`...props`). Esto puede hacer que las props se propaguen excesivamente entre componentes anidados, lo que podría resultar en un manejo poco claro o confuso de las props.

2. **Composición compleja**: Si varios HOCs se componen en una sola jerarquía, puede volverse difícil rastrear qué HOC aplica qué lógica, lo que complica la depuración y mantenimiento del código. Esto se conoce como el "wrapper hell".

Ejemplo de composición complicada:

```js
const EnhancedComponent = withAuth(withLogging(withDataFetch(Component)));
```
3. **Rendimiento**: Si el HOC genera nuevos componentes en cada render, puede afectar el rendimiento de la aplicación debido a renders innecesarios, ya que se crean nuevas instancias de los componentes cada vez.

4. **Compatibilidad con hooks**: Desde la introducción de los React hooks, muchos desarrolladores prefieren usar hooks (useState, useEffect, etc.) en lugar de HOCs para manejar lógica reutilizable. Los hooks pueden proporcionar una forma más clara y concisa de compartir lógica entre componentes.


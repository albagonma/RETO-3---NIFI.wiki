#### ¿ Por qué es tan importante?

A día de hoy es la **plataforma más popular para alojar proyectos en la nube con un sistema de control de versiones**. Tanto es así que muchas empresas y marcas conocidas lo utilizan en su día a día para alojar el código de sus proyectos

#### Características principales de GitHub

- **Se basa en Git**: GitHub utiliza el sistema de control de versiones Git.

- **Se basa en repositorios**: Los archivos de los proyectos se almacenan en la nube en unos espacios llamados repositorios, a través de los cuales puedes llevar un seguimiento del historial de cambios de los mismos, invitar a otras personas a colaborar en ellos, etc.

- **Fomenta la colaboración**: GitHub es una plataforma colaborativa para desarrolladores que permite a varias personas trabajar a la vez sobre el mismo repositorio. Además, existe la posibilidad de que la comunidad pueda participar aportando soluciones a través de "pull request" a posibles problemas, proponiendo nuevas características o simplemente aportando "feedback".

- Permite crear fácilmente la **documentación** de tus proyectos a través de "wikis".

- **Seguimiento y reporte de errores**: GitHub cuenta con un sistema de seguimiento de errores o "issues" que sirve para reportar fallos o proponer nuevas funcionalidades.

![[Captura de pantalla 2025-02-26 a las 10.26.06.png]]

### Qué es un repositorio y cómo crearlo

Un repositorio es el **almacén virtual donde organizar los archivos de un proyecto**. En GitHub, los repositorios utilizan el sistema de control de versiones de Git por lo que es posible mantener un historial de cambios a lo largo del desarrollo. En un repositorio puedes almacenar diferentes tipos de archivos: archivos de código en diferentes lenguajes, imágenes, documentos, etc. En GitHub puedes colaborar con otros desarrolladores ya que puedes invitar a otros usuarios a participar en tu repositorio.  
Puedes **crear un repositorio** en GitHub de varias formas:  

- Desde el botón **"New"** del sidebar de la parte izquierda de la página principal.
![[Captura de pantalla 2025-02-26 a las 10.29.41.png]]
 ![[Captura de pantalla 2025-02-26 a las 10.30.14.png]]

Cada repositorio debe crear una serie de campos.

![[Captura de pantalla 2025-02-26 a las 10.33.31.png]]
Propietario: es el que lo crea pero tambien se puede asignar a otros usuarios
Nombre del repositorio: elegir nombre para el repositorio.
Descripción: opcional.
README: Carta de presentación del repositorio.
### Qué es una rama: creación y uso

Una rama o "branch" es una **línea paralela con la que trabajar en el desarrollo del código sin afectar a la rama principal**. Las ramas se utilizan para desarrollar **nuevas características o corregir errores sin que ello afecte al código original**. De esta manera, si en tu aplicación tienes pensado añadir una nueva funcionalidad, deberás crear una rama para desarrollarla. Una vez tengas el código de esta nueva funcionalidad terminado y testeado, tendrás que fusionar ("merge") dicha rama con la rama principal que, por normal general, en GitHub se llama "main".

![[Captura de pantalla 2025-02-26 a las 10.38.32.png]]

La captura anterior es un gráfico de ejemplo en el que, a partir de la rama principal "main", se ha creado una rama paralela llamada "dev". En esa rama "dev" se han hecho una serie de cambios y, finalmente, se ha vuelto a fusionar ("merge") con la rama "main". Si entras en un repositorio, puedes ver el número de ramas que tienes creadas en él y administrarlas.

![[Captura de pantalla 2025-02-26 a las 10.45.25.png]]

Como te decía, en todos los repositorios que crees en GitHub existirá por defecto la rama "main" como rama principal. Para crear más ramas en tu repositorio, pulsa en "1 branch" (en mi caso es así porque solo tengo una rama). En la siguiente pantalla verás todas las ramas que tengas creadas. Para crear una nueva, pulsa en el botón **"New branch"**.

![[Captura de pantalla 2025-02-26 a las 10.46.03.png]]

En la ventana emergente que se te abrirá, introduce un nombre para tu rama y selecciona cuál será su rama origen o "branch source". Finalmente, pulsa **"Create branch"** para crear la rama. Para elegir un nombre para tu rama, recuerda utilizar un nombre que describa el propósito que tiene dicha rama.

### Qué es un commit

Cuando modificas código en tu repositorio y tienes listos los cambios, tienes que confirmarlos haciendo un "commit". Dicho de otra manera, es la forma de **"guardar" los cambios** en el repositorio de GitHub. Un "commit" no tiene por qué ser únicamente la confirmación de los cambios en un único archivo o en una misma línea de código, sino que se refiere más bien a un **conjunto de cambios**. Cada "commit" que hagas es una **captura de tu código en un momento concreto del tiempo**, algo así como un **punto de guardado**. Gracias al uso de los "commit" podrás ir generando un historial de cambios estructurado y organizado.  
Al editar un archivo o archivos en GitHub tendrás que hacer "commit" pulsando el botón "Commit changes".

![[Captura de pantalla 2025-02-26 a las 10.47.32.png]]

![[Captura de pantalla 2025-02-26 a las 10.48.07.png]]

**Commit message**: Todos los "commit" que hagas llevarán un mensaje que debe describir para qué es el "commit". Normalmente se suelen utilizar un prefijo seguido de dos puntos y una pequeña frase que describa el propósito de los cambios realizados. Por ejemplo:  

- _add_ para añadir archivos (add: create style.css)
- _feat_ para añadir una nueva funcionalidad (feat: add search field in header)
- _fix_ para corregir errores (fix: bug in contact form)

**Extended description:** Si necesitas añadir comentarios adicionales para explicar en qué consiste el "commit", puedes escribirlos en este campo.  
**Elección de la rama en la que hacer el "commit":** Puedes hacerlo directamente en la rama "main" o crear una nueva rama para ello y hacer un "pull request" (petición para incorporar los cambios del "commit").  
Una vez tengas todo listo, pulsa en **"Commit changes"** (si has elegido hacerlo sobre la rama "main") o "Propose changes" (si has elegido crear una nueva rama).



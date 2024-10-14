# Entornos de virtualización para pruebas y desarrollo

Hoy en día, la virtualización de servidores nos da la facilidad de desplegar entornos de desarrollo, proporcionando gran parte de las tareas de Desarrollo Web y la sostenibilidad que se realizan en nuestros proyectos web.
Hay muchas formas para poder crear un entorno de desarrollo virtualizado entre ellas las más utilizadas son Vagrant y Docker.

## Vagrant

Es un software en el que podemos crear máquinas virtuales a través de una declaración escrita en código. Por medio de un script podemos hacer que se creen las máquinas virtuales, con unas especificaciones muy específicas. Ese script se puede compartir entre todos los integrantes de algún equipo de desarrollo. Incluso, el script se lo puede subir a un repositorio, por si alguien lo necesita cambiar o modificar.

## Docker

Docker es un software de virtualización a nivel de sistema operativo en el cual se realiza el despliegue de aplicaciones en contenedores, que son como máquinas virtuales. De un modo similar a Vagrant, aquí también se puede compartir la configuración de los contenedores donde se van a desplegar las aplicaciones, para que estas sean iguales entre todos los desarrolladores. Esta plataforma permite crear una aplicación y unificarla junto a sus dependencias y librerías en un contenedor. Este software, puede también, ejecutarse en otras máquinas. La ventaja de Docker se trata de la posibilidad de juntar todo el entorno de trabajo, para que así los desarrolladores puedan trabajar en su servidor local con la seguridad de que, al poner la aplicación en producción, se va a ejecutar con la misma configuración sobre la que se han hecho todas las pruebas. 
Otras claras ventajas son su ligereza, la portabilidad y su autosuficiencia, pues Docker realiza la gestión del contenedor y de las aplicaciones que contenga.

Entonces es un entorno de pruebas seguro ya que, gracias a sus ventajas, garantiza al desarrollador la ejecución de su aplicación en el entorno original, sin ninguna preocupación por su portabilidad.

García de Zúñiga, F. (2024, 17 de abril). Entornos de desarrollo basados en virtualización: Problemas, soluciones y ventajas. Arsys. https://www.arsys.es/blog/entornos-desarrollo-virtualizacion

Blanch, A. (2024, 5 de junio). ¿Qué es Docker y qué ventajas tiene trabajar con sus contenedores? Arsys. https://www.arsys.es/blog/docker-ventajas-contenedores


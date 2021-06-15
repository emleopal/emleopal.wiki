## Desarrollo de una estrategia de pruebas e implementación de la misma


Con los siguientes tipos de pruebas comprobaremos el correcto funcionamiento de la página. Para ello realizaremos pruebas funcionales, de regresión y de performance, que explicaremos con más detalle en los siguientes apartados.

### Estrategias

#### Pruebas Funcionales: 
También conocidas como pruebas de caja negra, en ellas comprobamos que las distintas funcionalidades del software cumplen con su función. Este tipo de pruebas comprueban desde el punto de vista del cliente, si hace lo que se le pide. En este apartado cabe destacar que la manera en la que se desarrolló el software no importa, solo el objetivo para el que fue diseñado.

#### Pruebas de Regresión:
Las pruebas de regresión son aquellas pruebas que tratan de encontrar cualquier anomalía en el funcionamiento esperado. Se centran en detectar bugs de diseño o desarrollo para su posterior corrección.

#### Pruebas de Performance:
El objetivo de estos test es llevar a una situación extrema al software sobre el que se realizan las pruebas, para intentar que el sistema se caiga y ver como se comporta una vez caído, si es capaz de recuperarse o no.

### Enfoque de nuestro desarrollo

Nuestra estrategia a la hora de definir los test va a depender del tiempo que tenemos para la realización de los mismos. Por tanto, nuestra prioridad vana ser las suites de aceptación que nos van a dar nuestro "Happy path". Estos test van a ir automatizados con Selenium.

En nuestro caso, diseñaremos en primer lugar test funcionales que nos ayuden a comprender la forma y diseño de la página para después realizar el resto de test con un conocimiento previo de la misma.

En segundo lugar, realizaremos los test que se encuentran dentro de la "Regression suites" para comprobar los posibles fallos que pudiesen existir y por último un test de performance con jmeter.

Hemos realizado un test de performance en el que 500 usuarios intentan acceder a la página al mismo tiempo. Al cargar la web con estos hilos podemos comprobar que algunos de ellos reciben un error en la bd, lo que nos lleva a la conclusión de que para tantas personas la página no responde al 100% como debería pero por otro lado pensamos que es no es una situación que ocurra frecuentemente.

**Enlace a las suites de testing**: [Suites](https://github.com/agomezmoron/cal-grupo-11-2020/wiki/Suites-de-Testing-Definidas)

**Enlace a los test cases definidos**: [Test Cases](https://github.com/agomezmoron/cal-grupo-11-2020/wiki/Test-Cases)
# EPS Proyect Calidad - Testing Suites
Grupo 11

## Suites de testing definidas
Diferenciamos dos tipos de suites de testing de aceptación y regresión

### Acceptance suites:
Estos tests son los que nos aseguran el core mínimo de la aplicación y por tanto, según los requisitos acordados con la EPS, seleccionamos a este conjunto de test para nuestra suite de aceptación: 

<ul>
            <li>TC_01: Comprobar que muestra el header</li>
            <li>TC_02: Comprobar que muestra el footer</li>
            <li>TC_05: Comprobar que el botón de contacta se muestra correctamente</li>
            <li>TC_06: Comprobar el funcionamiento del botón de contacta</li>
            <li>TC_07: Comprobar el correcto funcionamiento del header</li>
            <li>TC_08: Comprobar el correcto funcionamiento del footer</li>
</ul>

Es fundamental comprobar el correcto funcionamiento del header y el footer ya que aparecen en todas las páginas. También introducimos dentro de las suites de aceptación la parte de contacta ya que si el cliente quiere ponerse en contacto con la EPS, debemos comprobar que pueda hacerlo siempre que lo desee. Por este motivo incluimos estos tests en nuestro "happy path".

### Regression suites:
Estos test nos garantizan todo el funcionamiento de la aplicación y por tanto, según los requisitos acordados con la EPS, seleccionamos a este conjunto de test para nuestra suite de aceptación:

<ul>
            <li>TC_03: Comprobar ERROR Formulario: Entérate de todo</li>                
            <li>TC_04: Comprobar Formulario: Entérate de todo</li>                
</ul>

Para la EPS es importante que un cliente pueda subscribirse para estar al tanto de todo lo que ocurre en la escuela pero no considera una funcionalidad vital que un usuario consiga subscribirse a diferencia de lo mencionado en las suites de aceptación.
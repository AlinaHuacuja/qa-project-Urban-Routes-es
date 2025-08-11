
 
# Nombre del proyecto: "qa-project-Urban-Routes-e"
 
 
 
# Descripción del Proyecto
- Este proyecto tiene como objetivo automatizar las pruebas de una aplicación web para reservar un taxi. Utilizando Selenium WebDriver y Python, se simula el comportamiento de un usuario que realiza una reserva de taxi, eligiendo rutas, ingresando un número de teléfono, seleccionando opciones de pago y preferencia, y finalizando con la solicitud del taxi. Las pruebas aseguran que todas las funcionalidades clave de la aplicación funcionen correctamente y sin errores.
 
# Tecnologías y Técnicas Utilizadas
- El presente proyecto utiliza Python como lenguaje de programación para escribir las pruebas automatizadas. Se emplea Selenium WebDriver para interactuar con la interfaz de la aplicación web, permitiendo realizar clics, escribir texto y obtener valores de los elementos de la página. Para manejar el navegador Chrome, se usa el controlador Chromedriver, el cual se instala automáticamente mediante chromedriver_autoinstaller. Las pruebas se ejecutan con pytest, una herramienta que permite gestionar y generar reportes de los resultados. Además, se utilizan esperas explícitas de Selenium para asegurar que los elementos de la página estén disponibles antes de interactuar con ellos.
 
# Instrucciones para Ejecutar las Pruebas
 
- Clona el repositorio desde GitHub y entra al directorio del proyecto.
 
- Instala las dependencias necesarias usando el comando pip install -r requirements.txt.
 
- Configura los datos requeridos en el archivo data.py (URL, direcciones, teléfono, tarjeta de crédito, etc.).
 
- Ejecuta las pruebas con el comando pytest en la terminal.
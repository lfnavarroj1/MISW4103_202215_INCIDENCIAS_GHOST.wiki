# Cypress

### Ventajas
* La configuración para realizar correr todos los escenarios y realizar captura al finar, es bastante sencilla.
* los pasos de las pruebas se describen directamente en un solo archivo.
* Permite correr las pruebas en background y visualmente.

### Desventajas
* Cuando la aplicación crear objetos de forma dinámica, las pruebas fallan.
* la se deben calcular muy bien los tiempos de cargas para que las capturas de imágenes no fallen.

# kraken

### Ventajas
* Las herramientas de captura son muy sencillas de configurar y permite almacenar las capturas en el lugar que deseemos.
Aunque no tiene una interfaz gráfica, presenta los escenarios en los navegadores.

### Desventajas
* Se deben configurar dos archivos para poder ejecutar las pruebas.
* Aunque la fiabilidad es más alta en cuanto a la ejecución del escenario, la curva de aprendizaje también requiere mayor esfuerzo (que Cypress) para hacer funcionar el sistema.

# ResembleJS

### Ventajas
* Fácil configuración.
*No está ligado a ninguna API de pruebas, se adapta a cualquiera que pueda capturar imágenes.
* Sin importar el lugar donde queden las imágenes, permite mediante la librería fs leer las imágenes y realizar la comparación.
*Permite configurar los colores que se utilizarán para señalar las diferencias.


### Desventajas
* Requiere conocimientos sólidos de JS para configurar la herramienta de forma adecuada.
* El reporte se debe configurar manualmente, al igual que el estilo.

# BackstopJS

### Ventajas
* Calcula la diferencia porcentual en la interfaz y en el DOM.
*Genera los reportes sin muchas configuraciones, permitiendo que la persona se enfoque en la prueba.

### Desventajas
* No es fácil configurar que sea completamente automática, y para tener la referencia se quiere correr al menos una vez las pruebas.
* Configuración y funcionalidad compleja.
* Un error en el paso a paso, puede llevar estandariza un error como referencia.
* Requiere mucha supervisión humana.


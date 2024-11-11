# Pros

- Integración con Faker directamente en los archivos .feature
- Permite hacer uso de signaling para escenarios de prueba con varios usuarios
- Brinda versatilidad al poder eligir entre diferentes navegadores para las pruebas como Chrome y Edge
- Generación de reportes de cada prueba con diferentes screenshots

# Contras

- No existe forma de correr un test en específico sin tener que hacer workarounds
- No permite correr varios tests a la vez sin workarounds
- Si solo se va a hacer testing web de todas formas se requieren utilidades de mobile como ADB
- Por detrás se usa WebdriverIO, por lo que sí o sí se debe usar esta herramienta para la automatización del navegador
- Falta de documentación de las capacidades del driver que se usa por detrás

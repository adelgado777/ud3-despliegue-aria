# Plan de despliegue · carta 1.1.0

1. Planificación
   - Qué cambia: se añade un bocadillo (versión 1.1.0)
   - Día y hora, y por qué:    a media tarde, porque hay pocos clientes y sigues trabajando
   - Quién supervisa y puede arreglarlo: en tu proyecto, en tu ordenador, nunca directamente en Tomcat
2. Desarrollo (en qué entorno se hace el cambio): mvn clean package con BUILD SUCCESS y las pruebas pasando
3. Pruebas (qué se comprueba antes de producción): con recreate hay un corte breve mientras se cambia la versión
4. Despliegue
   - Estrategia elegida y qué efecto tiene en los usuarios: revisar la carta en el navegador (versión y precios) y la terminal de Tomcat
   - Pasos: si algo sale mal, como un precio incorrecto o un error
5. Supervisión (qué se revisa justo después): copiar artefactos/carta-1.0.0.war a C:/tomcat/webapps/carta.war

Rollback
   - Qué situación lo activa:
   - Qué artefacto se restaura y cómo:

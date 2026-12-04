# Respuestas · UD3 Servidores de aplicaciones

Nombre y apellidos: Alejandro Delgado Toledano
Grupo:


1. ¿Qué diferencia hay entre un servidor web y uno de aplicaciones?
   Pon un ejemplo de contenido estático y otro dinámico de tu práctica.
   De las tres capas, ¿cuál no tiene un servidor propio y qué
   consecuencia tiene al reiniciar?

   index.html siempre mostraba 09:00, mientras que hora.jsp cambiaba la hora en cada F5. Con Ctrl + U no se veía nada de Java. Las tres capas vienen de las diapositivas del tema. Piensa cuál es la capa que no tiene servidor propio y qué pasa con lo que guarda en memoria cuando se reinicia.

2. ¿Cuándo se ejecutaron init(), doGet() y destroy()? ¿Por qué el
   contador volvió a 1? ¿Qué relación hay entre una JSP y un servlet?

   En la terminal java bin, init() salía una sola vez, con la primera visita. doGet() salía en cada recarga. destroy() salía al pulsar Parar en el Manager o al cambiar de WAR, y después el contador volvía a empezar en 1. Además, hora_jsp.java tenía _jspInit, _jspService y _jspDestroy.

3. ¿Qué hace mvn package antes de generar el WAR? ¿Por qué no se
   incluye en él la API de Servlets? ¿Para qué sirve web.xml?

Maven ejecutaba compile, test y luego war. En el WAR no había ningún .jar, porque las dependencias tienen ámbito provided y test. web.xml asocia /productos con CartaServlet y define la página 404.

4. ¿Cómo llegó el error de la 1.1.0 a producción? ¿Por qué la
   corrección es la 1.1.1 y no la 1.2.0? ¿Qué habría cambiado con
   blue-green o con canary?

   Con la 1.1.0, las 3 pruebas pasaron aunque el bocadillo costaba 45 €, porque ninguna miraba los precios. Con la prueba nueva salía BUILD FAILURE. Recuerda MAJOR, MINOR y PATCH de la chuleta, y que blue-green usa dos entornos y canary empieza con pocos usuarios.

5. ¿Qué diferencia hay entre package.json y package-lock.json?
   ¿Qué cambió entre desarrollo y producción sin tocar el código?
   ¿Qué aportarían PM2 y Nginx?

   package.json tenía versiones con ^, y npm ci instalaba lo que dice package-lock.json. El puerto 3000 enseñaba el error completo y el 4000 solo "Bad Request", y solo cambiaba el archivo .env. Lo de PM2 y Nginx está en el recuadro de la página 24.

6. ¿Tu pipeline hace distribución o implementación continua? ¿Por qué?
   ¿Qué habría que añadir para pasar de una a otra?

   El job entrega solo muestra un mensaje de que la versión está lista, pero luego alguien tiene que copiar el WAR a mano. Mira la última línea de la chuleta, donde dice qué es distribución y qué es implementación.
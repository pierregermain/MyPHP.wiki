# Request

En La cabecera (Header) se incorpora la siguiente información
- URI
URI (Uniform Resource Identifier). Puede ser de dos tipos (o ambos a la vez)
   - URL: Para localizar recurso
   - URN: Para darle nombre al recurso
- Métodos mas usados
  - GET: Solicitud visible
  - POST: Para update
  - PUT: Para upload
  - DELETE
- Host: Dominio o subdominio
- Accept: Formato de respuesta aceptado
- User-Agent

# Response
En la response se incluye la siguiente información
- [Código estado](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)
- Content Type
- Content Language
- Content Length
- Date: Fecha en la que se genera la respuesta
- Las Modified: Fecha en la que por última vez se modificó el recurso

# PHP

Para leer las cabeceras desde PHP podemos usar las variables super globales $_SERVER, $_GET, $_POST o $_REQUEST.

## Symfony

Para interactuar en Symfony con las Requeset y Respuestas tenemos las clases Request y Response del componente HttpFoundation.




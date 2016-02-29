Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/cities|Lista los registros de City (READ)|**@Path**: página a consultar||Colección de registros de City
**GET**|/cities/*:citiesid*|Obtener los atributos de una instancia de City (READ)|**@PathParam citiesid**: Identificador del registro||Atributos de la instancia de City
**POST**|/cities|Crear una nueva instancia de la entidad City (CREATE)||Atributos de la instancia de City a crear|Instancia de City creada.
**PUT**|/cities/*:citiesid*|Actualiza una instancia de la entidad City (UPDATE)|**@PathParam citiesid**: Identificador del registro|Objeto JSON de City|Instancia de City actualizada
**DELETE**|/cities/*:citiesid*|Borra instancia de City en memoria (DELETE)|**@PathParam citiesid**: Identificador del registro||

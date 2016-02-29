Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/cities|Lista los registros de City (READ)|**@QueryParam page**: página a consultar<br>**@QueryParam maxRecords**: cantidad de registros a consultar<br><br>*Si se omite alguno de estos parámetros se obtiene todos los registros en memoria*||Colección de registros de City
**GET**|/books/*:booksid*|Obtener los atributos de una instancia de Book (READ)|**@PathParam booksid**: Identificador del registro||Atributos de la instancia de Book
**POST**|/books|Crear una nueva instancia de la entidad Book (CREATE)||Atributos de la instancia de Book a crear|Instancia de Book creada, incluyendo su nuevo ID
**PUT**|/books/*:booksid*|Actualiza una instancia de la entidad Book (UPDATE)|**@PathParam booksid**: Identificador del registro|Objeto JSON de Book|Instancia de Book actualizada
**DELETE**|/books/*:booksid*|Borra instancia de Book en el servidor (DELETE)|**@PathParam booksid**: Identificador del registro||
**GET**|books/*:booksid*/authors|Listar registros de authors (Author) asociados a Book|**@PathParam booksid**: Identificador de instancia de Book||Colección de objetos JSON de authors(Author)
**GET**|books/*:booksid*/authors/*:authorsid*|Obtener un registro de authors (Author) asociado a Book|**@PathParam booksid**: Identificador de instancia de Book<br><br>**@PathParam authorsid**: Identificador de instancia de Author||Lista de registros de authors(Author)
**POST**|books/*:booksid*/authors/*:authorsid*|Asocia una instancia de Author a una de Book|**@PathParam booksid**: Identificador de instancia de Book<br><br>**@PathParam authorsid**: Identificador de instancia de Author|Registro de authors(Author) para asociar a Book|Instancia de authors(Author) asociada a instancia de Book
**PUT**|books/*:booksid*/authors|Actualización de instancias de authors (Author) asociadas a Book|**@PathParam booksid**: Identificador de instancia de Book|Colección de instancias de authors(Author) a actualizar|Colección de instancias de authors(Author) actualizados
**DELETE**|books/*:booksid*/authors/*:authorsid*|Remueve asociación de instancias de authors (Author) a Book|**@PathParam booksid**: Identificador de instancia de Book<br><br>**@PathParam authorsid**: Identificador de instancia de Author|Colección de atributo `id` de authors(Author) a eliminar|

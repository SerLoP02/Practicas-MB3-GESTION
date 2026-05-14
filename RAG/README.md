Fecha aproximada de la creación del RAG -> 01/03/2026

# Repositorios empleados para el RAG
Se han usado los siguientes repositorios:
1. urbo-main
2. urbo-deployer-master
3. urbo-tech-transfer-master

# Funcionamiento

Instalar las dependencias:
```powershell
pip install -r requirements.txt
```

Se debe crear un .env con la siguiente estructura:
```
GEMINI_API_KEY1=...
GEMINI_API_KEY2=...
GEMINI_API_KEY3=...
CONNECTION_STRING=postgresql+psycopg://usuario:contraseña@host:puerto/nombre_base_datos
```

Dentro de la carpeta **definitivo**, se debe crear un archivo **database.ini** con las credenciales de acceso a la base de datos siguiendo la siguiente estructura:
```
[postgresql]
host=...
port=...
database=...
user=...
password=...
```

Dentro de la carpeta **definitivo**, se debe crear una carpeta **documentos** con los documentos a subir.

*NOTA*

Este RAG está pensado para documentos .md con headers relativamente cortos (del tamaño de un propio chunk). Si se usan otro tipo de archivos no va a funcionar y si se usan archivos .md con headers muy largos, probablemente funcionará mal.

## *esquema_colecciones.ipynb*
Ejecutar este notebook generará una carpeta *schemas/* que contiene archivos ``.json``. Cada archivo describe la estructura jerárquica de encabezados de los documentos Markdown de los repositorios.

El JSON resultante representa un árbol donde cada nodo incluye:
* El nivel del header (level)
* El texto del header (title)
* Sus subheaders (children)

Cada archivo se pasa posteriormente para una LLM (se ha empleado Copilot) para que genere resúmenes de los contenidos de los repositorios. Esto se hace para que el agente, ante una pregunta del usuario, identifique a qué repositorio hace referencia y llame correctamente a la tabla.

## *subida_documentos.ipynb*
Si es la primera vez que se van a subir los documentos, LangChain crea por defecto dos tablas: *langchain_pg_embedding* y *langchain_pg_collection*. En particular, en *langchain_pg_embedding* crea una columna **id** que es de tipo **VARCHAR** (en particular, está en formato uuid). En el script se ha modificado para que el formato de los valores sean números naturales y en orden creciente (el tipo de la columna sigue siendo **VARCHAR**).

Cada colección (fila de *langchain_pg_collection*) representa un repositorio. Cada vez que se suba un nuevo repositorio hay que cambiar el nombre de la colección para que no se sobreescriba.

En la sección **Añadimos los Chunks a la Base de Datos** hay una parte que dice:
```python
# Preparamos los datos
#ids = [i for i in range(1, len(chunked_documents) + 1)]
ids = [i for i in range(1796, 1796 + len(chunked_documents))]
...
```

Si es la primera vez que se sube un repositorio a la base de datos, se debe dejar de esta manera:
```python
# Preparamos los datos
ids = [i for i in range(1, len(chunked_documents) + 1)]
#ids = [i for i in range(1796, 1796 + len(chunked_documents))]
...
```

Supongamos que hemos subido el primer repositorio y que tenía ``len(chunked_documents) = 1795`` chunks. Ahora queremos subir otro repositorio. Para ello cambiamos la variable ``COLLECTION_NAME`` y modificamos el bloque de código anterior a
```python
# Preparamos los datos
#ids = [i for i in range(1, len(chunked_documents) + 1)]
ids = [i for i in range(1796, 1796 + len(chunked_documents))]
...
```

De manera general, si queremos volver a subir otro repositorio, volvemos a cambiar ``COLLECTION_NAME`` y el bloque de código a:
```python
# Preparamos los datos
#ids = [i for i in range(1, len(chunked_documents) + 1)]
ids = [i for i in range(len(chunked_documents_old) + 1, len(chunked_documents_old) + 1 + len(chunked_documents_new))]
...
```

donde ``len(chunked_documents_old)`` son todos los chunks de todos los repositorios subidos previamente y ``len(chunked_documents_new)`` son todos los chunks del nuevo repositorio que se quiere subir

Una vez que se han subido todos los documentos, hay que realizar los siguientes cambios en la tabla *langchain_pg_embedding*:
```sql
ALTER TABLE langchain_pg_embedding
    ADD column file_name TEXT 
        GENERATED ALWAYS AS (cmetadata ->> 'file_name') stored,
    ADD column chunk_id INT 
        GENERATED ALWAYS AS ((cmetadata ->> 'chunk_id')::INT) stored,
    ADD column headers jsonb 
        GENERATED ALWAYS AS (cmetadata -> 'headers') stored;
```

* Siempre que se quiera usar el retriever (recuperar chunks) se debe modificar el tipo de la columna **id** a **INT**:
```sql
ALTER TABLE langchain_pg_embedding
    ALTER column id TYPE INT
        USING id::INT;
```
* Siempre que se suban chunks a la base de datos se debe modificar el tipo de la columna **id** a **VARCHAR**:
```sql
ALTER TABLE langchain_pg_embedding
    ALTER column id TYPE VARCHAR
        USING id::VARCHAR;
```

## *recuperacion_documentos.ipynb*
Simplemente ejecutar este archivo con la pregunta que se desea hacer (ir al final del notebook)
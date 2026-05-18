Esta es la creación del agente usando el framework Google ADK en lugar del SDK de Google GenAI.

# Funcionamiento
A continuación se detalla los requerimientos para poder usar el agente
## Instalación de dependencias
Primero que nada, hay que instalar las dependencias:
```powershell
pip install -r requirements.txt
```
## Modificar archivos
Hay que modificar los siguientes archivos:
* En ``bucket/clientes/credentials/cliente_urbo/postgres.json`` con las credenciales de acceso a la base de datos
* En ``bucket/schemas/cliente_urbo.json`` modificar el archivo con la estructura de la base de datos

## Crear archivos
El agente puede ser usado mediante dos formas:
### Interfaz por defecto de Google ADK
Para ejecutarlo de esta forma, crear un ``.env`` en el directorio raiz con las API Keys, por ejemplo:
```
GEMINI_API_KEY1=...
GEMINI_API_KEY2=...
...
```
Una vez hecho esto, ir a la carpeta ``infra`` y desde ahí ejecutar el siguiente comando:
```
adk web
```
se creará un endpoint; acceder ahí.
Esta forma es útil para pruebas ya que no tienes que crear la interfaz.

# Interfaz de Streamlit
Para usar la interfaz propia, hay que crear un ``local.settings.json`` en la carpeta ``infra`` con la siguiente estructura:
```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "GEMINI_API_KEY1": "...",
    "GEMINI_API_KEY2": "...",
    ...
  }
}
```
Además, hay que descargar azurite. Este se puede descargar de varias maneras (https://learn.microsoft.com/en-us/azure/storage/common/storage-install-azurite?tabs=visual-studio%2Cblob-storage). Si se ha descargado mediante npm, ir a la carpeta ``infra`` y desde ahí ejecutar:
```powershell
azurite
```
Una vez que Azurite Blob Service, Azurite Queue Service y Azurite Table Service estén en un puerto escuchando, en otra terminal, nos dirigimos también a la carpeta ``infra`` y desde ahí ejecutamos lo siguiente:
```powershell
func start
```
Por último, en otra terminal nos dirigimos a la carpeta app y desde ahí ejecutamos:
```powershell
streamlit run app.py
```
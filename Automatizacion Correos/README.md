# Bibliografía
1. ["Video de YouTube muy completo y bien explicado"](https://www.youtube.com/watch?v=9XwUqI2Q4g0)
2. ["Página web con documentación sobre todos los métodos, clases, etc"](https://developers.google.com/resources/api-libraries/documentation/gmail/v1/python/latest/index.html)
3. ["Documentación oficial de la API de Gmail"](https://developers.google.com/workspace/gmail/api/guides)

# Requisitos
1. Para poder usar la API de Gmail, se debe tener una cuenta de Google
2. Se debe tener una cuenta de Google Cloud
3. Se debe tener Gmail API activada en la cuenta de Google Cloud
4. Se debe configurar la pantalla de consentimiento OAuth en Google Cloud
5. Descargar las credenciales de la API de Gmail en formato JSON y renombrarlas a ``client_secret.json``. Moverlas a las carpetas de ``Lectura Correos`` y ``Escritura Correos``
6. Instalar las dependencias de Python:
    ```powershell
    pip install -r requirements.txt
    ```

# Usar los scripts
Simplemente ir a cada carpeta y ejecutar el notebook.
La primera vez que se ejecute, se debe autorizar el acceso a la API de Gmail. Una vez autorizado, se generará un archivo JSON en la carpeta correspondiente, el cual se usará para futuras ejecuciones.
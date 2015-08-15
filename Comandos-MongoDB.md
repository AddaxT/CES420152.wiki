* Iniciar base de datos en windows

    `"<directorio instalación>\mongod.exe" --dbpath "<directorio donde van a quedar los datos>"`

* Iniciar cliente

    `"<directorio instalación>\mongo.exe"`

* Importar datos a una colección (solo creación)

   `"<directorio instalación>\mongoimport.exe" --db ces4 --collection zips --file "<ruta al archivo>"`

* Importar datos a una colección (creando o actualizando)

   `"<directorio instalación>\mongoimport.exe" --upsert --db ces4 --collection zips --file "<ruta al archivo>"`
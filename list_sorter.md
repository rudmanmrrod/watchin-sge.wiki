## Listar y Crear Clasificadores

*  **Endpoint:** api/utils/sorter
*  **Requiere Token:** Si
*  **Method:** GET POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Por el metodo GET lista los clasificadores excepto los de Pais, estado, municipio y parroquia, ya que estos tiene su servicio unico.

```
    {
        "count": 0,
        "next": null,
        "previous": null,
        "results": []
    }
```

Por el metodo POST se pueden crear los clasificadores de acuerdo al grupo al que pertenece, los parametros son los siguientes:

```
    {
        "name_sorter": "",
        "group_sorter": null,
        "fk_sorter_id": ""
    }
```

Donde fk_sorter_id es el padre del elemento clasificador.

Sí los parametros son enviados con exito responde lo siguiente:

**HTTP 200 OK**

ejemplo:

```
    {
        "pk": 1495,
        "name_sorter": "nuevo",
        "fk_sorter": null,
        "group_sorter": "COUNTRY"
    }
```

## Listar localizaciones (Pais, Estado, Municipio y Parroquias)

*  **Endpoint:** api/utils/sorter-location
*  **Requiere Token:** Si
*  **Method:** GET
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**


Se listan todos los paises, estados, municipios y parroquias.

ejemplo:

```
    {
        "count": 1494,
        "next": "http://localhost:8000/api/utils/sorter-location?page=2",
        "previous": null,
        "results": [
            {
                "pk": 714,
                "name_sorter": "23 de Enero",
                "fk_sorter": {
                    "id": 27,
                    "date_modification": "2018-10-10T16:24:03.597000Z",
                    "date_creation": "2018-10-10T16:24:03.597000Z",
                    "name_sorter": "Libertador",
                    "group_sorter": "MUNICIPALITY",
                    "status_sorter": true,
                    "fk_user_create": 1,
                    "fk_sorter": 11
                },
                "group_sorter": "PARISH"
            },
            {
                "pk": 917,
                "name_sorter": "Acequias",
                "fk_sorter": {
                    "id": 184,
                    "date_modification": "2018-10-11T14:38:34.398000Z",
                    "date_creation": "2018-10-11T14:38:34.398000Z",
                    "name_sorter": "Campo Elías",
                    "group_sorter": "MUNICIPALITY",
                    "status_sorter": true,
                    "fk_user_create": 1,
                    "fk_sorter": 15
                },
                "group_sorter": "PARISH"
            },
            {
                "pk": 202,
                "name_sorter": "Acevedo",
                "fk_sorter": {
                    "id": 16,
                    "date_modification": "2018-10-10T16:23:26.816000Z",
                    "date_creation": "2018-10-08T20:56:30.965000Z",
                    "name_sorter": "Miranda",
                    "group_sorter": "STATE",
                    "status_sorter": true,
                    "fk_user_create": 1,
                    "fk_sorter": 1
                },
                "group_sorter": "MUNICIPALITY"
            }
        ]
    }
```
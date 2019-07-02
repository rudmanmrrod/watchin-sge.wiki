## Listar y Crear Pais

*  **Endpoint:** api/utils/sorter-country/
*  **Requiere Token:** Si
*  **Method:** GET POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Por el metodo GET lista todos los paises registrados ejemplo:

```
    {
        "count": 2,
        "next": null,
        "previous": null,
        "results": [
            {
                "pk": 1,
                "name_sorter": "Venezuela",
                "fk_sorter": null,
                "group_sorter": "COUNTRY"
            },
            {
                "pk": 1495,
                "name_sorter": "nuevo",
                "fk_sorter": null,
                "group_sorter": "COUNTRY"
            }
        ]
    }
```

Por el memtodo POST, se puede crear un Pais directamente esta ligado al grupo COUNTRY.

se necesitan los siguientes valores:

```
    {
        "name_sorter": "",
        "fk_sorter_id": ""
    }
```

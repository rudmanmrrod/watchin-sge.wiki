## Listar Usuarios

*  **Endpoint:** api/users/
*  **Requiere Token:** Si
*  **Method:** GET POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Por el metodo GET lista todos los usuarios registrados en la plataforma:

ejemplo:

```
    {
        "count": 2,
        "next": null,
        "previous": null,
        "results": [
            {
                "email": "admin@admin.com",
                "id": 1,
                "username": "leonel"
            },
            {
                "email": "admin@admin1.com",
                "id": 2,
                "username": "adminleo"
            }
        ]
    }
```

Por el metodo POST crea un nuevo usuario, ver los parametros de [Registrar usuario](registr_user)


## Ver detalles de un usuario

*  **Endpoint:** api/users/<pk>/
*  **Requiere Token:** Si
*  **Method:** GET, PUT, DELETE
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**


Muestra los siguientes detalles:

ejemplo

```
    {
        "email": "admin@admin.com",
        "id": 1,
        "username": "leonel"
    }
```

Por el metodo PUT puedes actualizar o modificar el email y por el metodo DELETE puedes eliminar el usuario.
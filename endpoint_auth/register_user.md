## Registrar usuarios

*  **Endpoint:** api/auth/register/users/
*  **Requiere Token:** Si
*  **Method:** POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Los parametros para el registro de usuario son los siguientes:

```
    {
        "email": "",
        "username": "",
        "password": "",
        "first_name": "",
        "last_name": "",
        "user_profile": {
            "address": "",
            "state": "",
            "telephone": "",
            "fk_job_id": "",
            "fk_country_id": ""
        },
        "group_id": "",
        "is_active": false
    }
```

Los campos que contiene el objeto "user_profile" no son obligatorios

El campo "group_id" es obligatorio, debe contener el identificador del grupo.

El "email" y "username" son campos unicos no se pueden registrar usuarios con los mismo valores 

Sí todos lo valores son correctos envia la siguiente respuesta:

ejemplo:

**HTTP 201 Created**
```
    {
        "email": "admin@admin1.com",
        "username": "adminleo",
        "id": 2,
        "first_name": "asd",
        "last_name": "weqweq",
        "groups": [
            {
                "pk": 1,
                "name": "Administrator"
            }
        ],
        "is_active": false,
        "last_login": null,
        "date_joined": "July, 02 de 2019, 06:57:34 pm "
    }
```

En caso contrario responde los siguientes errores:

```
{
    "username": [
        "A user with that username already exists."
    ],
    "password": [
        "This field may not be blank."
    ],
    "group_id": [
        "This field may not be blank."
    ],
    "email": [
        "There is already a user with this email email@email.com"
    ]
}
```
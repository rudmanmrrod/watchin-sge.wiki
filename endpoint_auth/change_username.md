## Cambiar mi username

*  **Endpoint:** api/auth/username/
*  **Requiere Token:** Si
*  **Method:** POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

```
    {
        "current_password": "",
        "new_username": ""
    }
```

Sí son correctos los valores responde lo siguiente:

**HTTP 204 No Content**

En caso contrario:

```
    {
        "current_password": [
            "Invalid password."
        ],
        "new_username": [
            "A user with that username already exists."
        ]
    }
```
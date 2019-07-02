## Detalles de mi cuenta

*  **Endpoint:** api/auth/me/
*  **Requiere Token:** Si
*  **Method:** GET PUT
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**
        
Muestra el detalle de la cuenta del usuario logeado:

ejemplo:
```
    {
        "email": "admin@admin.com",
        "id": 1,
        "username": "admin"
    }
```

Se puede actualizar el correo del usuario, a traves del metodo PUT se solicita el siguiente parametro:

```
    {
        "email": ""
    }
```

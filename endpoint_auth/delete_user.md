## Eliminar mi cuenta

*  **Endpoint:** api/auth/users/delete/
*  **Requiere Token:** Si
*  **Method:** POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Solo es necesario administrar la contraseña para eliminar la cuenta:

```
    {
        "current_password": ""
    }
```

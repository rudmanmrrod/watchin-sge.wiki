## Inicio de sesión o creacion del jwt

*  **Endpoint:** api/auth/jwt/create/
*  **Requiere Token:** No
*  **Method:** POST
*  **Párametros:**

Los campos que son obligatorio para crear un JWT son:

```
    {
        "username": "",
        "password": ""
    }
```

Sí las credenciales son correctas, emite el token de la siguiente manera:

ejemplo:

```
    {
        "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTU2MjE2MTk1NCwianRpIjoiMDUyMDJjMmQ3NDg1NGFkN2JhNzdhMzI1YmQzYzY4ODQiLCJ1c2VyX2lkIjoxfQ.Pwc_8zZ22RPeD7tP8hXHdW_azxtHE5FjwtbsaX3w4Mg",
        "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNTYyMDc1ODU0LCJqdGkiOiJmOTFjYWMwNGEyMTc0NjU3YTFjZGUxZWFlMzBlMDJkNiIsInVzZXJfaWQiOjF9.XvpA7veaBZbGA-YL2U-fW6P1rN-bV66GkcDtdidUnlw"
    }
```

En caso contrario emite el siguiente mensaje:

*  **HTTP 401 Unauthorized**

```
    {
        "detail": "No active account found with the given credentials"
    }
```


## Refrescar token

*  **Endpoint:** api/auth/jwt/refresh/
*  **Requiere Token:** No
*  **Method:** POST
*  **Párametros:**


El campo para refrescar el JWT es:

```
    {
        "refresh": ""
    }
```

Se debe enviar el token refresh que fue emitico al crear el token, sí el token es correcto devuelve el token de acceso como por ejemplo:

```

    {
        "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNTYyMDc2MDg5LCJqdGkiOiI0OTUwYmQ2YmU3YTE0OGQzOWVkMWVlNGUwZmY3YThkMSIsInVzZXJfaWQiOjF9.pluVYmyAFFS-YJe_HxYVZlRS8fdJewuqdgS3Ky72T40"
    } 
```

En caso contrario emite un error como el siguiente:

*  **HTTP 401 Unauthorized**
```
    {
        "detail": "Token is invalid or expired",
        "code": "token_not_valid"
    }
```

## Verificar token

*  **Endpoint:** api/auth/jwt/verify/
*  **Requiere Token:** No
*  **Method:** POST
*  **Párametros:**

El campo para virificar el JWT es:

```
    {
        "token": ""
    }
```

Sí el token es correcto lo verifica y responde success:

*  **HTTP 200 OK**

En caso contrario emite el siguiente error:


*  **HTTP 401 Unauthorized**
```
    {
        "detail": "Token is invalid or expired",
        "code": "token_not_valid"
    }
```
## Cambio de contraseña

*  **Endpoint:** api/auth/password/
*  **Requiere Token:** Si
*  **Method:** POST
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Para el cambio de passwor se solicitan los siguientes valores:

```
    {
        "new_password": "",
        "current_password": ""
    }
```

Sí los valores son correctos se hace el cambio respondiendo con.

**HTTP 204 No Content**

En caso contrario responde el siguiente mensaje:

**HTTP 400 Bad Request**

```
    {
        "current_password": [
            "Invalid password."
        ]
    }
```


## Olvido de contraseña

*  **Endpoint:** api/auth/password/reset/
*  **Requiere Token:** No
*  **Method:** POST
*  **Párametros:**

El parametro inicial para recuperar la contraseña es el siguiente:

```
    {
        "email": ""
    }
```

Sí el email es correcto, responde lo siguiente:

**HTTP 204 No Content**

Envia el correo al usuario que quiere recuperar la contraseña con la siguiente informacion:

```
    Content-Type: multipart/alternative;
     boundary="===============5600151012549766912=="
    MIME-Version: 1.0
    Subject: Password reset on localhost
    From: webmaster@localhost
    To: admin@admin.com
    Date: Tue, 02 Jul 2019 15:28:09 -0000
    Message-ID: <156208128988.31172.2350341924042282702@debian>

    --===============5600151012549766912==
    Content-Type: text/plain; charset="utf-8"
    MIME-Version: 1.0
    Content-Transfer-Encoding: 7bit

    You're receiving this email because you requested a password reset for your user account at localhost.

    Please go to the following page and choose a new password:
    http://localhost:8000//auth/password/reset/confirm/MQ/57o-6d61f6c89cf53ca4b275
    Your username, in case you've forgotten: admin

    Thanks for using our site!

    The localhost team
    --===============5600151012549766912==
    Content-Type: text/html; charset="utf-8"
    MIME-Version: 1.0
    Content-Transfer-Encoding: 7bit

    <p>You're receiving this email because you requested a password reset for your user account at localhost.</p>

    <p>Please go to the following page and choose a new password:</p>
    <a href="http://localhost:8000//auth/password/reset/confirm/MQ/57o-6d61f6c89cf53ca4b275">http://localhost:8000//auth/password/reset/confirm/MQ/57o-6d61f6c89cf53ca4b275</a>
    <p>Your username, in case you've forgotten: <b>admin</b></p>

    <p>Thanks for using our site!</p>

    <p>The localhost team</p>
    --===============5600151012549766912==--
```

En caso contrario, envia el siguiente mensaje:

**HTTP 400 Bad Request**

```

{
    "email": [
        "User with given email does not exist."
    ]
}
```


## Recuperar contraseña

*  **Endpoint:** api/auth/password/reset/confirm/
*  **Requiere Token:** No
*  **Method:** POST
*  **Párametros:**

Requiere los siguientes parametros los cuales algunos fueron enviados en el correo anteriro (uid y token) ejemplo:MQ/57o-6d61f6c89cf53ca4b275 se deben enviar ademas la nueva contraseña quedando el formato de la siguiente manera:

```
    {
        "uid": "",
        "token": "",
        "new_password": ""
    }
```

Sí los valores son correctos se recupera la contraseña:

**HTTP 204 No Content6**

En caso contrario puede fallar el token o el uid no sea el correcto:

```
    {
        "uid": [
            "Invalid user id or user doesn't exist."
        ]
    }
```

```
{
    "token": [
        "Invalid token for given user."
    ]
}
```
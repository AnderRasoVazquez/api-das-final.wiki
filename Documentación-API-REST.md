
- [Info servidor](#info-servidor)
- [Ejemplo de un cliente en Java para API REST](#ejemplo-de-un-cliente-en-java-para-api-rest)
- [Login](#login)
- [Registrarse](#registrarse)
- [Proyectos](#proyectos)
  * [Obtener todos los proyectos del usuario](#obtener-todos-los-proyectos-del-usuario)
  * [Obtener un proyecto](#obtener-un-proyecto)
  * [Crear un proyecto](#crear-un-proyecto)
  * [Modificar un proyecto](#modificar-un-proyecto)
  * [Eliminar un proyecto](#eliminar-un-proyecto)
- [Requests](#requests)
  * [Secuencia de las peticiones](#secuencia-de-las-peticiones)
  * [Obtener todas las requests de un proyecto](#obtener-todas-las-requests-de-un-proyecto)
  * [Obtener una sola request](#obtener-una-sola-request)
  * [Crear una request](#crear-una-request)
  * [Modificar una request](#modificar-una-request)
  * [Eliminar una request](#eliminar-una-request)

# Info servidor

+ **Url base**: https://api-das.herokuapp.com/
+ Las operaciones correctas devuelven el código `200`
+ Las operaciones incorrectas devuelven el código `40X` siendo `X` el número que corresponda al error.

# Ejemplo de un cliente en Java para API REST

He señalado las líneas en el que se hace el login.

+ [Clase asíncrona](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/utils/HttpRequest.java): sirve para construir una petición al servidor.
+ [Cómo usar la clase anterior en una Fachada](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/controller/Facade.java#L59): queda muy limpio.
+ [Controlar la respuesta correcta/incorrecta en la UI](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/view/login/LoginActivity.java#L93)
  + [Interface respuesta correcta](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/utils/OnConnectionSuccess.java)
  + [Interface respuesta incorrecta](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/utils/OnConnectionFailure.java)

# Login

`GET https://api-das.herokuapp.com/api/v1/login`

Cuando se hace login en el servidor este te devuelve un token. La aplicación guardará el token y lo utilizará en las peticiones posteriores.

* **Usuario de prueba:** admin@admin.com

* **Contraseña:** admin

El login en el servidor se hace mediante `Basic Auth`. Para ello, se **añade la siguiente cabecera a la petición**:

`'Authorization: Basic <CODIGO>'`

El `<CODIGO>` es `email:pass` cifrados en Base64. En Java se haría así:

```java
public static String getBasicAuthCode(String email, String pass) {
    String authString = email + ":" + pass;
    byte[] authStringEnc = Base64.encode(authString.getBytes(), Base64.DEFAULT);
    return new String(authStringEnc);
}
```

**Ejemplo con curl**

Si el usuario es `admin@admin.com:admin` el código será `YWRtaW5AYWRtaW4uY29tOmFkbWlu`.

```bash
curl -X GET \
  https://api-das.herokuapp.com/api/v1/login \
  -H 'Authorization: Basic YWRtaW5AYWRtaW4uY29tOmFkbWlu' \
```

**Ejemplo de respuesta**

```json
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiMzBjZWQyMTEtMjI5OC00N2EwLWE0OWUtYWEzM2U2OGVlOTk1IiwiZXhwIjoxNTg3OTk2NzA4fQ.r_xt9rweyFHxOUEADWOYLNL4zAAN9OBB6st-D6jbn04"
}
```

Este token hay que guardarlo en la app. Así por ejemplo:

```java
SharedPreferences prefs = PreferenceManager.getDefaultSharedPreferences(LoginActivity.this);
SharedPreferences.Editor edit = prefs.edit();
String serverToken = json.getString("token");
edit.putString("server_token", serverToken);
edit.apply();
```


# Registrarse

`POST https://api-das.herokuapp.com/api/v1/users`

**Valores que acepta el json**

```python
{
    'email': {'type': 'string', 'required': True, 'empty': False},
    'password': {'type': 'string', 'required': True, 'empty': False}
}
```

**Ejemplo con curl**

```bash
curl -X POST \
  https://api-das.herokuapp.com/api/v1/users \
  -H 'Content-Type: application/json' \
  -d '{"password": "newuser", "email": "newuser"}'
```

# Proyectos

## Obtener todos los proyectos del usuario

`GET https://api-das.herokuapp.com/api/v1/projects`

**Ejemplo con curl**

```bash
curl -X GET \
  https://api-das.herokuapp.com/api/v1/projects \
  -H 'x-access-token: <TOKEN>'
```

**Ejemplo de respuesta**

```json
{
    "projects": [
        {
            "_links": {
                "collection": "/api/v1/projects",
                "self": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b"
            },
            "name": "Pokemon API",
            "project_id": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
            "requests": [
                "2246053a-c226-4b23-a6ad-272c7c08223d",
                "827323ac-1039-44fd-b65f-1d5fd11305ed"
            ],
            "user": "6bca489e-a766-4cfa-870c-6b7090259e5b"
        },
        {
            "_links": {
                "collection": "/api/v1/projects",
                "self": "/api/v1/projects/8c595fb9-2a8e-4c95-9c27-1b79499e3135"
            },
            "name": "Otra API",
            "project_id": "8c595fb9-2a8e-4c95-9c27-1b79499e3135",
            "requests": [],
            "user": "6bca489e-a766-4cfa-870c-6b7090259e5b"
        }
    ]
}
```

## Obtener un proyecto

`GET https://api-das.herokuapp.com/api/v1/projects/<project-id>`

**Ejemplo con curl**

```bash
curl -X GET \
  https://api-das.herokuapp.com/api/v1/projects/d03d837b-383f-4756-9580-bf59a62126e0 \
  -H 'x-access-token: <TOKEN>'
```

**Ejemplo de respuesta**

```json
{
    "project": {
        "_links": {
            "collection": "/api/v1/projects",
            "self": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b"
        },
        "name": "Pokemon API",
        "project_id": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
        "requests": [
            "2246053a-c226-4b23-a6ad-272c7c08223d",
            "827323ac-1039-44fd-b65f-1d5fd11305ed"
        ],
        "user": "6bca489e-a766-4cfa-870c-6b7090259e5b"
    }
}
```

## Crear un proyecto

`POST https://api-das.herokuapp.com/api/v1/projects`

**Valores que acepta el json**

Si se intenta crear un proyecto con un nombre que ya existe devuelve el error `409 CONFLICT`

```python
{
    'name': {'type': 'string', 'required': True, 'empty': False},
}
```

**Ejemplo con curl**

```bash
curl -X POST \
  https://api-das.herokuapp.com/api/v1/projects \
  -H 'Content-Type: application/json' \
  -H 'x-access-token: <TOKEN>' \
  -d '{"name": "Proyecto"}'
```

**Ejemplo de respuesta**

```json
{
    "message": "New project created!",
    "project": {
        "_links": {
            "collection": "/api/v1/projects",
            "self": "/api/v1/projects/64862083-44ad-412c-a099-07f420ecf95a"
        },
        "name": "Proyecto",
        "project_id": "64862083-44ad-412c-a099-07f420ecf95a",
        "requests": [],
        "user": "30ced211-2298-47a0-a49e-aa33e68ee995"
    }
}
```

## Modificar un proyecto

`POST https://api-das.herokuapp.com/api/v1/projects/<project-id>`

**Ejemplo con curl**

```bash
curl -X POST \
  https://api-das.herokuapp.com/api/v1/projects/64862083-44ad-412c-a099-07f420ecf95a \
  -H 'Content-Type: application/json' \
  -H 'x-access-token: <TOKEN>' \
  -d '{"name": "Nombre nuevo"}'
```

**Ejemplo de respuesta**

```json
{
    "message": "Project updated!",
    "project": {
        "_links": {
            "collection": "/api/v1/projects",
            "self": "/api/v1/projects/64862083-44ad-412c-a099-07f420ecf95a"
        },
        "name": "Nombre nuevo",
        "project_id": "64862083-44ad-412c-a099-07f420ecf95a",
        "requests": [],
        "user": "30ced211-2298-47a0-a49e-aa33e68ee995"
    }
}
```

## Eliminar un proyecto

`DELETE https://api-das.herokuapp.com/api/v1/projects/<project-id>`

**Ejemplo con curl**

```bash
curl -X DELETE \
  https://api-das.herokuapp.com/api/v1/projects/64862083-44ad-412c-a099-07f420ecf95a \
  -H 'x-access-token: <TOKEN>'
```

**Ejemplo de respuesta**

```json
{
    "message": "The project has been deleted!"
}
```

# Requests

## Secuencia de las peticiones

**En la interfaz de ver las REQUEST**

+ Un botón '+' que abre un diálogo con una caja de texto. Aquí pones el nombre que tendrá la REQUEST y al pulsar aceptar se crea en el servidor una REQUEST con ese nombre y te devuelve el 'request_id'.
+ Al pulsar sobre una REQUEST del recyclerview: se envía una petición al server para pedir todos los datos de esa REQUEST para llenar los campos del formulario de editarla.
  + Si es la REQUEST recién creada el único dato no nulo sería el nombre. Si no, pues devuelve lo que se haya guardado de ella.

**En la interfaz de editar la REQUEST**
+ Pulsar en un botón de 'guardar' recoge todos los datos y se envían al server para actualizar la petición.

## Obtener todas las requests de un proyecto

`GET https://api-das.herokuapp.com/api/v1/projects/<project-id>/requests`

**Ejemplo con curl**

```bash
curl -X GET \
  https://api-das.herokuapp.com/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests \
  -H 'x-access-token: <TOKEN>'
```

**Ejemplo de respuesta**

```json
{
    "requests": [
        {
            "_links": {
                "collection": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests",
                "self": "/api/v1/requests/2246053a-c226-4b23-a6ad-272c7c08223d"
            },
            "body": "{\"key\": \"value\"}",
            "headers": [
                {
                    "key": "clave",
                    "value": "value"
                },
                {
                    "key": "otra_clave",
                    "value": "otro_value"
                }
            ],
            "method": "GET",
            "name": "Request uno",
            "project": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
            "request_id": "2246053a-c226-4b23-a6ad-272c7c08223d",
            "url": "http://google.com"
        },
        {
            "_links": {
                "collection": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests",
                "self": "/api/v1/requests/35a24f6e-a8cf-47fa-9c15-2615e3ed619a"
            },
            "body": "{El json a mandar}",
            "headers": [
                {
                    "key": "LaClave",
                    "value": "ElValor"
                },
                {
                    "key": "OtraClave",
                    "value": "OtroValor"
                }
            ],
            "method": "POST",
            "name": "Nuevo nombre",
            "project": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
            "request_id": "35a24f6e-a8cf-47fa-9c15-2615e3ed619a",
            "url": "http://google.com"
        }
    ]
}
```

## Obtener una sola request

`GET https://api-das.herokuapp.com/api/v1/requests/<request-id>`

**Ejemplo con curl**

```bash
curl -X GET \
  https://api-das.herokuapp.com/api/v1/requests/2246053a-c226-4b23-a6ad-272c7c08223d \
  -H 'x-access-token: <TOKEN>'
```

**Ejemplo de respuesta**

```json
{
    "request": {
        "_links": {
            "collection": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests",
            "self": "/api/v1/requests/2246053a-c226-4b23-a6ad-272c7c08223d"
        },
        "body": "{\"key\": \"value\"}",
        "headers": [
            {
                "key": "clave",
                "value": "value"
            },
            {
                "key": "otra_clave",
                "value": "otro_value"
            }
        ],
        "method": "GET",
        "name": "Request uno",
        "project": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
        "request_id": "2246053a-c226-4b23-a6ad-272c7c08223d",
        "url": "http://google.com"
    }
}
```

## Crear una request

`POST https://api-das.herokuapp.com/api/v1/projects/<project-id>/requests`

**Valores que acepta el json**

Si se intenta crear una request con un nombre que ya existe devuelve el error `409 CONFLICT`

```python
{
    'name': {'type': 'string', 'required': True, 'empty': False},
}
```

**Ejemplo con curl**

```bash
curl -X POST \
  https://api-das.herokuapp.com/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests \
  -H 'Content-Type: application/javascript' \
  -H 'x-access-token: <TOKEN>' \
  -d '{"name": "Nueva request"}'
```

**Ejemplo de respuesta**

```json
{
    "message": "New request created!",
    "request": {
        "_links": {
            "collection": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests",
            "self": "/api/v1/requests/30ee969d-3c5b-4ccb-ba7c-ad560af3ea0a"
        },
        "body": null,
        "headers": [],
        "method": "GET",
        "name": "Nueva request",
        "project": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
        "request_id": "30ee969d-3c5b-4ccb-ba7c-ad560af3ea0a",
        "url": null
    }
}
```

## Modificar una request

`POST https://api-das.herokuapp.com/api/v1/requests/<request-id>`

**Valores que acepta el json**

En el servidor se comprueba si los datos son válidos. Si lo son, elimina todas las HEADER que tenía la petición y después por cada header que haya en el JSON crea una header nueva para esa petición. Si no hay headers en el JSON la request no tendrá headers.

```python
{
    'name': {'type': 'string', 'empty': False},
    'url': {'type': 'string', 'empty': False},
    'body': {'type': 'string'},
    'method': {'type': 'string', 'empty': False},
    'headers': {'type': 'list',
                'schema': {'type': 'dict', 'schema': {
                                                        'key': {'type': 'string', 'empty': False},
                                                        'value': {'type': 'string', 'empty': False},
                                                      }
                           }
                }
}
```

**Ejemplo con curl**

```bash
curl -X POST \
  https://api-das.herokuapp.com/api/v1/requests/30ee969d-3c5b-4ccb-ba7c-ad560af3ea0a \
  -H 'Content-Type: application/json' \
  -H 'x-access-token: <TOKEN>' \
  -d '{
	"name": "Nuevo nombre",
	"body": "{El json a mandar}",
	"url": "http://google.com",
	"method": "POST",
	"headers": [
		{
			"key": "LaClave",
			"value": "ElValor"
		},
		{
			"key": "OtraClave",
			"value": "OtroValor"			
		}
	]
}'
```

**Ejemplo de respuesta**

```json
{
    "message": "Request updated!",
    "request": {
        "_links": {
            "collection": "/api/v1/projects/7d5cb349-8425-4280-bd57-934d1b7cd75b/requests",
            "self": "/api/v1/requests/30ee969d-3c5b-4ccb-ba7c-ad560af3ea0a"
        },
        "body": "{El json a mandar}",
        "headers": [
            {
                "key": "LaClave",
                "value": "ElValor"
            },
            {
                "key": "OtraClave",
                "value": "OtroValor"
            }
        ],
        "method": "POST",
        "name": "Nuevo nombre",
        "project": "7d5cb349-8425-4280-bd57-934d1b7cd75b",
        "request_id": "30ee969d-3c5b-4ccb-ba7c-ad560af3ea0a",
        "url": "http://google.com"
    }
}
```

## Eliminar una request

`DELTE https://api-das.herokuapp.com/api/v1/requests/<request-id>`

**Ejemplo con curl**

```bash
curl -X DELETE \
  https://api-das.herokuapp.com/api/v1/requests/30ee969d-3c5b-4ccb-ba7c-ad560af3ea0a \
  -H 'x-access-token: <TOKEN>'
```

**Ejemplo de respuesta**

```json
{
    "message": "The request has been deleted!"
}
```


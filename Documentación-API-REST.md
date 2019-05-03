
- [Login](#login)
- [Registrarse](#registrarse)
- [Projectos](#projectos)
  * [Obtener todos los proyectos](#obtener-todos-los-proyectos)
  * [Obtener un proyecto](#obtener-un-proyecto)
  * [Crear un proyecto](#crear-un-proyecto)
  * [Modificar un proyecto](#modificar-un-proyecto)
  * [Eliminar un proyecto](#eliminar-un-proyecto)

# Info servidor

+ **Url base**: https://api-das.herokuapp.com/
+ Las operaciones correctas devuelven el código `200`
+ Las operaciones incorrectas devuelven el código `40X` siendo `X` el número que corresponda al error.

# Ejemplo de un cliente en Java para API REST

He señalado las líneas en el que se hace el login.

+ [Clase asíncrona](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/utils/HttpRequest.java): sirve para construir una petición al servidor.
+ [Cómo usar la clase anterior en una Fachada](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/controller/Facade.java#L59): queda muy limpio.
+ [Controlar la respuesta correcta/incorrecta en la interfaz](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/view/login/LoginActivity.java#L93)
  + [Interfaz respuesta correcta](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/utils/OnConnectionSuccess.java)
  + [Interfaz respuesta incorrecta](https://github.com/AnderRasoVazquez/android-project-manager/blob/master/app/src/main/java/com/example/projectmanager/utils/OnConnectionFailure.java)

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

`POST https://api-das.herokuapp.com/api/v1/user`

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

# Projectos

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
                "self": "/api/v1/projects/d03d837b-383f-4756-9580-bf59a62126e0"
            },
            "name": "Pokemon API",
            "project_id": "d03d837b-383f-4756-9580-bf59a62126e0",
            "user": "30ced211-2298-47a0-a49e-aa33e68ee995"
        },
        {
            "_links": {
                "collection": "/api/v1/projects",
                "self": "/api/v1/projects/da314fdd-12c9-440f-89b1-bc1272fc6381"
            },
            "name": "Otra API",
            "project_id": "da314fdd-12c9-440f-89b1-bc1272fc6381",
            "user": "30ced211-2298-47a0-a49e-aa33e68ee995"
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
            "self": "/api/v1/projects/d03d837b-383f-4756-9580-bf59a62126e0"
        },
        "name": "Pokemon API",
        "project_id": "d03d837b-383f-4756-9580-bf59a62126e0",
        "user": "30ced211-2298-47a0-a49e-aa33e68ee995"
    }
}
```

## Crear un proyecto

`POST https://api-das.herokuapp.com/api/v1/projects`

**Valores que acepta el json**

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

# Trabajo Práctica Profesionalizante

API REST de una red social minimalista, hecha con FastAPI y SQLModel (SQLite), que administra usuarios, publicaciones, me gusta, seguidores y feeds, con autenticación mediante JWT.

## Funcionalidades

- **Autenticación:** cuenta con registro, login con token JWT y consulta del usuario actual.
- **Posts:** alta, lectura, edición y borrado. Solo el autor o un administrador puede editar o borrar.
- **Me gusta:** dar y quitar un me gusta (like), con conteo por post.
- **Follows:** seguir y dejar de seguir, lista de seguidores y seguidos, y perfil con contadores.
- **Feed:** posts de las personas que se siguen, en una sola consulta.

## Instalación y ejecución

Usa Python 3.12 o superior y uv.

```
uv sync
uv run fastapi dev app/main.py
```

Luego abrí http://127.0.0.1:8000/docs. Para probar los endpoints protegidos, registrate con `POST /auth/register`, iniciá sesión con el botón **Authorize** y usá tu usuario y contraseña.

## Pruebas

```
uv run pytest app -q
```

## Endpoints

| Método | Ruta | Descripción |
| --- | --- | --- |
| POST | `/auth/register` | Registra un usuario |
| POST | `/auth/login` | Devuelve un token JWT |
| GET | `/auth/me` | Usuario autenticado |
| GET | `/users/{id}` | Perfil con contadores de seguidores |
| GET | `/users/{id}/posts` | Publicaciones del usuario |
| GET | `/users/{id}/likes` | Publicaciones que le gustaron al usuario |
| PUT / DELETE | `/users/{id}/follow` | Seguir / dejar de seguir |
| GET | `/users/{id}/followers` | Quiénes lo siguen |
| GET | `/users/{id}/following` | A quiénes sigue |
| GET / POST | `/posts` | Lista de posts y alta |
| GET / PATCH / DELETE | `/posts/{id}` | Detalle, edición y borrado |
| PUT / DELETE | `/posts/{id}/like` | Dar / quitar like |
| GET | `/posts/{id}/likes` | Usuarios a los que les gusta |
| GET | `/feed` | Posts de las personas seguidas |

## Estructura

```
app/
  main.py           punto de entrada
  database.py       motor y sesión
  models.py         tablas y schemas
  security.py       hash de contraseñas y JWT
  dependencies.py   sesión, usuario actual y permisos
  routers/          auth, users, posts, feed
  tests/            pruebas automáticas
```

## Ramas

feat/auth, feat/auth-in-crud, feat/like y feat/follow, integradas a main mediante merge.
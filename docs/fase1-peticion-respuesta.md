# Fase 1 · Pruebas HTTP con Postman

Pruebas hechas contra DummyJSON (`https://dummyjson.com`), una API pública de pruebas. Todas las peticiones están guardadas en la colección de Postman `Fase 1 - Pruebas HTTP`.

## Resultados

| Petición | Método | URL | ¿Lleva body? | Código | `Content-Type` de la respuesta | Body de la respuesta | ¿Quién falla? |
|---|---|---|---|---|---|---|---|
| Buscar productos | GET | `/products/search?q=phone&limit=3&select=title,price` | No | 200 OK | `application/json` | Objeto con `products` (3 elementos, solo `id`, `title` y `price`), `total: 23`, `skip: 0`, `limit: 3` | Nadie |
| Crear producto | POST | `/products/add` | Sí (JSON con `title`, `price` y `category`) | 201 Created | `application/json` | El producto enviado más un `id: 195` generado por el servidor | Nadie |
| Producto inexistente | GET | `/products/195` | No | 404 Not Found | `application/json` | JSON con un `message` que indica que el producto no existe | Cliente (pide algo que no existe) |
| Ruta incorrecta | GET | `/productos/1` | No | 404 Not Found | `text/html` | Página HTML de error, muy larga | Cliente (la ruta está mal) |
| JSON mal formado | POST | `/products/add` | Sí (con una coma después del último campo) | 400 Bad Request | `application/json` | JSON con `message` que te dice donde está el error en la petición | Cliente (el servidor no puede leer el body) |
| Login incompleto | POST | `/auth/login` | Sí (`username` sin `password`) | 400 Bad Request | `application/json` | JSON con un `message` que pide usuario y contraseña | Cliente (falta un campo obligatorio) |

## Conclusiones

- En un GET todo va en la URL: la ruta dice qué recurso quiero y los query params filtran o limitan el resultado. `total` no es el número de elementos que me llegan, sino cuántos resultados hay en total; con `limit` y `skip` los voy pidiendo por páginas. Con `select` el servidor solo manda los campos que pido y la respuesta pesa menos.
- En un POST los datos van en el body, con la cabecera `Content-Type: application/json`. Si todo va bien, la respuesta es un 201 Created y no un 200, porque se ha creado un recurso nuevo. El `id` lo genera el servidor, no lo manda el cliente. DummyJSON solo simula la creación y al pedir después el producto 195 da un 404.
- Un 404 puede salir por dos motivos: que la ruta exista pero el recurso no, o que la ruta directamente no exista. En el primer caso la API responde en JSON con un mensaje claro; en el segundo responde con una página HTML genérica, que no sirve para saber qué ha pasado y que una app no podría leer como JSON.
- Un 400 quiere decir que la petición está mal hecha y el fallo es del cliente. No es lo mismo que un 404: la ruta existe, pero lo que he mandado no es válido. El error útil es el que explica qué falta, como en el login. En mi API, crear una incidencia sin título tiene que devolver un 400 con un mensaje en JSON que diga qué campo falta.
- Para mi API: los errores siempre en JSON y con el mismo formato, y en la app mirar primero el código de estado antes de leer el body.

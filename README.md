# Y66-API

Esta es una API RESTful básica construida con Flask.

## Configuración y Ejecución

1. Activar el entorno virtual (si usas uno).
2. Ejecutar la aplicación:
   ```bash
   python main.py
   ```
La API estará disponible en `http://127.0.0.1:5000`.

## Endpoints Disponibles

### 1. Raíz
* **Método:** `GET`
* **Ruta:** `/`
* **Descripción:** Devuelve un mensaje de texto simple "root".

### 2. Obtener Usuario
* **Método:** `GET`
* **Ruta:** `/users/<user_id>`
* **Descripción:** Recupera la información de un usuario específico por su ID.
* **Parámetros de consulta (Query Params) opcionales:** `query`
* **Respuesta de Ejemplo:**
  ```json
  {
    "id": "123",
    "name": "test",
    "telefono": "999-666-333",
    "query": "valor_opcional"
  }
  ```

### 3. Crear Usuario (Eco)
* **Método:** `POST`
* **Ruta:** `/users`
* **Descripción:** Recibe un payload en formato JSON y lo devuelve como respuesta con código de estado 201 (Created).

---

## Pruebas con Postman

Esta sección está reservada para documentar las pruebas de los endpoints realizadas mediante Postman.

### Prueba POST - `/users`

*Petición POST a la ruta `/users` enviando un JSON body y viendo la respuesta exitosa (201).*

![Captura de pantalla POST /users](img/postman1.png)

### Prueba GET - `/users/<user_id>`

*Petición GET a la ruta `/users/<user_id>`.*

![Captura de pantalla GET /users/123](img/postman3.png)

### Prueba GET - `/`

*Petición GET a la raíz.*

![Captura de pantalla GET raíz](img/postman2.png)

---

## Lo que aprendí en este ejercicio

**Mis apuntes:**
- **Orden de ejecución en Python:** Aprendí que el intérprete de Python lee el código de arriba hacia abajo. Por lo tanto, es indispensable inicializar la aplicación de Flask (`app = Flask(__name__)`) _antes_ de utilizarla en los decoradores de rutas (`@app.route(...)`). Si se define después, el programa no sabe qué es `app` y arroja un `NameError`.
- **Estructura correcta de Rutas en Flask:** Comprendí que todas las rutas definidas en los decoradores de Flask deben comenzar obligatoriamente con una barra diagonal `/` (por ejemplo, `/users/<user_id>` envés de `users/<user_id>`). De lo contrario, Flask devuelve un `ValueError`.
- **Métodos HTTP (GET vs POST):** Entendí la diferencia práctica entre pedir datos al servidor (mediante solicitudes `GET`) y enviar datos o crear recursos nuevos (usando `POST`).
- **Uso básico de Postman:** Aprendí a probar una API interactuando con ella sin necesidad de tener un frontend (una página web o app celular). Ahora sé cómo hacer pruebas `GET` para consultar datos y probar `POST` mandando un cuerpo en formato JSON (`raw`, `JSON`) simulando cómo interactuaría un cliente real con el servidor.

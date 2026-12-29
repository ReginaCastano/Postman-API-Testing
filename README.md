# 🧪 API Testing con Postman - Trello API

Proyecto de testing funcional y automatización sobre la API REST de Trello utilizando Postman. Se realizan pruebas para comprobar el funcionamiento de las tarjetas (Cards), incluyendo su creación, consulta, modificación y eliminación, validando las respuestas y los códigos de estado HTTP.

## 🎯 Objetivos del proyecto

* Validar operaciones CRUD (`GET`, `POST`, `PUT`, `DELETE`) sobre la API de Trello.

* Utilizar variables de ambiente y colección para conectar distintas peticiones entre sí.

* Crear pruebas automatizadas con JavaScript y utilizar assertions en Postman para validar que las respuestas cumplan con lo esperado.

* Organizar las peticiones de manera clara y mantener seguras las credenciales utilizadas.

## 🚀 Estructura de la Colección y Endpoints

La colección `API TRELLO` está organizada en tres grupos de pruebas que se ejecutan en orden utilizando el **Collection Runner**:

| Carpeta | Método | Caso de prueba | Descripción | 
| ----- | ----- | ----- | ----- | 
| **Crear Cards** | `GET` | Precondición: Validar Lista Backlog | Verifica que la lista inicial exista y sea accesible. | 
|  | `GET` | Precondición: Validar Lista In Progress | Verifica la existencia de la lista intermedia. | 
|  | `GET` | Precondición: Validar Lista Done | Verifica la existencia de la lista final. | 
|  | `POST` | Validar crear Card A en Lista Backlog | Crea la primera tarjeta y guarda su ID dinámicamente (`ID_Card_A`). | 
|  | `POST` | Validar crear Card B en Lista Backlog | Crea la segunda tarjeta y guarda su ID dinámicamente (`ID_Card_B`). | 
| **Modificar y mover Card** | `PUT` | Validar modificar Card A | Actualiza nombre y descripción usando datos aleatorios. | 
|  | `PUT` | Validar mover Card A a IN PROGRESS | Cambia el `idList` de la tarjeta hacia la lista *In Progress*. | 
|  | `PUT` | Validar mover Card A a DONE | Cambia el `idList` de la tarjeta hacia la lista *Done*. | 
| **Remover Card** | `GET` | Precondición: Card B no debe estar archivada | Confirma el estado de la tarjeta. | 
|  | `PUT` | Validar archivar Card B | Actualiza el estado de la tarjeta a archivada (`closed: true`). | 
|  | `PUT` | Validar dejar de archivar Card B | Restaura la tarjeta a estado activo (`closed: false`). | 
|  | `DELETE` | Validar eliminar Card B | Elimina definitivamente la tarjeta del tablero. | 
|  | `GET` | Validar Card B no debería existir | Verifica que la tarjeta ya no esté disponible (ej. `404 Not Found`). | 

## ✅ Validaciones y Scripts (Assertions)

En las peticiones se utilizan scripts en la pestaña **Tests / Scripts** con `pm.test` y `pm.expect` para validar automáticamente cada respuesta:

* **Códigos de estado HTTP:** Validación de respuestas exitosas (`200 OK`) y de error (`404 Not Found`) tras una eliminación.

  ```
  pm.test("Status code es 200", function () {
      pm.response.to.have.status(200);
  });
  
  ```

* **Estructura y contenido del JSON:** Comprobación de que la respuesta devuelva los campos esperados (`id`, `name`, `desc`, `idList`, `closed`) y que coincidan con los valores enviados.

  ```
  const body = pm.response.json()
  const donelist = pm.collectionVariables.get("ListC")

  pm.test("Card deberia estar ahora en la lista DONE", ()=> 
    pm.expect(body.idList).to.eql(donelist)
  );
                                     
  ```

* **Encadenamiento dinámico:** Guardar automáticamente los IDs de las tarjetas creadas (`POST`) para utilizarlos en las siguientes peticiones (`PUT`, `GET` y `DELETE`).

  ```
  const body = pm.response.json()

  pm.collectionVariables.set("ID_Card_A", body.id)
  
  ```

## ⚙️ Variables utilizadas

El proyecto utiliza variables tanto en el **Ambiente (**`QA - Trello`**)** como en la **Colección (**`API TRELLO`**)**:

* `URL_BASE`: URL base de la API (`https://api.trello.com/1/`).

* `key` y `token`: Credenciales de autenticación de Trello *(reemplazadas por seguridad en este repositorio)*.

* `ListA`, `ListB`, `ListC`: IDs de las listas del tablero (*Backlog*, *In Progress*, *Done*).

* `ID_Card_A`, `ID_Card_B`: IDs dinámicos de las tarjetas creadas durante la ejecución.

* `CardrandomName`, `CardRandomDesc`: Datos aleatorios utilizados para la creación y modificación de tarjetas.

## 🛠️ Cómo ejecutar este proyecto localmente

1. Descarga los siguientes archivos:

   * `API Trello.postman_collection.json`

   * `QA - Trello.postman_environment.json`

2. Abre **Postman** y haz clic en **Import**.

3. Importa ambos archivos:

   * `API Trello.postman_collection.json`

   * `QA - Trello.postman_environment.json`

4. Selecciona el ambiente **`QA - Trello`** en la esquina superior derecha.

5. Configura tus propias credenciales en las variables `key` y `token` (obtenidas desde el portal de desarrolladores de Trello) y actualiza `ListA`, `ListB` y `ListC` con los IDs de tu tablero.

6. Haz clic en los tres puntos (`...`) de la colección `API Trello` → **Run collection** y ejecútala para ver los resultados de todas las pruebas.

## 📊 Evidencia de ejecución




![Resultado Collection Runner](docs/runner-results.png)



## 💻 Tecnologías y herramientas

* **Postman** (Colecciones, Ambientes, Variables, Collection Runner y Scripts JS)

* **API REST de Trello**

* **Git / GitHub**

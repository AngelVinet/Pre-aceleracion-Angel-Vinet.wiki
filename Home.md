# # CHALLENGE BACKEND - C# .NET
# (API) 🚀
> ## Objetivo
> Desarrollar una API para explorar el mundo de Disney, la cual permitirá conocer y modificar los
> personajes que lo componen y entender en qué películas estos participaron. Por otro lado, deberá
> exponer la información para que cualquier frontend pueda consumirla.
* 👉Utilizar .NET Core.
* 👉No es necesario armar el Frontend.
* 👉Las rutas deberán seguir el patrón REST.
* 👉Utilizar DataAnnotations para el manejo de Autenticación.
* 👉Implementar el modelo CodeFirst para el modelado de datos.
* ⚠️¡No es indispensable hacer todo!
> Mientras más completes, mayor puntaje obtendrás, pero puedes enviar la app hasta el estadío que la
> tengas en base a tu conocimiento actual. Recuerda que el objetivo del challenge es entender tu nivel
> de conocimiento actual.
Requerimientos técnicos
¡Pueden parecer muchos! Sin embargo, no te preocupes. No es necesario que completes todos. Por
supuesto, mientras más completes, mayor puntaje obtendrás.
## 1. Modelado de Base de Datos 
> ● Personaje: deberá tener,
  1. ○ Imagen.
  1. ○ Nombre.
  1. ○ Edad.
  1. ○ Peso.
  1. ○ Historia.
  1. ○ Películas o series asociadas.
> ● Película o Serie: deberá tener,
1.  ○ Imagen.
1.  ○ Título.
1.  ○ Fecha de creación.
1.  ○ Calificación (del 1 al 5).
1.  ○ Personajes asociados.
> ● Género: deberá tener,
1.  ○ Nombre.
1.  ○ Imagen.
1.  ○ Películas o series asociadas.
## 2. Autenticación de Usuarios (Completado)
> Para realizar peticiones a los endpoints subsiguientes el usuario deberá contar con un token que
> obtendrá al autenticarse. Para ello, deberán desarrollarse los endpoints de registro y login, que
> permitan obtener el token.
* Los endpoints encargados de la autenticación deberán ser:
1.  ● /auth/login
1.  ● /auth/register
## 3. Listado de Personajes (Completado)
* El listado deberá mostrar:
1.  ● Imagen.
1.  ● Nombre.
* El endpoint deberá ser:
1.  ● /characters
## 4. Creación, Edición y Eliminación de Personajes (CRUD) (Falta completar con la relación hacia películas)
> Deberán existir las operaciones básicas de creación, edición y eliminación de personajes.
## 5. Detalle de Personaje (Falta completar con la relación hacia películas)
> En el detalle deberán listarse todos los atributos del personaje, como así también sus películas o series
> relacionadas.
## 6. Búsqueda de Personajes (Falta)
> Deberá permitir buscar por nombre, y filtrar por edad, peso o películas/series en las que participó.
> Para especificar el término de búsqueda o filtros se deberán enviar como parámetros de query:
1.  ● GET /characters?name=nombre
1.  ● GET /characters?age=edad
1.  ● GET /characters?movies=idMovie
## 7. Listado de Películas (Completado)
> Deberá mostrar solamente los campos imagen, título y fecha de creación.
* El endpoint deberá ser:
1.  ● GET /movies
## 8. Detalle de Película / Serie con sus personajes (Falta completar con la relación hacia personajes y categoria)
> Devolverá todos los campos de la película o serie junto a los personajes asociados a la misma
## 9. Creación, Edición y Eliminación de Película / Serie (CRUD) (Falta completar con la relación hacia personajes y categoria)
> Deberán existir las operaciones básicas de creación, edición y eliminación de películas o series.
## 10. Búsqueda de Películas o Series (Falta)
> Deberá permitir buscar por título, y filtrar por género. Además, permitir ordenar los resultados por fecha
> de creación de forma ascendiente o descendiente.
* El término de búsqueda, filtro u ordenación se deberán especificar como parámetros de query:
1.  ● /movies?name=nombre
1.  ● /movies?genre=idGenero
1.  ● /movies?order=ASC | DESC
## 11. Envío de emails (Falta)
> Al registrarse en el sitio, el usuario deberá recibir un email de bienvenida. Es recomendable, la
> utilización de algún servicio de terceros como SendGrid.
## Tests (Falta)
> De forma opcional, se podrán agregar tests de los diferentes endpoints de la APP, verificando
> posibles escenarios de error:
1.  - Campos faltantes o con un formato inválido en BODY de las peticiones
1.  - Acceso a recursos inexistentes en endpoints de detalle
* Los tests pueden realizarse utilizando UnitTesting.

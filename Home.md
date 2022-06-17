# Refactoring - notas

La idea es ir volcando en ésta wiki algunas notas sobre el refactor que estamos haciendo en el proyecto.

## `utils/http`
El objetivo de éste módulo es encapsular los requests en un solo lugar. Acá deberíamos definir los diferentes tipos de requests: `GET`, `POST`, `PUT`, `PATCH` y `DELETE`. Por qué hacerlo desde acá si podemos llamar directamente a `fetch` desde donde lo necesitemos?

- Facilitamos las llamadas, de tal modo que no tenemos que pensar en una api_key, la url o cosas que incluso pueden cambiar con el tiempo. Si llamamos a `fetch` desde donde lo necesitemos y la api key cambia por alguna razón, tendríamos que hacer cambios en un montón de lugares. Claro que podemos definir esas variables como de entorno, pero igualmente podrían cambiar los nombres de los parámetros, o incluso el nombre de algún endpoint.
Es más, de hecho incluso podría decidirse cambiar el servicio de `api.themoviedb.org` por otro diferente y que tenga otros parámetros o formatos para enviar parámetros.

- Delegamos la dependencia de un determinado servicio externo (en éste caso `fetch`) a un único módulo. Por ejemplo, suele ser muy habitual usar `axios` para hacer requests HTTP (en lugar de fetch). Supongamos que queremos cambiar a axios (yo por ejemplo lo haría para facilitar los mocks en los unit tests - que ya veremos más adelante ;-) ). Solo tendríamos que cambiar la dependencia en `utils/http` y listo, todo el resto de la app debería seguir funcionando sin problemas.

- Agregamos una capa de abstracción entre la app y la(s) dependencia(s). Volviendo al ejemplo anterior, supongamos que queremos cambiar a axios. Las llamadas con axios devuelven la info de forma diferente que fetch (por ejemplo, no tenemos que obtener el `result.json()` ya que eso lo resuelve internamente). De ésta forma, en ésta capa de abstracción devolvemos siempre la info de la misma manera y siempre devolvemos una promesa con el resultado.

### Analizando el código

Antes que nada, sabemos que para las llamadas necesitamos dos cosas: la `api_key` y la base url del servicio del cual consumiremos:

```javascript
const BASE_URL = process.env.REACT_APP_MOVIE_URL
const API_KEY = process.env.REACT_APP_MOVIE_API_KEY
```

Luego definimos el método get (que usaremos para las llamadas HTTP con el método GET) y mergeamos las opciones recibidas con las opciones por defecto. Luego definimos `args` como un array vacío, ahí irán los argumentos que mandaremos en el request.

```javascript
export async function get(endpoint, options = {}) {
  const defaultOptions = {
    language: languages.ES,
    page: 1,
    include_adult: false
  }
  const allOptions = { ...defaultOptions, ...options }
  const args = []
}
```

Nota: Para mergear las defaultOptions con las options pasadas por parámetro, usamos "object destructuring". Esto funciona así, por ejemplo supongamos que tenemos dos objetos:

```javascript
const obj1 = { a: 1, b: 2 }
const obj2 = { c: 3, d: 4 }
```

Podemos "mergear" esos dos objetos en un tercero con todos los atributos:

```javascript
const obj3 = {
  ...obj1,
  ...obj2
}
// obj3 -> { a: 1, b: 2, c:3, d:4 }
```

También es de utilidad cuando queremos obtener un clon de un objeto reemplazando un atributo específico:

```javascript
const person = {
  name: 'Jorge Pelongo',
  address: 'Sarasa 1234',
  phone: '112223333'
}
...
const updatedPerson = {
  ...person,
  phone: '221113333'
}
```
Continuando con el módulo, lo próximo que necesitamos hacer es juntar todas las opciones en un formato que podamos enviar al endpoint:

```javascript
  Object.keys(allOptions).forEach(key => {
    args.push(`${key}=${allOptions[key]}`)
  })
```

Vamos por partes:
- `Object.keys(obj)` devuelve un array de keys de un objeto determinado, por ejemplo:
```javascript
const obj1 = { a: 1, b: 2, c: 3 }

console.log(Object.keys(obj1)) // se imprime: ['a', 'b', 'c']
```

Entonces, para cada opción, la agregamos a nuestro array de `args`, entonces `args` quedaría como:

```
[
  'language=ES-es',
  'page=1',
  'include_adult=false'
]
```

Luego con la función `join(separator)` concatenamos cada item usando lo que haya en `separator`, entonces:

```javascript
console.log(args.join('&')) --> "languate=ES-es&page=1&include_adult=false"
```

## `services/`

Acá tenemos un nivel más de abstracción, y son las funciones que deberían ser llamadas desde los componentes finales.
Para el ejemplo de obtener los géneros, por qué no llamamos al `get` de `utils/http` directamente desde el componente?
Bueno, ésto tiene varias ventajas:

- Desde el componente podemos querer mostrar información obtenida desde dos endpoints diferentes y que éste los reciba en un solo objeto fácilmente manejable por la UI, entonces por ejemplo, supongamos que queremos obtener una peli y además los datos del productor para mostrarlos en pantalla, pero en los datos de la peli recibimos solamente un productorId, el cual tenemos que obtener desde otro endpoints. Entonces, tendríamos algo así:

```javascript
// services/movie.js
import { get } from '../utils/http'

export async function getMovie(movieId) {
  const movie = await get(`movies/${movieId}`)
  const producers = await get('movies/${movieId}/producers')
  return {
    ...movie,
    producers
  }
}
```

> Nota: En éste caso, primero se obtiene la película, y después se obtienen los productores.
> Como ya tenemos el movieId que necesitamos para ambas, ésto podría hacerse en paralelo.
> Eso lo vamos a ver más adelante :)

Entonces, desde el componente, simplemente llamamos a ese servicio:

```javascript
import React from 'react'

// ...

export const MyComponent = ({ movieId }) => {
  useEffect(() => {
    const fetchMovie = async () => {
      setMovie(await getMovie(movieId))
    }
    fetchMovie()
  }, [])
}
```
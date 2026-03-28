# Actividad MongoDB Parte A

## Ejercicio 1

Construye en MongoDB la colección o las colecciones necesarias, para representar los
siguientes datos, correspondientes a las Bandas de músicos jóvenes de la Ciudad de Buenos
Aires:

### Comandos

Selecciona (o crea) la base de datos `music`.

```js
use music;
```

Elimina todos los documentos existentes en la colección `bands` para partir de cero.

```js
db.bands.deleteMany({});
```

Inserta los 12 artistas con sus respectivos datos: nombre, género, estilo, fecha de registro, discografía, barrio y cantidad de integrantes.

```js
db.bands.insertMany([
  {
    artist_name: "ver k bitch",
    genre: "instrumental",
    style: null,
    registration_date: new Date("2018-01-20"),
    albums: [
      { title: "dios agujero negro", year: 2008 },
      { title: "apichonados", year: 2007 },
      { title: "meridiano", year: 2006 },
      { title: "causalidades", year: 2005 },
      { title: "planeta esmeralda", year: 2001 },
    ],
    neighborhood: "versalles",
    members: 1,
  },
  {
    artist_name: "trotamundos",
    genre: "indie",
    style: null,
    registration_date: new Date("2017-11-30"),
    albums: [{ title: "hecho bolita", year: 2014 }],
    neighborhood: "villa luro",
    members: 4,
  },
  {
    artist_name: "efecto alfons",
    genre: "rock",
    style: "power trio",
    registration_date: new Date("2017-11-27"),
    albums: [{ title: "efecto alfons", year: 2000 }],
    neighborhood: "barracas",
    members: 3,
  },
  {
    artist_name: "efecto alfons",
    genre: "rock",
    style: "power trio",
    registration_date: new Date("2017-11-06"),
    albums: [{ title: "efecto alfons", year: 1995 }],
    neighborhood: "barracas",
    members: 3,
  },
  {
    artist_name: "marcelo giullitti",
    genre: "soloist",
    style: null,
    registration_date: new Date("2017-11-26"),
    albums: [],
    neighborhood: "agronomia",
    members: 1,
  },
  {
    artist_name: "afterlife",
    genre: "rock",
    style: "alternative rock",
    registration_date: new Date("2017-11-14"),
    albums: [],
    neighborhood: "balvanera",
    members: 5,
  },
  {
    artist_name: "virginia ferreyra",
    genre: "rock",
    style: "rock pop",
    registration_date: new Date("2017-11-14"),
    albums: [],
    neighborhood: "villa del parque",
    members: 1,
  },
  {
    artist_name: "lmv",
    genre: "pop",
    style: null,
    registration_date: new Date("2017-11-10"),
    albums: [],
    neighborhood: "la lucila",
    members: 6,
  },
  {
    artist_name: "tantas preguntas",
    genre: "punk",
    style: "punk rock",
    registration_date: new Date("2017-10-27"),
    albums: [
      { title: "despues de todo", year: 2006 },
      { title: "libre albedrio", year: 2006 },
    ],
    neighborhood: "moreno",
    members: 3,
  },
  {
    artist_name: "tal vez de paso",
    genre: "pop",
    style: "pop rock",
    registration_date: new Date("2017-10-26"),
    albums: [],
    neighborhood: "puerto madero",
    members: 4,
  },
  {
    artist_name: "la surtida foclk",
    genre: "folklore",
    style: null,
    registration_date: new Date("2017-10-25"),
    albums: [],
    neighborhood: "berazategui",
    members: 7,
  },
  {
    artist_name: "jaydee m",
    genre: "hip hop / rap",
    style: null,
    registration_date: new Date("2017-10-24"),
    albums: [],
    neighborhood: "barracas",
    members: 1,
  },
]);
```

## Ejercicio 2

Crear los comandos que permitan obtener los siguientes resultados:

1. Todas las bandas en orden creciente de acuerdo al número de integrantes.
2. Las dos bandas con mayor número de integrantes.
3. Suma un integrante más a todas las bandas.
4. Bandas cuyo género es Rock.
5. Bandas que han lanzado disco en el año 2006.
6. Cantidad de Bandas en el barrio Barracas.

### Comandos

1. Todas las bandas en orden creciente de acuerdo al número de integrantes. [ref](https://www.mongodb.com/es/docs/atlas/atlas-search/sort/#behavior)

```js
db.bands.find().sort({ members: 1 });
```

2. Las dos bandas con mayor número de integrantes. [ref](https://www.mongodb.com/es/docs/manual/reference/operator/aggregation/limit/)

```js
db.bands.find().sort({ members: -1 }).limit(2);
```

3. Suma un integrante más a todas las bandas. [ref](https://www.mongodb.com/es/docs/manual/reference/method/db.collection.updateMany/#update-with-an-update-operator-expressions-document)

```js
db.bands.updateMany({}, { $inc: { members: 1 } });
```

4. Bandas cuyo género es Rock. [ref](https://www.mongodb.com/es/docs/manual/reference/operator/query/eq/#mongodb-query-op.-eq)

```js
db.bands.find({ genre: "rock" });
```

5. Bandas que han lanzado disco en el año 2006. [ref](https://www.mongodb.com/es/docs/manual/reference/operator/query/elemMatch/#example-1)

```js
db.bands.find({ "albums.year": 2006 });
```

6. Cantidad de Bandas en el barrio Barracas. [ref](https://www.mongodb.com/es/docs/manual/reference/command/count/)

```js
db.bands.find({neighborhood: "barracas"}).count();
```

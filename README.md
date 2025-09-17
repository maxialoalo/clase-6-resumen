# Clase 6 – Sequelize, Modelos, Rutas, Controladores y Middleware

---
## Repasamos:
## 🔹 Configuración inicial con Sequelize

1. Creamos y configuramos un proyecto con **Sequelize** y **sequelize-cli**.  
2. Configuramos la base de datos **SQLite**.

```bash
npm install sequelize sqlite3
npm install --save-dev sequelize-cli
npx sequelize-cli init
````

Esto genera la estructura:

```
config/       → Configuración de la base de datos (development, test, production)
models/       → Modelos de la base de datos
migrations/   → Cambios de la base de datos (crear tablas, modificar columnas)
seeders/      → Datos iniciales para la base de datos
```

---

## 🔹 Creación de modelos con Sequelize

Generamos un modelo ejemplo “Serie”:

```bash
npx sequelize-cli model:generate --name Serie --attributes nombre:string,temporadas:integer,estado:string
```

Esto genera:

* `models/Serie.js` → definición del modelo
* `migrations/xxxx-create-serie.js` → migración para crear la tabla

### Estructura del modelo

```js
const { Model, DataTypes } = require('sequelize');

class Serie extends Model {
  static associate(models) {
    // Definir relaciones con otros modelos
    // Ejemplo: Serie.hasMany(Episodio)
    // Relaciones posibles: 1 a 1, 1 a N, N a N
  }
}

Serie.init(
  {
    nombre: {
      type: DataTypes.STRING,
      allowNull: false,   // No puede ser nulo
      unique: true        // Cada nombre debe ser único
    },
    temporadas: {
      type: DataTypes.INTEGER,
      allowNull: false
    },
    estado: {
      type: DataTypes.ENUM('en emision', 'finalizada', 'cancelada'),
      defaultValue: 'en emision' // Valor por defecto si no se pasa
    }
  },
  {
    sequelize, 
    modelName: 'Serie' // Nombre de la tabla
  }
);

module.exports = Serie;
```

> **Notas:**
>
> * `ENUM` restringe los valores posibles a `'en emision'`, `'finalizada'` o `'cancelada'`.
> * `defaultValue` establece un valor inicial.
> * El `ENUM` permite `null`, solo valida cuando se pasa un valor.

---

## 🔹 Conexión con la base de datos

En `models/index.js`, Sequelize crea:

* Objeto `db` con todos los modelos
* Conexión a la base de datos según `config/config.json`

Archivo principal `index.js`:

```js
const express = require('express');
const db = require('./db/models'); // Importa el objeto con todos los modelos

const app = express();
app.use(express.json()); // Permite que Express entienda JSON en el body

const port = 3000;

app.listen(port, async () => {
  console.log(`Servidor corriendo en puerto ${port}`);
  await db.sequelize.sync(); // Sincroniza modelos con la base de datos
});
```

---

## 🔹 Rutas y Controladores

**Estructura recomendada:**

```
routes/      → Endpoints de la API
controllers/ → Lógica que se ejecuta en cada endpoint
middlewares/ → Validaciones o filtros antes de llegar a los controladores
```

### Rutas `routes/serieRoutes.js`

```js
const express = require('express');
const router = express.Router();
const serieController = require('../controllers/serieController');
const { validarIdParams, validarCreateSerie } = require('../middlewares/validateSerie');

// Endpoints
router.get('/', serieController.obtenerSeries); // Listar todas las series
router.get('/:id', validarIdParams, serieController.obtenerSerie); // Obtener serie por ID con validación
router.post('/', validarCreateSerie, serieController.crearSerie); // Crear serie con validación

module.exports = router;
```

> Cada tabla debería tener su propia ruta para mantener el proyecto modular y ordenado.

---

### Controlador `controllers/serieController.js`

```js
const { Serie } = require('../db/models');

// Obtener todas las series
const obtenerSeries = async (req, res) => {
  try {
    const series = await Serie.findAll(); // Trae todas las series
    res.status(200).json(series);
  } catch (error) {
    res.status(500).json({ message: 'Error al obtener las series' });
  }
};

// Obtener serie por ID
const obtenerSerie = async (req, res) => {
  try {
    const id = req.params.id;
    const serie = await Serie.findByPk(id); // Devuelve null si no existe
    if (!serie) return res.status(404).json({ message: 'Serie no encontrada' });
    res.status(200).json(serie);
  } catch (error) {
    res.status(500).json({ message: 'Error al obtener la serie' });
  }
};

// Crear nueva serie
const crearSerie = async (req, res) => {
  try {
    const { nombre, temporadas, estado } = req.body;
    const serie = await Serie.create({ nombre, temporadas, estado });
    res.status(201).json(serie);
  } catch (error) {
    res.status(500).json({ message: 'Error al crear la serie' });
  }
};

module.exports = { obtenerSeries, obtenerSerie, crearSerie };
```

---
##Temas nuevos

## 🔹 Middleware

Un **middleware** es una función que se ejecuta **antes o después del controlador**.

Puede:

* Validar datos
* Filtrar solicitudes
* Modificar `req` o `res`
* Manejar errores
* Decidir si continuar el flujo o detenerlo (con `next()`)

```js
const middleware = (req, res, next) => {
  console.log('Middleware ejecutado');
  // next() indica que todo está correcto y pasa al siguiente middleware o controlador
  next(); 
}

app.use(middleware); // Se ejecuta en todas las rutas
```

> En rutas específicas:

```js
router.get('/:id', validarIdParams, serieController.obtenerSerie);
```

> El orden importa: primero se ejecuta el primer middleware, luego el siguiente y así sucesivamente.

---

## 🔹 Validación con Joi

**Instalación:**

```bash
npm i joi
```

## 🔹 ¿Qué es Joi?

**Joi** es una biblioteca de **Node.js** que se usa para **validar datos** de forma sencilla y estructurada.

Se utiliza para:

- Verificar que los datos obligatorios estén presentes.  
- Comprobar que los datos tengan el tipo correcto (string, número, boolean, etc.).  
- Asegurarse de que los valores cumplan reglas específicas (mínimo, máximo, formato, longitud, etc.).  
- Normalizar datos, por ejemplo eliminar espacios extra con `.trim()` o establecer valores por defecto.  

El flujo típico es:

1. Definir un **esquema** que describe cómo deben ser los datos.  
2. Validar los datos recibidos (por ejemplo, de `req.body`) contra ese esquema.  
3. Joi devuelve un **error** si los datos no cumplen el esquema o el **valor normalizado** si son correctos.  

> Esto ayuda a que los controladores reciban datos seguros y consistentes, y permite centralizar las reglas de validación fuera del código de negocio.

**Ejemplo de esquema:**

```js
const Joi = require('joi');

const schema = Joi.object({
  nombre: Joi.string().min(3).required(),
  edad: Joi.number().integer().min(18).required(),
});

const datos = { nombre: 'Ana', edad: 25 };
const { error, value } = schema.validate(datos);

if (error) console.log('Error de validación:', error.details[0].message);
else console.log('Datos válidos:', value);
```

---

### Middleware de validación `middlewares/validateSerie.js`

```js
const Joi = require('joi');

// Validación de parámetros por ID
const idParamsSchema = Joi.object({
  id: Joi.number().integer().positive().required()
});

const validarIdParams = (req, res, next) => {
  const { error } = idParamsSchema.validate(req.params);
  if (error) return res.status(400).json({ message: error.details }); // Detiene la ejecución si hay error
  next(); // Continúa al siguiente middleware o controlador
};

// Validación para creación de Serie
const ESTADOS = ['en emision', 'finalizada', 'cancelada'];

const createSerieSchema = Joi.object({
  nombre: Joi.string().min(2).trim().required(), // trim elimina espacios al inicio y fin
  temporadas: Joi.number().integer().min(1).required(),
  estado: Joi.string().valid(...ESTADOS).default('en emision') // Valor por defecto
});

const validarCreateSerie = (req, res, next) => {
  const { error, value } = createSerieSchema.validate(req.body); // Validamos body
  if (error) return res.status(400).json({ message: error.details }); // Detiene la ejecución si hay error

  req.body = value; // Reemplaza body original por el normalizado/corregido
  next(); // Continúa al controlador
};

module.exports = { validarIdParams, validarCreateSerie };
```

En rutas:

```js
router.get('/:id', validarIdParams, serieController.obtenerSerie);
router.post('/', validarCreateSerie, serieController.crearSerie);
```

> `req.body = value` sirve para **normalizar datos**, por ejemplo si el usuario pone `" ARROW "` el `.trim()` lo convierte en `"ARROW"` antes de guardarlo.

---

## 🔹 Flujo general con middleware

1. La solicitud llega al servidor.
2. Pasa por cada middleware en orden.
3. Cada middleware decide:

   * Continuar el flujo con `next()`
   * Detener el flujo y responder un error.
4. Finalmente llega al controlador si todo está correcto.

---

## 🔹 Resumen de conceptos clave

* **Modelos** → Representan tablas en la base de datos.
* **Migraciones** → Guardan los cambios en la base de datos y permiten versionarlas.
* **Controladores** → Contienen la lógica para cada endpoint.
* **Rutas** → Definen endpoints de la API y su controlador correspondiente.
* **Middleware** → Funciones intermedias para validar, filtrar, modificar o manejar errores.
* **Joi** → Librería para validar datos de forma estructurada.
* **next()** → Permite pasar al siguiente middleware o controlador si todo está correcto.
* **ENUM** → Limita los valores posibles de un campo.
* **defaultValue** → Define un valor inicial si no se pasa ninguno.


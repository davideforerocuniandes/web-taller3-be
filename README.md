# Taller 3 — NestJS + MongoDB - David Elias Forero Cobos - 202310499 - de.foreroc1@uniandes.edu.co

## Preguntas de lectura — GUIDE.md (Activity 1)

---

### 1. In `car.entity.ts`: why does `nombre` have `unique: true` but `modelo` does not?

Porque `nombre` es el campo que identifica a cada carro de forma unica, no deberia haber dos carros con el mismo nombre en la base de datos. Por eso se le pone `unique: true` y `index: true`, asi MongoDB crea un indice unico que rechaza duplicados (lanza error 11000 si se intenta).

`modelo` no tiene esa restriccion porque varios carros pueden tener el mismo modelo. Por ejemplo, pueden haber varios carros del modelo "Sedan" o "SUV" y eso es totalmente valido. No tendria sentido restringirlo.

---

### 2. In `cars.service.ts`: which methods have `try/catch` and why not all of them?

Los metodos que tienen try/catch son `create` y `update`. Estos son los unicos que escriben datos en la base de datos y por lo tanto pueden violar la restriccion `unique` del campo `nombre`, lo que genera el error 11000 de MongoDB.

`findAll`, `findOne` y `remove` no tienen try/catch porque:
- `findAll` solo lee todos los documentos, no puede causar un error de constraint
- `findOne` valida el id manualmente y lanza excepciones controladas (BadRequest, NotFound), no necesita try/catch
- `remove` usa `deleteOne` que no puede violar constraints unique

Basicamente el try/catch solo se pone donde puede saltar un error de MongoDB que necesitemos convertir en una respuesta HTTP adecuada.

---

### 3. In `cars.service.ts`: what would happen if `Logger` was called without the `'Cars'` argument?

El `Logger` de NestJS acepta un argumento opcional que es el "contexto" o nombre que aparece en los logs entre corchetes. Si se llama `new Logger()` sin el argumento `'Cars'`, los logs funcionarian igual pero no tendrian la etiqueta `[Cars]` al inicio del mensaje.

Esto haria mas dificil identificar de donde viene cada log en la consola, sobre todo cuando hay varios modulos (Cars, Bikes, Pilots) logueando al mismo tiempo. Sin el contexto seria algo como `LOG error message` en vez de `LOG [Cars] error message`, y no sabrias cual servicio genero el error.

---

### 4. In `cars.module.ts`: what happens if you forget to import `CarsModule` in `AppModule`?

Si no se importa `CarsModule` en `AppModule`, la app arranca sin ningun error. NestJS simplemente no registra ese modulo ni sus rutas. Los endpoints `/api/cars` no existirian.

Cuando alguien haga una peticion GET a `/api/cars`, el servidor devolveria un **404 Not Found** con `"Cannot GET /api/cars"`. El error no aparece al inicio sino hasta que alguien intenta usar esas rutas, lo cual puede ser confuso si no sabes que se te olvido importar el modulo.

---

### 5. In `cars.controller.ts`: why does only the DELETE endpoint use `ParseMongoIdPipe`?

Solo el DELETE usa `ParseMongoIdPipe` porque es el unico endpoint donde el servicio no valida el id internamente. Si miramos el metodo `remove` en el service, este va directo a `deleteOne({ _id: id })` sin llamar a `isValidObjectId()` primero. Entonces necesita que algo valide el id antes de que llegue al service, y para eso se usa el pipe en el controller.

Los otros endpoints que reciben id (GET por id, PATCH) llaman a `findOne()` internamente, y `findOne` ya tiene su propia validacion con `isValidObjectId(id)`. Entonces no necesitan el pipe porque el service se encarga.

Se podria poner el pipe en todos los endpoints que reciben id para ser mas consistente, pero el codigo actual funciona porque cada camino tiene al menos una validacion del id.

---

## Preguntas de validacion — TASKS.md

---

### Question 1 — Read `cars/entities/car.entity.ts`. The `nombre` field has `@Prop({ unique: true, index: true })`. A student creates a car with `nombre: "McQueen"` (uppercase). Then tries to create another with `nombre: "mcqueen"` (lowercase). Does MongoDB consider them duplicates? Now find the line in `cars.service.ts` that directly affects this behavior. What does that line do exactly, and which method is it in? What is the consequence of that line on the `unique` constraint?

No, MongoDB por defecto no los consideraria duplicados porque la comparacion de unique es case-sensitive, o sea que "McQueen" y "mcqueen" serian dos valores distintos para Mongo.

Pero en el codigo esto no pasa gracias a la linea 42 de `cars.service.ts`, dentro del metodo `create`:

```typescript
createCarDto.nombre = createCarDto.nombre.toLowerCase();
```

Esa linea convierte el nombre a minusculas antes de guardarlo en la base de datos. Entonces si alguien manda "McQueen", se guarda como "mcqueen". Si despues manda "mcqueen", tambien se intenta guardar como "mcqueen" y ahi si MongoDB lanza el error 11000 porque ya existe un documento con ese nombre. Basicamente esa linea hace que la restriccion unique funcione sin importar como escriba el usuario las mayusculas.

---

### Question 2 — In `cars.service.ts`, the `findOne` method validates the ID with `isValidObjectId(id)` inside the service. But the `remove` method uses `ParseMongoIdPipe` in the controller. Why do both validations exist? What would happen if `findOne` did not have the `isValidObjectId` check and received `"abc"` as an id? What if `remove` did not use `ParseMongoIdPipe` and received `"abc"` as an id? What HTTP response would the client receive in each case, and why are they different?

Las dos validaciones existen porque son estrategias distintas aplicadas en momentos diferentes del ciclo de vida de la peticion.

Si `findOne` no tuviera el chequeo `isValidObjectId` y le llega "abc", Mongoose intentaria hacer `findById("abc")` y lanzaria un error tipo CastError porque "abc" no tiene formato de ObjectId. Como ese error no esta manejado con try/catch en findOne, NestJS lo atraparia con el exception filter global y devolveria un **500 Internal Server Error**, lo cual no es bueno porque el problema es del cliente, no del servidor.

Si `remove` no usara `ParseMongoIdPipe` y le llega "abc", el id llegaria directo al servicio. En el metodo remove se hace `deleteOne({ _id: "abc" })` y Mongoose tambien lanzaria un CastError por el formato invalido. Como tampoco hay try/catch en remove, devolveria un **500 Internal Server Error**.

La diferencia es que el Pipe se ejecuta antes de que el request llegue al controller, en la etapa de Pipes del ciclo de vida. Si el id es invalido, el Pipe lanza un BadRequestException (400) y el controller ni se entera. En cambio, la validacion en el service se ejecuta mas tarde, cuando ya se esta procesando la logica de negocio. Las dos sirven para lo mismo pero el pipe es mas limpio porque corta el flujo antes.

---

### Question 3 — Look at the `create` method in `cars.service.ts`. It has a `try/catch` block. The `findAll` method has none. Why does `create` need `try/catch` but `findAll` does not? What type of database error can `create` throw that `findAll` would never throw? If you remove the `try/catch` from `create` and MongoDB throws error 11000, what HTTP status would the client receive — 400, 500, or something else? Reason through this by reading the code.

`create` necesita try/catch porque al insertar un documento puede ocurrir el error 11000 de MongoDB, que se lanza cuando se viola una restriccion `unique`. Por ejemplo, si ya existe un carro con nombre "mcqueen" y se intenta crear otro con el mismo nombre, Mongo lanza ese error.

`findAll` simplemente ejecuta un `find()` que devuelve todos los documentos. No hay manera de que eso viole una constraint unique ni genere un error de ese tipo, porque solo esta leyendo datos, no escribiendo. No tiene sentido ponerle try/catch.

Si se quita el try/catch de `create` y MongoDB lanza el error 11000, ese error no seria capturado por nadie en el servicio. Subiria por el stack hasta llegar al exception filter global de NestJS. Como es un error que NestJS no reconoce (no es una HttpException), lo trataria como un error inesperado y devolveria un **500 Internal Server Error**. Eso es malo porque el error realmente es culpa del cliente (envio un nombre duplicado), entonces deberia ser un 400, no un 500. Por eso el try/catch con `handleException` convierte ese error 11000 en un BadRequestException (400).

---

### Question 4 — Read the `update` method in `cars.service.ts`. The code merges `car.toJSON()` with `...updateCarDto` via spread instead of calling `findById(id)` again after the update. How many database queries does this method make in total (excluding error paths)? Can there be a difference between what the API returns and what is actually stored in MongoDB? Name one concrete scenario where that difference would cause a problem.

El metodo hace **2 consultas** a la base de datos en el flujo normal:
1. `findOne(id)` que internamente hace `findById(id)` para buscar el carro
2. `car.updateOne(updateCarDto)` para actualizar el documento

Despues hace el merge con el spread `{ ...car.toJSON(), ...updateCarDto }` en memoria, sin volver a consultar la base de datos.

Si, puede haber diferencia entre lo que la API devuelve y lo que realmente quedo guardado en MongoDB. El spread simplemente pone los valores nuevos encima de los viejos en un objeto JavaScript, pero no verifica que MongoDB haya guardado exactamente eso.

Un escenario concreto: si el schema de Mongoose tiene algun middleware (pre-save hook) o un setter que transforma el valor antes de guardarlo, lo que se guarda en Mongo seria diferente a lo que esta en updateCarDto. Por ejemplo, si hubiera un hook que trunca el campo `frase` a 50 caracteres, la API devolveria la frase completa (porque el spread usa el DTO original) pero en la base de datos estaria truncada. El cliente pensaria que se guardo completa pero no es asi.

Otro caso mas simple: si dos usuarios hacen update al mismo documento al mismo tiempo, el spread del primero podria devolver datos que el segundo ya sobreescribio.

---

### Question 5 — `app.module.ts` uses `MongooseModule.forRootAsync` instead of `MongooseModule.forRoot`. If you changed the code to `MongooseModule.forRoot(process.env.MONGODB_URL || 'mongodb://localhost:27017/nest-cars')`, what is the problem with this version? At what exact moment does JavaScript evaluate the expression `process.env.MONGODB_URL`? Why does `forRootAsync` with `useFactory` solve that problem?

El problema es que `process.env.MONGODB_URL` se evalua en el momento en que JavaScript carga el archivo del modulo, o sea cuando hace el `import`. En ese instante, el `ConfigModule` todavia no ha corrido porque NestJS aun no termino de inicializar los modulos. Entonces `process.env.MONGODB_URL` seria `undefined` porque el archivo `.env` no se ha leido todavia.

Con `forRoot`, JavaScript evalua la expresion inmediatamente al cargar el modulo. Si `MONGODB_URL` no existe en ese momento, el resultado seria el fallback `'mongodb://localhost:27017/nest-cars'`. Esto funcionaria en local con Docker, pero si un estudiante esta usando MongoDB Atlas con la URL en el `.env`, la app se conectaria a localhost en vez de Atlas, y fallaria o se conectaria a la base equivocada.

`forRootAsync` con `useFactory` soluciona esto porque el factory es una funcion que se ejecuta despues, cuando NestJS ya inicializo todos los modulos que estan antes en el array de imports. Como `ConfigModule.forRoot()` esta primero, para cuando el factory se ejecuta, las variables de entorno ya estan cargadas y `process.env.MONGODB_URL` tiene el valor correcto del `.env`.

---

### Question 6 — Check `cars.module.ts`. The `Car` schema is registered with `MongooseModule.forFeature`. Now check `app.module.ts` — `CarsModule` is in the `imports` array. A student forgets to import `CarsModule` in `AppModule` but leaves everything else the same. Describe what happens when the app starts. Is there an error? Does it appear at startup or on the first request? A second student does import `CarsModule` in `AppModule` but forgets `MongooseModule.forFeature` inside `CarsModule`. What error occurs now, and which file would you look at to diagnose it?

**Primer caso** — se olvida de importar `CarsModule` en `AppModule`:

La app arranca sin errores. NestJS simplemente no registra el modulo de cars, entonces los endpoints `/api/cars` no existen. Si alguien hace una peticion a `/api/cars`, recibe un **404 Not Found** con el mensaje `Cannot GET /api/cars`. El error no aparece al iniciar sino cuando se hace la primera peticion, porque NestJS no sabe que esa ruta deberia existir.

**Segundo caso** — importa `CarsModule` pero olvida `MongooseModule.forFeature` dentro de `CarsModule`:

Aca si hay un error al arrancar la app. Cuando NestJS intenta crear el `CarsService`, necesita inyectar el modelo de Car (por el `@InjectModel(Car.name)`), pero como no se registro el modelo con `forFeature`, el sistema de dependencias no lo encuentra. El error seria algo como:

```
Nest can't resolve dependencies of the CarsService (?). Please make sure that the argument CarModel at index [0] is available in the CarsModule context.
```

Para diagnosticarlo miraria `cars.module.ts` y verificaria que tiene el `MongooseModule.forFeature` con el schema de Car.

---

### Question 7 — Read the `remove` method in the service. This method does not call `findOne(id)` first — it goes straight to `deleteOne`. What is the advantage of this approach over calling `findOne` before deleting? The DELETE endpoint uses `ParseMongoIdPipe`, so `id` always arrives as a valid ObjectId format. Under what exact condition can `deletedCount` still be `0`?

La ventaja de ir directo a `deleteOne` sin llamar a `findOne` primero es que ahorra una consulta a la base de datos. Si llamara a `findOne` antes, haria dos queries: una para buscar y otra para borrar. Con `deleteOne` directo hace una sola query que intenta borrar y con el `deletedCount` sabe si se borro algo o no. Es mas eficiente.

Ademas, entre el `findOne` y el `delete` podria pasar que otro request borre el mismo documento (race condition), haciendo que el delete falle despues de haber confirmado que existia.

Sobre cuando `deletedCount` puede ser 0: como el `ParseMongoIdPipe` ya valido que el id tiene formato valido de ObjectId (24 caracteres hexadecimales), el unico caso en que `deletedCount` es 0 es cuando el id tiene formato valido pero no existe ningun documento con ese `_id` en la base de datos. Por ejemplo, `507f1f77bcf86cd799439011` es un ObjectId valido pero si no hay ningun carro con ese id, `deleteOne` devuelve `deletedCount: 0`.

---

### Question 8 — Look at `parse-mongo-id.pipe.ts`. The pipe implements `PipeTransform` and has `@Injectable()`. If a student moves the pipe logic directly into the service instead of using it as a pipe (removing `@Injectable()` and not using it in the controller), what architectural advantage is lost? At what point in the request lifecycle does the pipe execute, compared to if the same validation were in the service? Now, what happens if the pipe is used as `@Param('id', ParseMongoIdPipe)` but `@Injectable()` is removed from the pipe? Can NestJS still instantiate the pipe?

Si se mueve la logica del pipe al service se pierde la ventaja de validar temprano en el ciclo de vida del request. El pipe se ejecuta en la etapa de **Pipes/Decorators**, que es antes de que el controller ejecute el metodo. Si el id es invalido, la excepcion se lanza ahi y el controller nunca se ejecuta. La validacion en el service se ejecuta mas tarde, cuando ya paso por el controller y se esta en la logica de negocio.

La ventaja arquitectonica principal es la reutilizacion. El pipe se puede usar en cualquier controller y endpoint con solo agregarlo como parametro del decorador `@Param`. Si la logica esta en el service, hay que repetirla en cada service que necesite validar un ObjectId, violando el principio DRY. Ademas es mas limpio porque separa la validacion de entrada (responsabilidad del pipe) de la logica de negocio (responsabilidad del service).

Si se usa el pipe con `@Param('id', ParseMongoIdPipe)` pero se le quita el `@Injectable()`, en este caso **si funciona** porque NestJS puede instanciar la clase directamente cuando se pasa como referencia de clase en el decorador `@Param`. El `@Injectable()` es necesario cuando se quiere que NestJS lo inyecte a traves de dependency injection (por ejemplo si el pipe tuviera otras dependencias en su constructor). Sin `@Injectable()` y sin dependencias, NestJS puede hacer `new ParseMongoIdPipe()` sin problemas.

---

### Question 9 — In `main.ts` these three lines appear in order: `app.setGlobalPrefix('api')`, `app.enableCors()`, `app.useGlobalPipes(...)`. A teammate reorders the code and places `app.useGlobalPipes(...)` as the first line after `NestFactory.create(AppModule)`, before `setGlobalPrefix` and `enableCors`. Does the app behavior change? Why or why not? Second scenario: another teammate moves `app.enableCors()` to after `app.listen()`. Does that affect anything? Explain the exact moment at which `enableCors` must be registered for it to work correctly.

**Primer escenario** — mover `useGlobalPipes` antes de `setGlobalPrefix` y `enableCors`:

No, el comportamiento de la app **no cambia**. Estas tres lineas son configuraciones que se registran en la aplicacion antes de que empiece a escuchar peticiones (antes del `app.listen()`). No importa el orden entre ellas porque todas se aplican antes de que llegue cualquier request. El prefix, el CORS y los pipes se configuran internamente y se usan cuando la app ya esta corriendo. No hay dependencia de orden entre ellos.

**Segundo escenario** — mover `enableCors()` despues de `app.listen()`:

Si, esto **si afecta**. `app.listen()` es el momento en que el servidor HTTP empieza a aceptar conexiones. Los middlewares de CORS deben estar registrados antes de ese momento porque se configuran en el servidor HTTP subyacente (Express por defecto). Si se pone despues de `listen()`, el servidor ya esta corriendo sin la configuracion de CORS. Las peticiones que vengan del navegador desde otro dominio serian bloqueadas por la politica de same-origin del navegador, porque el servidor no enviaria los headers de CORS (`Access-Control-Allow-Origin`, etc.). Basicamente, toda configuracion de la app debe ir antes de `app.listen()` para que funcione correctamente.

# API Zoológico

API REST para gestionar los animales de un zoológico: registro de usuarios con contraseña cifrada y CRUD de animales (nombre, edad y tipo) guardados en MongoDB.

Proyecto académico — Fundación Universitaria Konrad Lorenz.

## Tecnologías

Node.js · Express · MongoDB (Mongoose) · bcrypt · CORS · dotenv · nodemon

## Cómo correrlo

```bash
git clone https://github.com/EinllelHomez/APIZOOLOGICO.git
cd APIZOOLOGICO
npm install
cp .env.example .env   # poner PORT y MONGO_URI
npm run dev
```

Servidor en `http://localhost:4040`.

## Endpoints

| Método | Ruta | Qué hace |
|---|---|---|
| POST | `/api/signup` | Registra un usuario (la clave se guarda cifrada con bcrypt) |
| POST | `/api/login` | Valida usuario y clave |
| POST | `/api/animals` | Crea un animal |
| GET | `/api/animals` | Lista los animales |
| GET | `/api/animals/:id` | Consulta un animal |
| PUT | `/api/animals/:id` | Actualiza un animal |
| DELETE | `/api/animals/:id` | Elimina un animal |

Ejemplo de cuerpo para crear un animal:

```json
{ "nombre": "Simba", "edad": 4, "tipo": "León" }
```

## Capturas

<!-- Agrega aquí una captura de Postman con las peticiones funcionando -->
# APIZOOLOGICO

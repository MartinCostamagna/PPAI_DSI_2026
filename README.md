# PPAI DSI 2026 — Recepción de Bolsín

Este proyecto tiene dos partes:

| Parte | Carpeta | Tecnología | URL |
| :--- | :--- | :--- | :--- |
| Back end | `ppai_back_end/` | NestJS + TypeORM | http://localhost:3000 |
| Front end | `PPAI_Front_End/` | Angular 20 | http://localhost:4200 |
| Base de datos | `ppai_back_end/compose.yaml` | PostgreSQL 17 (Docker) | `localhost:5432` |

## Requisitos

- [Node.js](https://nodejs.org/) 20 o superior, con npm
- [Docker](https://docs.docker.com/get-docker/) con Docker Compose
- El puerto `5432` libre, porque ahí se publica Postgres. Si ya tenés un Postgres local corriendo, frenalo antes.

## 1. Instalar dependencias (solo la primera vez)

Cada carpeta tiene su propio `package.json`, así que hay que instalar en las tres:

```bash
# desde la raíz del repo
npm install                              # concurrently, para levantar todo junto
npm install --prefix ppai_back_end
npm install --prefix PPAI_Front_End
```

## 2. Levantar la base de datos (siempre)

Antes de levantar la app, **sea cual sea la forma que elijas en el paso 4**, tiene que estar corriendo el contenedor de Postgres. Se levanta desde la carpeta del back:

```bash
cd ppai_back_end
docker compose up -d
```

Esto crea el contenedor `ppai_db` con usuario, contraseña y base `ppai`. Los datos se guardan en el volumen `ppai_db_data`, así que sobreviven a reinicios.

Para comprobar que está corriendo:

```bash
docker ps --filter name=ppai_db
```

> Como el contenedor tiene `restart: unless-stopped`, vuelve a arrancar solo cuando se inicia Docker. Si lo frenaste a mano con `docker compose stop` o `down`, hay que volver a ejecutar `docker compose up -d`.

## 3. Cargar los datos de prueba (la primera vez)

Con el contenedor ya levantado, desde `ppai_back_end/`:

```bash
npm run seed
```

El seed **borra y vuelve a crear todas las tablas**, y después carga comisiones médicas, empleados, usuarios, remitos y bolsines de ejemplo. Lo podés volver a correr cuando quieras dejar la base en su estado inicial.

## 4. Levantar la aplicación

Elegí una de las dos opciones.

### Opción A: todo junto desde la raíz

```bash
# desde la raíz del repo
npm start
```

Usa `concurrently` para levantar el back (en modo watch) y el front en la misma terminal. También se pueden levantar por separado desde la raíz:

```bash
npm run backend    # equivale a: npm run start:dev en ppai_back_end
npm run frontend   # equivale a: npm run start en PPAI_Front_End
```

### Opción B: back y front por separado

En una terminal:

```bash
cd ppai_back_end
npm run start:dev
```

En otra terminal:

```bash
cd PPAI_Front_End
npm start
```

Con cualquiera de las dos opciones, abrí http://localhost:4200 en el navegador.

## 5. Ingresar al sistema

Todos los usuarios que crea el seed tienen la contraseña **`1234`**:

| Usuario | Empleado | Comisión médica |
| :--- | :--- | :--- |
| `jperez` | Juan Pérez | CM Córdoba |
| `ldiaz` | Laura Díaz | CM Córdoba |
| `agomez` | Ana Gómez | CM Rosario |
| `cruiz` | Carlos Ruiz | CM Rosario |
| `msilva` | Marta Silva | CM Mendoza |
| `pluna` | Pedro Luna | CM Mendoza |

## Resumen rápido

```bash
# primera vez
npm install && npm install --prefix ppai_back_end && npm install --prefix PPAI_Front_End
cd ppai_back_end && docker compose up -d && npm run seed && cd ..

# cada vez que trabajes
(cd ppai_back_end && docker compose up -d)
npm start
```

## Configuración

El back se conecta a la base con estas variables de entorno. Si no las definís, usa los valores por defecto, que coinciden con `compose.yaml`:

| Variable | Por defecto |
| :--- | :--- |
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_USER` | `ppai` |
| `DB_PASSWORD` | `ppai` |
| `DB_NAME` | `ppai` |
| `PORT` (puerto del back) | `3000` |

El front tiene la URL del back fija en `http://localhost:3000`, y el back solo acepta peticiones (CORS) desde `http://localhost:4200`. Si cambiás alguno de los dos puertos, hay que actualizar los servicios de `PPAI_Front_End/src/app/services/` y `ppai_back_end/src/main.ts`.

## Detener todo

```bash
# Ctrl+C en la terminal donde corren el back y el front
cd ppai_back_end
docker compose stop      # frena el contenedor y mantiene los datos
```

# 💄 TechGear Beauty

**TechGear Beauty** es una tienda web de maquillaje y productos de belleza donde los usuarios pueden explorar un catálogo, consultar las características de cada producto, gestionar su cuenta y realizar pedidos de forma sencilla.

El proyecto separa la interfaz web de los servicios de datos mediante una arquitectura basada en **Django**, **FastAPI** y **MongoDB**.

## 🌐 Demo en vivo

👉 **[techgear2.vercel.app](https://techgear2.vercel.app/)**

---

## 📌 Tabla de contenido

- [Descripción del proyecto](#-descripción-del-proyecto)
- [Características principales](#-características-principales)
- [Tecnologías utilizadas](#-tecnologías-utilizadas)
- [Arquitectura](#-arquitectura)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Instalación y configuración](#-instalación-y-configuración)
- [Ejecución local](#-ejecución-local)
- [Variables de entorno](#-variables-de-entorno)
- [Imágenes de productos](#-imágenes-de-productos)
- [Despliegue en Vercel](#-despliegue-en-vercel)
- [Documentación de la API](#-documentación-de-la-api)
- [Roles de usuario](#-roles-de-usuario)
- [Autora](#-autora)

---

## 📝 Descripción del proyecto

TechGear Beauty es una plataforma de comercio electrónico enfocada en la venta de maquillaje y productos de belleza. Su objetivo es ofrecer una experiencia de compra intuitiva: los clientes pueden consultar productos, conocer su disponibilidad, realizar pedidos y revisar su historial de compras.

Además, incluye un panel de administración para gestionar el catálogo y una API REST que centraliza las operaciones de productos, usuarios y pedidos.

## ✨ Características principales

| | Característica | Detalle |
|---|---|---|
| 🛍️ | **Catálogo de productos** | Nombre, descripción, categoría, precio, existencias e imagen. |
| 🔎 | **Filtros por categoría** | Encuentra productos según su clasificación. |
| 📦 | **Control de inventario** | Identifica productos disponibles y agotados. |
| 👤 | **Gestión de usuarios** | Registro e inicio de sesión. |
| 🛒 | **Carrito por sesión** | Agrega productos, ajusta cantidades o quita artículos antes de confirmar. El carrito se conserva al iniciar sesión. |
| 📋 | **Gestión de pedidos** | Confirma pedidos con la cuenta autenticada y valida el stock al comprar. |
| 💰 | **Cálculo de totales** | Calcula automáticamente el valor de cada pedido. |
| 🕘 | **Historial de compras** | Consulta los pedidos realizados desde *Ver mis pedidos*. |
| ⚙️ | **Panel de administración** | Crea, edita y elimina productos. |
| 🔄 | **Actualización de existencias** | Descuenta unidades automáticamente al realizar pedidos. |

## 🧰 Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **Python** | Lenguaje principal del backend. |
| **Django** | Páginas web, vistas y navegación. |
| **FastAPI** | Servicios y API REST. |
| **MongoDB** | Base de datos NoSQL. |
| **HTML / CSS / JavaScript** | Estructura, estilos e interactividad de la interfaz. |
| **Vercel + Vercel Blob** | Despliegue y almacenamiento de imágenes en producción. |

## 🏗️ Arquitectura

El sistema se divide en tres componentes principales:

```
┌─────────────┐   HTTP + API_KEY   ┌─────────────┐        ┌──────────────┐
│   Django    │ ─────────────────▶ │   FastAPI   │ ─────▶ │   MongoDB    │
│ (interfaz)  │ ◀───────────────── │ (API REST)  │ ◀───── │ (datos)      │
└─────────────┘                    └─────────────┘        └──────────────┘
```

### 1. Django – Aplicación web
Se encarga de la interfaz gráfica y la interacción con los usuarios.

- Mostrar el catálogo de productos.
- Gestionar registro e inicio de sesión.
- Permitir la navegación por la tienda.
- Mostrar los pedidos de cada cliente.
- Proporcionar el panel de administración.

### 2. FastAPI – Servicios REST
Procesa las solicitudes y gestiona las operaciones del sistema.

- Consultar, registrar, actualizar y eliminar productos.
- Gestionar usuarios.
- Crear y consultar pedidos, y actualizar su estado.
- Controlar las existencias.

### 3. MongoDB – Base de datos
Colecciones principales:

- `productos`: información del catálogo.
- `usuarios`: información de las cuentas.
- `pedidos`: artículos, cantidades, totales y estados.

## 📁 Estructura del proyecto

```text
TechGear-Beauty/
│
├── techgear_api/              # Servicio FastAPI
│   ├── app/
│   │   └── main.py
│   ├── requirements.txt
│   ├── vercel.json
│   ├── .python-version
│   └── .env.example
│
├── techgear_web/              # Aplicación Django
│   ├── manage.py
│   ├── static/
│   ├── media/productos/       # Imágenes subidas (solo desarrollo)
│   ├── requirements.txt
│   ├── vercel.json
│   ├── .python-version
│   └── .env.example
│
├── .gitignore
└── README.md
```

> Esta estructura es de referencia; puede variar ligeramente según la organización real de las carpetas.

---

## 🚀 Instalación y configuración

### Requisitos previos

- Python 3.10 o superior
- MongoDB (local o en Atlas)
- Git
- pip

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd TechGear-Beauty
```

### 2. Crear un entorno virtual para cada servicio

**Windows**
```bash
python -m venv techgear_api\.venv
python -m venv techgear_web\.venv
```

**Linux / macOS**
```bash
python3 -m venv techgear_api/.venv
python3 -m venv techgear_web/.venv
```

### 3. Instalar las dependencias

**Windows**
```bash
techgear_api\.venv\Scripts\python -m pip install -r techgear_api\requirements.txt
techgear_web\.venv\Scripts\python -m pip install -r techgear_web\requirements.txt
```

**Linux / macOS**
```bash
techgear_api/.venv/bin/python -m pip install -r techgear_api/requirements.txt
techgear_web/.venv/bin/python -m pip install -r techgear_web/requirements.txt
```

### 4. Configurar MongoDB y variables de entorno

Verifica que MongoDB esté instalado y en funcionamiento, y crea los archivos `.env` descritos en [Variables de entorno](#-variables-de-entorno).

> ⚠️ **Nunca** subas credenciales, contraseñas ni archivos `.env` al repositorio.

---

## ▶️ Ejecución local

El proyecto usa **dos servicios independientes** que deben correr en puertos distintos.

**Terminal 1 – FastAPI** (puerto 8000)

```bash
cd techgear_api
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
uvicorn app.main:app --reload --port 8000
```

API disponible en: http://127.0.0.1:8000

**Terminal 2 – Django** (puerto 8001)

```bash
cd techgear_web
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
python manage.py runserver 8001
```

Aplicación web disponible en: http://127.0.0.1:8001

## 🔐 Variables de entorno

**`techgear_api/.env`**

```env
MONGODB_URI=mongodb://localhost:27017/
MONGODB_DB=techgear_beauty
API_KEY=una_clave_aleatoria
JWT_SECRET=un_secreto_aleatorio_distinto
```

**`techgear_web/.env`**

```env
API_URL=http://127.0.0.1:8000
API_KEY=una_clave_aleatoria
SECRET_KEY=clave_secreta_de_django
DEBUG=True
```

> 🔑 El valor de `API_KEY` **debe ser idéntico** en ambos archivos.
> Usa los `.env.example` de cada servicio como referencia.

## 🖼️ Imágenes de productos

- Al crear un producto desde la web se sube una imagen **JPG, PNG o WebP de hasta 4 MB** (el límite deja espacio para el multipart dentro del límite de solicitud de Vercel).
- **Desarrollo:** las imágenes se guardan en `techgear_web/media/productos/`.
- **Producción:** se guardan en un almacén público de **Vercel Blob** y MongoDB conserva la URL permanente.
- Las cuatro imágenes actuales del catálogo se incluyen como archivos estáticos del proyecto, por lo que también se sirven desde el CDN de Vercel.
- La creación de productos requiere iniciar sesión con una **cuenta administradora**.

**Administración desde el catálogo:** una cuenta administradora puede marcar uno o varios productos. *Editar seleccionado* se habilita con exactamente un producto; *Eliminar seleccionados* permite eliminar varios tras confirmar. El menú muestra el total de productos, incluso al filtrar por categoría.

**Créditos de imágenes:** las fotos actuales (Maquillaje, Paleta y cosméticos, Cuidado facial y Perfume) son fotografías reales obtenidas de [Unsplash](https://unsplash.com/license) y guardadas localmente. Son imágenes de referencia: confirma que correspondan a la marca y presentación exactas de cada producto antes de usarlas para venderlo.

---

## ☁️ Despliegue en Vercel

La aplicación está desplegada en **[techgear2.vercel.app](https://techgear2.vercel.app/)**.

Consta de dos servicios independientes: importa el mismo repositorio en **dos proyectos de Vercel** y configura sus directorios raíz:

| Proyecto | Directorio raíz |
|---|---|
| Web Django | `techgear_web` |
| API FastAPI | `techgear_api` |

Cada servicio incluye su propio `vercel.json`, `.python-version` y `requirements.txt`. Usa **Python 3.13**, compatible con el runtime de Vercel. Configura las variables como *Production*, *Preview* y *Development* según corresponda.

### Variables del proyecto API

| Variable | Descripción |
|---|---|
| `MONGODB_URI` | URI de MongoDB Atlas accesible desde internet (no uses `localhost`). |
| `MONGODB_DB` | Nombre de la base de datos, por ejemplo `techgear`. |
| `API_KEY` | Clave aleatoria compartida con el proyecto web. |
| `JWT_SECRET` | Secreto aleatorio independiente para firmar tokens. |
| `JWT_EXPIRE_MINUTES` | Opcional; por defecto `60`. |

### Variables del proyecto web

| Variable | Descripción |
|---|---|
| `DEBUG` | `False` en producción. |
| `SECRET_KEY` | Clave Django aleatoria y privada. |
| `API_URL` | URL HTTPS pública del proyecto API, por ejemplo `https://tu-api.vercel.app`. |
| `API_KEY` | El mismo valor configurado en la API. |
| `ALLOWED_HOSTS` | `.vercel.app` y cualquier dominio personalizado. |
| `CSRF_TRUSTED_ORIGINS` | Origen HTTPS de Vercel y dominio personalizado, separados por comas. |

### Pasos recomendados

1. En **Storage** del proyecto web, crea un almacén **Vercel Blob de acceso público** y conéctalo al proyecto. Vercel proporcionará las credenciales al runtime.
2. En **MongoDB Atlas**, habilita el acceso de red para las funciones de Vercel y crea un usuario con permisos sobre la base de datos de la tienda.
3. **Importa los datos locales a Atlas** antes de cambiar `MONGODB_URI`: los productos, usuarios y pedidos locales no se copian automáticamente al desplegar.
4. Despliega ambos proyectos después de configurar las variables y Blob.
5. Verifica el despliegue:
   - `https://tu-api.vercel.app/health` → debe indicar MongoDB conectado.
   - `https://tu-api.vercel.app/docs` → documentación de la API.
   - La página del catálogo en la web.

> No agregues secretos ni archivos `.env` al repositorio. Reemplaza todos los valores de ejemplo por valores reales en el panel de Vercel.

---

## 📚 Documentación de la API

FastAPI genera documentación interactiva para consultar y probar los servicios.

| Ruta | Descripción | Local |
|---|---|---|
| `/docs` | Documentación interactiva (Swagger UI) | http://127.0.0.1:8000/docs |
| `/health` | Estado del servicio y de la conexión a MongoDB | http://127.0.0.1:8000/health |

## 👥 Roles de usuario

| Rol | Permisos |
|---|---|
| **Cliente** | Consultar productos, registrarse, iniciar sesión, agregar al carrito, realizar pedidos (con dirección de envío) y consultar su historial. |
| **Administrador** | Gestionar el catálogo: crear, editar y eliminar productos, y administrar precios y existencias. |

## 🎯 Objetivo del proyecto

Desarrollar una plataforma de comercio electrónico que integre tecnologías modernas de desarrollo backend, permitiendo gestionar productos, usuarios, inventario y pedidos mediante una arquitectura que separa la aplicación web, los servicios API y la base de datos.

## 👩‍💻 Autora

**Isabella Zambrano**

- Proyecto: TechGear Beauty
- Tecnologías principales: Python, Django, FastAPI y MongoDB
- Demo: [techgear2.vercel.app](https://techgear2.vercel.app/)

---

⭐ Si este proyecto te resulta interesante, no olvides darle una estrella al repositorio.

# Recetario de la chocolatería

Aplicación web para guardar las recetas de la chocolatería con sus ingredientes en gramos, calcular cuántas unidades rinde cada una y saber cuánto necesitas de cada ingrediente para las unidades que quieras producir. Se puede instalar en el celular como una app, con su propio icono.

## Archivos del proyecto

Todos van juntos en la carpeta principal del repositorio, sin subcarpetas:

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La aplicación completa |
| `manifest.webmanifest` | Nombre, colores e iconos para instalarla como app |
| `sw.js` | Hace que abra aunque no haya internet |
| `icon-192.png`, `icon-512.png` | Icono de la app |
| `icon-maskable-512.png` | Icono para Android (se ajusta a círculo, cuadrado, etc.) |
| `apple-touch-icon.png` | Icono para iPhone |
| `favicon-32.png`, `favicon-64.png` | Icono de la pestaña del navegador |
| `README.md` | Este archivo |

## Paso a paso para publicarla en GitHub

Es gratis y no necesitas instalar nada. Lo más cómodo es hacerlo desde un computador, pero también se puede desde el celular.

### 1. Crear el repositorio

1. Entra a [github.com](https://github.com) e inicia sesión (o crea tu cuenta gratis).
2. Toca el botón **+** de arriba a la derecha y elige **New repository**.
3. En **Repository name** escribe `recetario-chocolateria`.
4. Deja marcada la opción **Public** (con repositorios privados GitHub Pages no es gratis).
5. No marques ninguna casilla de abajo (ni README ni .gitignore).
6. Toca **Create repository**.

### 2. Subir los archivos

1. En la página del repositorio nuevo, toca el enlace **uploading an existing file**.
2. Sube los 10 archivos de la lista de arriba. Desde un computador, descomprime el ZIP y arrastra todos los archivos de la carpeta. Desde el celular, toca **choose your files** y selecciona los 10 de una vez.
3. Baja hasta **Commit changes** y toca el botón verde.

### 3. Activar la publicación

1. Entra a la pestaña **Settings** del repositorio.
2. En el menú de la izquierda elige **Pages**.
3. En **Source** elige **Deploy from a branch**.
4. En **Branch** elige `main` y la carpeta `/ (root)`, y toca **Save**.

### 4. Abrir la aplicación

1. Espera uno o dos minutos y recarga la página de **Settings → Pages**.
2. Arriba aparecerá "Your site is live at…" con tu dirección. Será parecida a:
   `https://TU-USUARIO.github.io/recetario-chocolateria/`
3. Ábrela y guárdala en favoritos.

### 5. Instalarla en el celular con su icono

- **Android (Chrome):** abre la dirección, toca el menú de los tres puntos y elige **Instalar aplicación** (o **Agregar a la pantalla principal**).
- **iPhone (Safari):** abre la dirección, toca el botón **Compartir** y elige **Añadir a pantalla de inicio**.

Camila puede hacer lo mismo en su celular con la misma dirección.

## Importante: dónde se guardan las recetas

Las recetas se guardan en el navegador de cada dispositivo. Esto significa:

- Cada persona y cada celular ven solo las recetas que crearon ahí.
- Si se borran los datos del navegador, o se desinstala la app, se pierden las recetas.
- Abrir la dirección en el navegador y abrirla como app instalada pueden guardar recetas por separado.

Para que Juan y Camila vean las mismas recetas habría que conectar una base de datos. Es un paso aparte.

## Cómo actualizar la aplicación

1. Entra al repositorio y toca el archivo que quieras cambiar (por ejemplo `index.html`).
2. Toca el icono del lápiz (**Edit**) o, para reemplazarlo por uno nuevo, vuelve a subirlo con **Add file → Upload files** usando el mismo nombre.
3. Toca **Commit changes**. En uno o dos minutos la dirección muestra la versión nueva.

## Cambiar el máximo por tanda

En `index.html`, busca la línea `const MAXG = 3500;` y cambia el número (está en gramos).

## Si ya subiste la carpeta `.github` de la versión anterior

Ya no hace falta. Bórrala del repositorio (abre el archivo `.github/workflows/pages.yml`, toca el icono de la papelera y confirma) para que no aparezca un aviso de error en la pestaña **Actions**.

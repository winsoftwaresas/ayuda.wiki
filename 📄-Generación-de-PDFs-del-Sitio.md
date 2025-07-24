Este script automatiza la creación de documentos PDF a partir del contenido publicado en el sitio web de ayuda, **ayuda.winsoftware.com.co**. Esto elimina la necesidad de que cada usuario genere los PDFs individualmente desde su navegador.

## ⚙️ Prerrequisitos  

* `Node.js` y `npm`: Asegúrate de tener Node.js y npm instalados en tu sistema.
* `Puppeteer`: Este script utiliza Puppeteer, una biblioteca de Node.js que proporciona una API de alto nivel para controlar Chrome o Chromium a través del protocolo DevTools.
* `js-yaml` y `fs-extra`: Estas dependencias se utilizan para leer archivos de configuración YAML y para operaciones de sistema de archivos extendidas.

## 🤖 Funcionalidad del Script  

El script `generate-pdfs.js` realiza las siguientes tareas:

1. Obtiene la versión y configuración del sitio  
Lee el archivo `_config.yml` para obtener la versión del sitio, el título y el nombre de la compañía. Esto se utiliza para organizar los PDFs y para la información de encabezado y pie de página en los documentos generados.

2. Genera PDFs individuales  

* Itera a través de los archivos HTML ubicados en el directorio docs/docs.
* Para cada archivo HTML (excluyendo aquellos que contienen _00 en su nombre de archivo), navega a la URL correspondiente en el servidor local (`http://localhost:4000`).
* Utiliza Puppeteer para "imprimir" cada página a un archivo PDF individual.
* Configura el diseño del PDF, incluyendo márgenes, tamaño de página (A4) y la visualización de un encabezado y pie de página personalizados que incluyen el título del manual, el título del documento, la versión del sitio, el nombre de la compañía y la numeración de página.
* Oculta la barra de navegación del sitio ([data-uk-sticky]) en el PDF generado para una vista más limpia.

> [!NOTE]
> Los PDFs individuales se guardan temporalmente en un directorio `pdf_tmp/vX.X` (donde `X.X` es la versión del sitio).

3. Unifica los PDFs generados  

Después de generar todos los PDFs individuales, utiliza la biblioteca pdf-lib para fusionarlos en un único documento PDF maestro.

> [!NOTE]
> El archivo PDF unificado se nombra `AM - vX.X.pdf` y se guarda en el directorio `pdf/vX.X`.

4. Organiza los archivos: Mueve todos los PDFs individuales de la carpeta temporal (`pdf_tmp/vX.X`) a la carpeta final (`pdf/vX.X`), manteniendo los PDFs organizados por versión del sitio.

## 🚀 Cómo y Cuándo Ejecutar el Script  

Para generar los PDFs del sitio, sigue los siguientes pasos:

1. Ingresa al proyecto en VSCode:

Abre el proyecto en Visual Studio Code.

2. Inicia el servidor local de Jekyll:

Abre la terminal en VSCode (`Ctrl + ñ`).

3. Invoca el siguiente comando para iniciar el proyecto local de Jekyll:

```Bash
bundle exec jekyll serve
```
> [!IMPORTANT]
> Asegúrate de que el servidor local esté en funcionamiento en `http://localhost:4000` antes de proceder al siguiente paso.

4. Inicia el proceso de creación de PDFs:

Abre una nueva terminal en VSCode (`Ctrl + Shift + ñ`).

5. Invoca el siguiente comando para iniciar el proceso de creación de PDFs. Este comando está configurado en el archivo `package.json` del proyecto para ejecutar el script `generate-pdfs.js`:

```Bash
npm run pdf
```

5. Verificación:

Espera a que el proceso culmine. La consola mostrará mensajes de progreso indicando la generación de cada PDF y la unificación final.

Una vez completado, verifica los archivos generados en el directorio `pdf/`.

> [!TIP]
> Ten presente que se genera un directorio exclusivo para cada versión del sitio (por ejemplo, `pdf/v1.0`, `pdf/v1.1`, etc.). La versión se establece en el archivo `_config.yml`.

De igual manera, se crea un archivo final con todo el contenido del manual en el directorio `pdf/AM - v[#].pdf`. Este archivo lo puedes compartir con los usuarios, ya que contiene todo el sitio consolidado en un único PDF.

## 🗂️ Estructura de Directorios Resultante
Después de la ejecución exitosa del script, la estructura de directorios pdf se verá similar a esto:
```
pdf/
└── vX.X/
    ├── archivo1.html.pdf
    ├── archivo2.html.pdf
    ├── ...
    └── AM - vX.X.pdf (Este es el PDF unificado de todo el manual)
```
Donde `vX.X` representa la versión actual del sitio obtenida de `_config.yml`.
OncoNube: Guía de Instalación y Puesta en Marcha

¡Felicidades por crear esta herramienta! Esta guía te llevará paso a paso para conectar todo y publicarlo en GitHub.

Paso 1: Configurar la Base de Datos (Google Sheet)

Aquí es donde se guardarán todos los registros.

Crea la Hoja de Cálculo:

Ve a sheets.google.com y crea una nueva hoja de cálculo.

Ponle un nombre, por ejemplo: "Datos OncoNube".

Obtén el ID de la Hoja:

Mira la URL en tu navegador. Será algo como:

https://docs.google.com/spreadsheets/d/1aBcDeFgHiJkLmNoPqRsTuVwXyZ_12345abcdefg/edit

Copia la parte larga del medio (la que está en negrita). Ese es tu SHEET_ID. Guárdalo en un bloc de notas.

Crea las Pestañas (Hojas):

En la parte inferior, verás "Hoja 1". Haz clic derecho y cámbiale el nombre a RegistroSintomas.

Haz clic en el "+" para añadir otra hoja. Cámbiale el nombre a RegistroQuimio.

Importante: Los nombres deben ser exactamente iguales (mayúsculas y minúsculas).

Añade los Encabezados (Primera Fila):

En la pestaña RegistroSintomas, escribe en la primera fila (Fila 1):

A1: Timestamp

B1: IDPaciente

C1: Fecha

D1: Sintoma

E1: Intensidad

F1: Notas

En la pestaña RegistroQuimio, escribe en la primera fila (Fila 1):

A1: Timestamp

B1: IDPaciente

C1: Fecha

D1: Ciclo

E1: Notas

¡Tu base de datos está lista!

Paso 2: Configurar el Backend (Google Apps Script)

Este será el "cerebro" que conecta tu app con la Google Sheet.

Crea el Script:

Ve a script.google.com y haz clic en "Nuevo proyecto".

Ponle un nombre, por ej: "Backend OncoNube".

Pega el Código:

Borra todo el código que aparece por defecto (function myFunction() { ... }).

Copia todo el contenido del archivo google_apps_script.gs y pégalo allí.

Conecta el Script a la Hoja:

En la línea 5, reemplaza 'TU_ID_DE_GOOGLE_SHEET_AQUI' con el SHEET_ID que copiaste en el Paso 1.

Guarda el proyecto (clic en el ícono de disquete).

Publica (Implementa) el Script:

En la esquina superior derecha, haz clic en el botón azul "Implementar" (Deploy).

Selecciona "Nueva implementación" (New deployment).

Haz clic en el ícono de engranaje (junto a "Seleccionar tipo") y elige "Aplicación web" (Web app).

En la descripción, escribe "v1".

En "Ejecutar como", déjalo en "Yo (tu email)".

En "Quién tiene acceso", selecciona "Cualquier usuario" (Anyone). ¡Esto es crucial para que la app funcione!

Haz clic en "Implementar".

Autoriza los Permisos:

Google te pedirá permiso para que el script pueda editar tus hojas.

Haz clic en "Autorizar acceso".

Elige tu cuenta de Google.

Verás una advertencia de "Google no ha verificado esta aplicación". Es normal. Haz clic en "Configuración avanzada" (Advanced) y luego en "Ir a Backend OncoNube (no seguro)" (Go to...).

Revisa los permisos y haz clic en "Permitir".

Obtén la URL del Backend:

¡Felicidades! Se ha implementado. Verás una ventana con la "URL de la aplicación web".

Copia esta URL. Es tu GOOGLE_SCRIPT_URL. Guárdala en tu bloc de notas.

Paso 3: Configurar el Frontend (HTML)

Ahora conectaremos la aplicación visible con tu backend.

Abre index.html:

Abre el archivo index.html con cualquier editor de texto (Bloc de notas, VSCode, etc.).

Pega la URL del Backend:

Busca la línea (aproximadamente la 288) que dice:

const GOOGLE_SCRIPT_URL = 'TU_URL_DE_APPS_SCRIPT_AQUI';

Reemplaza 'TU_URL_DE_APPS_SCRIPT_AQUI' con la URL de la aplicación web que copiaste en el Paso 2.

Guarda el archivo index.html.

Paso 4: Subir a GitHub

¡Ya estás listo para publicar tu proyecto!

Crea un Repositorio:

Ve a github.com e inicia sesión.

Haz clic en el "+" en la esquina superior derecha y selecciona "New repository".

Dale un nombre (ej: "app-onconube").

Puedes hacerlo "Público" (Public) para que cualquiera lo vea o "Privado" (Private).

Haz clic en "Create repository".

Sube tus Archivos:

En la página de tu nuevo repositorio, haz clic en el enlace "uploading an existing file" (subir un archivo existente).

Arrastra y suelta (o selecciona) los TRES archivos en esa ventana:

index.html (el que modificaste en el Paso 3)

logo onconeo.png (tu archivo de logo)

README.md (este mismo archivo de instrucciones, ¡es buena práctica!)

Escribe un mensaje en "Commit changes", como "Versión inicial de la app".

Haz clic en el botón verde "Commit changes".

¡Listo! Tus archivos ya están en GitHub.

(Opcional) Publicar la App como un Sitio Web (GitHub Pages)

Si quieres que tu index.html sea un sitio web público que los pacientes puedan visitar:

En tu repositorio de GitHub, ve a la pestaña "Settings" (Configuración).

En el menú de la izquierda, haz clic en "Pages".

Bajo "Branch", selecciona main (o master si ese es tu nombre de rama).

Deja la carpeta como /root y haz clic en "Save".

Espera unos minutos. GitHub te dará un enlace (ej: https://tu-usuario.github.io/app-onconube/) donde tu aplicación estará en vivo y funcionando.
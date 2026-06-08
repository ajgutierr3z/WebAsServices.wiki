Esta página te ayudará a instalar y usar Composer en Windows, especialmente si trabajas con XAMPP. Aquí encontrarás todo lo necesario para evitar errores comunes.

## ¿Qué es Composer?
Composer es el gestor de dependencias para PHP. Sirve para:

- Declarar las librerías que necesita tu proyecto (ej. webonyx/graphql-php).
- Descargarlas automáticamente y mantenerlas actualizadas.
- Cargarlas sin hacer require manuales (autoloading).

Sin Composer, tendrías que buscar, descargar y copiar librerías a mano, y luego enlazar decenas de archivos. Con Composer solo necesitas un archivo (composer.json) y un comando.

## Requisitos previos
- PHP instalado y funcionando en la terminal.
- Si usas XAMPP, ya tienes PHP. Solo hay que indicarle a Windows dónde está.

# Instalación de Composer en Windows paso a paso

## Asegurar de que PHP está en el PATH

El PATH es una lista de carpetas donde Windows busca programas cuando escribes un comando. Necesitamos que php sea reconocido en cualquier lugar.

- Abre el Panel de Control → Sistema → Configuración avanzada del sistema → Variables de entorno.
- En Variables del sistema, busca la variable Path y haz clic en Editar.
- Agrega una nueva entrada con la ruta a la carpeta php de XAMPP. Normalmente es: ```C:\xampp\php``` (si instalaste XAMPP en otra unidad, ajústalo).
- Haz clic en Aceptar en todas las ventanas.
- Verifica abriendo una nueva terminal (CMD o PowerShell) y escribiendo: ```php -v```

Deberías ver la versión de PHP (ej. PHP 8.2.12). Si dice 'php' no se reconoce..., repite el paso anterior y reinicia la terminal.

# Habilita las extensiones necesarias en ```php.ini```
Composer necesita ciertas extensiones de PHP. Para habilitarlas:
- Ve a ```C:\xampp\php\``` y abre el archivo ```php.ini``` con un editor (puede ser el Bloc de notas, pero usa uno avanzado como Notepad++ o VS Code).
- Busca las siguientes líneas y elimina el punto y coma ; al inicio de cada una (si lo tienen):
```
extension=curl
extension=openssl
extension=mbstring
extension=zip
```
- Guarda el archivo y cierra.

# Descarga e instala Composer

- Ve a https://getcomposer.org/download/ y descarga Composer-Setup.exe.
- Ejecuta el instalador.
- En la pantalla "**PHP executable**", el instalador suele detectar automáticamente la ruta de PHP (ej. C:\xampp\php\php.exe). Si no, búscala manualmente.
- Marca la opción **"Add to system PATH"** (muy importante).
- Sigue el resto con las opciones por defecto.

# Verifica la instalación

Cierra tu terminal actual, abre una nueva y escribe
```composer --version``` 

Se deberá de mostrar algo como **Composer version 2.8.4**, ¡listo!

# Uso básico de Composer

## Inicializar un proyecto

Dentro de la carpeta de tu proyecto (donde tendrás tu código), ejecuta:

``` composer init ```

Te hará algunas preguntas (puedes aceptar todo con Enter). Esto crea un archivo ```composer.json```

## Instalar una librería (ej. GraphQL)

```
composer require webonyx/graphql-php
```

### ¿Qué pasa?

- Composer descarga la librería dentro de la carpeta vendor/.
- Crea/actualiza composer.json y composer.lock.
- Genera el autoloader en vendor/autoload.php.

# Usar la librería en tu código

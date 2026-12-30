# MCP Android

MCP Android te deja ver y manejar un teléfono Android desde el PC, y automatizar pruebas de apps y de páginas web. También se conecta con Claude, que puede hacer las pruebas por ti.

**[Descargar MCP Android para Windows](https://github.com/Arnulfodg/productos/releases/latest/download/MCP-Android-portable-windows.zip)**

## Qué puedes hacer

- **Ver y controlar el teléfono en vivo**, por cable o por WiFi (Android 11 o posterior).
- **Enviar archivos al teléfono** arrastrándolos al visor, e instalar APK.
- **Grabar un recorrido y repetirlo** como prueba automática, sin IA. Sirve para apps de Android y para páginas web.
- **Pedir pruebas en lenguaje natural** con Claude, OpenAI, Gemini u otros proveedores, usando tu propia API key.
- **Probar una web en varios tamaños:** pantalla completa, tableta o móvil. Cada prueba se repite con el tamaño con el que se grabó.
- **Guardar evidencias:** capturas, videos y reportes HTML.
- **Llevar tus pruebas a otro equipo** con exportar e importar. Las contraseñas no van en el archivo.

## Qué necesitas

- Microsoft Edge o Google Chrome.
- Internet la primera vez: el programa descarga ADB (unos 7 MB) directamente de Google.
- Para Android, un teléfono con la depuración USB o inalámbrica activada.

## Primer uso

1. Extrae todo el ZIP.
2. Elige cómo usarlo:
   - **Sin instalar:** doble clic en `Abrir visor.bat`.
   - **Instalado:** doble clic en `mcp-android.exe`. Crea el acceso directo y lo conecta con Claude Code si lo tienes. No pide permisos de administrador.
3. En el teléfono, activa **Opciones de desarrollador › Depuración USB**, conéctalo y acepta el aviso.

Para probar una página web no necesitas teléfono: pulsa **🌐 Web**, pega el enlace y elige **Abrir**.

## Enviar archivos al teléfono

Arrastra uno o varios archivos al visor, o pulsa **Enviar archivo**. Se copian a la carpeta **Descargas** del teléfono, sin reemplazar los que ya existen.

Si es un `.apk`, elige **Instalar** o **Solo copiar**. Las carpetas no se pueden enviar: arrastra los archivos que contienen.

Disponible desde la versión 0.11.0.

## Crear una prueba sin IA

1. En la pestaña **🧪 Pruebas**, pulsa **⏺ Grabar flujo** y haz el recorrido desde el visor.
2. Pulsa **✔ Comprobar un texto** para indicar qué debe aparecer.
3. Pulsa **■ Terminar y guardar**. Después la repites con **▶ Ejecutar**.

### Comprobar que un formulario rechaza un dato

1. Mientras grabas, escribe el dato incorrecto y envía el formulario.
2. Pulsa **✔ Comprobar un campo**, haz clic en el campo y elige **Debe ser inválido**.

La prueba pasa si la página rechaza el dato y falla si lo acepta. Si una web solo cambia el color del borde, sin marcar el campo como erróneo, comprueba el texto del error con **✔ Comprobar un texto**.

## Usarlo con Claude Desktop

1. En el visor, pulsa **Claude** y después **Conectar**.
2. Sal de Claude Desktop (clic derecho en su icono junto al reloj › **Salir**) y vuelve a abrirlo.

Mientras está conectado, Claude Desktop inicia MCP Android en segundo plano cada vez que se abre. Si no quieres que lo haga, pulsa **Desconectar**.

**Si Claude Desktop te abre varias ventanas del visor**, tienes la versión 0.11.0 o una anterior: actualiza a la última.

## Usarlo con Claude Code sin instalar

```
claude mcp add --scope user android -- "C:\ruta\mcp-android.exe"
```

Abre antes `Abrir visor.bat` una vez, para que se descargue ADB.

## Actualizar

Cuando hay una versión nueva, el visor te avisa al abrirse. Pulsa **Actualizar** para descargarla, cierra MCP Android y reemplaza los archivos de la carpeta por los del ZIP nuevo. Tus pruebas se conservan.

El aviso existe desde la versión 0.10.0. Si tienes una anterior, descarga la última a mano.

## Licencia

Pulsa **🔑** en el visor para ver los días que te quedan o solicitar una licencia.

ADB (Android SDK Platform-Tools) es de Google y se rige por [sus condiciones](https://developer.android.com/studio/releases/platform-tools).

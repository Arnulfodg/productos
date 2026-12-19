# Productos de midesmis

Herramientas de escritorio para equipos de QA. Son portables: se descargan, se extraen y se abren. Funcionan en Windows 10 y 11 de 64 bits.

<!-- versiones -->
| Producto | Versión | Descarga para Windows | Guía |
|---|---|---|---|
| **Testia** | 1.4.0 | [Descargar Testia](https://github.com/Arnulfodg/productos/releases/latest/download/Testia-portable-windows.zip) | [Cómo se usa](testia/README.md) |
| **MCP Android** | 0.10.2 | [Descargar MCP Android](https://github.com/Arnulfodg/productos/releases/latest/download/MCP-Android-portable-windows.zip) | [Cómo se usa](mcp-android/README.md) |
<!-- /versiones -->

Los enlaces descargan siempre la última versión.

## Cómo empezar

1. Descarga el ZIP del producto.
2. Extrae **todo** el contenido en una carpeta tuya.
3. Abre `LEEME.txt`: explica en pocos pasos cómo usarlo.

**Si aparece «Windows protegió su PC»**, elige *Más información › Ejecutar de todas formas*. Pasa porque los programas todavía no tienen firma digital. Si tienes activado el Control inteligente de aplicaciones, Windows puede bloquearlos sin darte esa opción.

## Prueba gratis y licencia

Cada producto empieza con una prueba gratis que se activa sola al abrirlo con internet. Después necesitas una licencia anual por equipo:

1. Abre la pantalla de licencia del programa y copia el ID de tu equipo.
2. Envíalo a [midesmis@gmail.com](mailto:midesmis@gmail.com).
3. Cuando te confirmemos, pulsa **Comprobar ahora**. La licencia llega sola.

Para validar la licencia, el programa envía el ID del equipo, su nombre, el sistema operativo y la versión. El servidor anota además el país de la conexión.

## Versiones nuevas

Los programas consultan en GitHub si hay una versión más nueva y te avisan. No descargan ni instalan nada por su cuenta: tú decides cuándo actualizar.

## Comprobar la descarga

Compara la suma del ZIP con la de `SHA256SUMS.txt`, en la [última publicación](https://github.com/Arnulfodg/productos/releases/latest):

```powershell
Get-FileHash .\Testia-portable-windows.zip -Algorithm SHA256
```

## Derechos

Copyright (c) 2026 Arnulfo Degracia (midesmis). Todos los derechos reservados. Estos programas son propietarios: este repositorio solo distribuye los ejecutables, no el código fuente.

**Soporte:** [midesmis@gmail.com](mailto:midesmis@gmail.com)

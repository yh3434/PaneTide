<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="../guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <a href="../guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <b>Español</b></p>

<img width="100%" alt="PaneTide · Arrastra, suelta y divide la pantalla" src="../media/es/cover.png">

<p align="center"><a href="https://panetide.pages.dev/es/">Sitio oficial y guías</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip"><strong>↓ Descargar para Mac</strong></a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/tag/v0.3.0">v0.3.0</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases">Todas las versiones</a> &nbsp; · &nbsp; <a href="#license">Compra y activación</a></p>

**PaneTide organiza las ventanas desde la barra de menús de tu Mac.** Arrastra una ventana por la barra de título para ver tus diseños favoritos. Pasa el puntero sobre uno para previsualizarlo y suelta la ventana para colocarla. También puedes hacerlo todo con el teclado.

**macOS 13 o posterior · Chip de Apple o procesador Intel · 7 días de prueba · Pago único de 6 CNY para un Mac**

## Lee a la izquierda y toma notas a la derecha

![Un documento ocupa los dos tercios de la izquierda. Al pulsar Mayúsculas, las notas se colocan en el tercio libre.](../media/es/split.gif)

Suelta la primera ventana sobre **Izquierda ⅔**. Arrastra la segunda al mismo diseño mientras mantienes pulsada la tecla **Mayúsculas**. La vista previa se desplaza al tercio derecho. Pulsa **⌃⌥Z** para deshacer el cambio.

## Adapta el espacio a tu forma de trabajar

- **16 diseños predefinidos.** Divide la pantalla en mitades, tercios o cuartos, centra una ventana o amplíala para ocupar el espacio disponible. Marca tus favoritos con una estrella para verlos al arrastrar.
- **Cuadrícula rápida.** Dibuja un rectángulo y aplícalo una vez o guárdalo para más tarde. Elige hasta 24 filas y 24 columnas y ajusta los márgenes y la separación.
- **Varias pantallas.** Elige favoritos para cada pantalla, mueve una ventana a la pantalla anterior o siguiente y recupera las ventanas que hayan quedado fuera de la vista.
- **Deshacer o restaurar.** Deshaz hasta 50 acciones por sesión o devuelve una ventana a su tamaño y posición originales. Importa y exporta tus diseños y atajos.
- **Siete idiomas.** Usa el idioma de macOS o elige otro en General → Idioma de la app. También puedes hacer clic en el globo de la barra lateral.

<p align="center"><a href="../media/es/layout.png"><img width="63%" alt="Diseños" src="../media/es/layout.png"></a> &nbsp; <a href="../media/es/menu.png"><img width="33%" alt="Barra de menús" src="../media/es/menu.png"></a></p>

[Diseños](../media/es/layout.png)  ·  [Barra de menús](../media/es/menu.png)  ·  [Editor de diseños](../media/es/editor.png)  ·  [Cuadrícula rápida](../media/es/quick.png)  ·  [Modo oscuro](../media/es/dark.png)

## Atajos predeterminados

- **⌃⌥ ←  /  ⌃⌥ →**　Mitad izquierda / mitad derecha
- **⌃⌥ ↑  /  ⌃⌥ ↓**　Ampliar / centrar
- **⌃⌥ Return**　Buscar un diseño, seleccionarlo con las flechas y pulsar Retorno
- **⌃⌥ G**　Abrir la cuadrícula rápida
- **⌃⌥ Z**　Deshacer la última acción

## Descarga e instalación

| Descarga | Contenido |
| --- | --- |
| [**PaneTide-0.3.0-Universal.zip**](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip) | 2,08 MiB · Una sola app para chips de Apple e Intel |
| [SHA256SUMS.txt](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/SHA256SUMS.txt) | Suma de comprobación SHA-256 opcional |

Los archivos **Source code** que genera GitHub solo contienen la documentación y las imágenes. Descarga el ZIP de esta tabla para instalar la app.

> [!IMPORTANT]
> La versión 0.3.0 lleva una firma ad hoc y Apple aún no la ha certificado ante notario. macOS puede bloquear el primer inicio. Comprueba el origen y la suma de verificación del archivo y consulta las indicaciones de Apple antes de decidir si quieres abrirlo. Si macOS avisa de software malicioso o de un archivo dañado, detén la instalación. [Apple Support](https://support.apple.com/es-es/102445)

1. Descomprime el ZIP y mueve **PaneTide.app** a Aplicaciones. Para actualizar, cierra la versión anterior y sustitúyela en la misma ubicación.
2. Sigue las instrucciones en Ajustes del Sistema → Privacidad y seguridad para permitir el control de ventanas. En Ventura, el permiso está en Accesibilidad. Para organizar ventanas no hace falta conceder permiso para grabar la pantalla.
3. Prueba la ventana de ejemplo en Mis diseños o coloca una ventana normal. Puedes volver a los ajustes desde la barra de menús.

<details>
<summary>¿Cómo compruebo la suma SHA-256?</summary>

Guarda los dos archivos en Descargas sin cambiarles el nombre. Ejecuta estas dos líneas en Terminal. Si no aparece `OK`, detén la instalación.

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

</details>

<a id="license"></a>

## Compra y activación

La prueba de siete días empieza la primera vez que permites a PaneTide controlar las ventanas. No necesitas tarjeta y no hay cobros automáticos. Cuando termina la prueba, se pausa la organización de ventanas y sigues teniendo acceso a los ajustes.

1. Abre **PaneTide → Compra y activación**. Elige **Redactar correo** o **Copiar solicitud** y envía el texto completo a la dirección que aparece en la app.
2. La solicitud incluye un identificador exclusivo de este Mac. Sigue las instrucciones que recibirás por correo para pagar **6 CNY**. El vendedor comprueba el pago y te envía el código manualmente.
3. Pega el código completo y haz clic en **Activar**. La licencia es permanente para un Mac y funciona sin conexión.

## Preguntas frecuentes

**PaneTide sigue pidiendo permiso.** Vuelve a abrir la app. Si el problema persiste, ve a General → Mostrar app, cierra PaneTide, elimina solo su entrada anterior de la lista de permisos y añade esa misma copia con el botón +. Abre la app de nuevo.

**¿Has reinstalado la app, perdido el código o cambiado de Mac?** Si el identificador sigue siendo el mismo, reutiliza el código. Puedes copiarlo desde una instalación activada. Para recuperarlo o si cambias de Mac o placa base, usa el enlace de Compra y activación e incluye el número de pedido o el correo de compra original.

**¿Por qué una ventana no coincide con la vista previa?** Sal del modo de pantalla completa de macOS. Los cuadros de diálogo y las ventanas de tamaño fijo o mínimo pueden limitar la colocación.

**Privacidad.** Los diseños, la licencia y el historial de acciones se guardan en tu Mac. Tú decides cuándo enviar el correo de compra, que no incluye el identificador original del hardware. Las capturas de ventanas requieren un permiso adicional. No publiques en incidencias datos de pago, direcciones de correo, identificadores de dispositivo ni códigos.

---

<p align="center"><a href="https://github.com/yh3434/PaneTide/releases">Todas las versiones</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/issues">Informar de un problema</a></p>

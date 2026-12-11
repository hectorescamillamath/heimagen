<p align="center"><img src="imagenes/logo.png" width="150" alt="Logo de HE Imagen"></p>

<h1 align="center">HE Imagen — Manual de uso</h1>

<p align="center">Editor de imágenes de escritorio para Windows, con inteligencia artificial local · versión 0.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/heimagen/raw/main/descargas/HE-Imagen-0.1.zip"><b>⬇ Descargar HE Imagen 0.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Imagen es un editor de imágenes propio, organizado como los editores de pago (Photoshop, Canva, Affinity). Trabaja con **capas**, **ajustes de color**, **texto**, **estilos 3D**, **quitar fondo con IA**, **luz 3D** y **fotos con movimiento 3D**. La inteligencia artificial funciona **en tu computador**: no sube tus fotos a internet y no necesita tarjeta NVIDIA.

![Interfaz de HE Imagen](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [La pantalla de trabajo](#2-la-pantalla-de-trabajo)
3. [Abrir, crear y guardar](#3-abrir-crear-y-guardar)
4. [Capas](#4-capas)
5. [Herramientas](#5-herramientas)
6. [Ajustes y filtros](#6-ajustes-y-filtros)
7. [Texto](#7-texto)
8. [Quitar fondo con IA](#8-quitar-fondo-con-ia)
9. [Volumen 3D en textos y logos](#9-volumen-3d-en-textos-y-logos)
10. [Luz 3D en fotos](#10-luz-3d-en-fotos)
11. [Foto con movimiento 3D](#11-foto-con-movimiento-3d)
12. [Imagen: girar, voltear, tamaño y recorte](#12-imagen-girar-voltear-tamaño-y-recorte)
13. [Exportar](#13-exportar)
14. [Atajos de teclado](#14-atajos-de-teclado)
15. [Solución de problemas](#15-solución-de-problemas)
16. [Historial de versiones](#16-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Imagen en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- 8 GB de RAM recomendados para la inteligencia artificial.
- **FFmpeg**, solo para exportar la foto animada en MP4 (lo instala `instalar.bat` si falta).
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Imagen-0.1.zip](https://github.com/hectorescamillamath/heimagen/raw/main/descargas/HE-Imagen-0.1.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*. Así Windows no bloqueará los archivos del programa.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` o `Documentos` (no lo dejes dentro del .zip). Queda la carpeta **`EditorImagen`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Este archivo instala las librerías que necesita el programa, revisa FFmpeg y crea el acceso directo **HE Imagen** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Modelos de IA:** se descargan solos la primera vez que usas cada función (≈ 179 MB para quitar fondos y ≈ 99 MB para la profundidad 3D), y el programa pide permiso antes. Quedan en la carpeta `modelos` del programa.

**Actualizar a una versión nueva:** descarga el .zip nuevo y descomprímelo **encima** de la carpeta anterior, reemplazando los archivos. Tus proyectos no se pierden, porque están guardados donde tú los dejaste. Luego vuelve a ejecutar `instalar.bat`.

> Si en algún momento borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.

## 2. La pantalla de trabajo

| Zona | Para qué sirve |
|---|---|
| **Barra superior** | Archivo, deshacer y rehacer, y los botones rápidos: **✨ Quitar fondo**, **💡 Luz 3D**, **🎞 Foto 3D animada** y **🔤 Texto 3D**. |
| **Herramientas** (izquierda) | Mover, recortar, pincel, borrador, restaurar, texto, luz y mano. |
| **Barra de opciones** (debajo de la superior) | Cambia según la herramienta elegida: tamaño del pincel, proporción del recorte, etc. |
| **Lienzo** (centro) | La imagen. La **rueda del ratón** acerca o aleja; debajo están *Ajustar* y *100 %*. Lo transparente se ve como un tablero de cuadros. |
| **Pestañas** (derecha arriba) | **Ajustes**, **Estilo 3D**, **Luz 3D** y **Texto** de la capa seleccionada. |
| **Capas** (derecha abajo) | La lista de capas, su modo de fusión y su opacidad. |

## 3. Abrir, crear y guardar

- **Abrir** (Ctrl+O): PNG, JPG, WEBP, BMP, TIFF, GIF e ICO. Las fotos del celular se enderezan solas.
- **Arrastrar archivos a la ventana:** la primera imagen se abre; si ya estás trabajando en una imagen, las que arrastres se agregan como capas nuevas.
- **Nuevo** (Ctrl+N): plantillas de tamaño (Full HD, cuadrado, historia vertical, miniatura de YouTube, carta y A4 a 300 ppp, logo) con fondo blanco, transparente, negro o de otro color.
- **Pegar** (Ctrl+V): pega como capa nueva una imagen copiada, por ejemplo una captura de pantalla.
- **Guardar proyecto** (Ctrl+S): crea un archivo `.heimg` que conserva las capas, los textos editables, los ajustes, los estilos y la profundidad calculada. Para obtener una imagen normal (JPG, PNG…), usa **Exportar**.

## 4. Capas

Cada elemento puede ir en su propia capa: la foto, un fondo de color, un texto, un logo. Las capas de arriba se ven encima de las de abajo.

- **Casilla ✓:** muestra u oculta la capa.
- **Doble clic en el nombre:** cambia el nombre.
- **Opacidad** y **modo de fusión** (Normal, Multiplicar, Trama, Superponer, Oscurecer, Aclarar, Luz suave, Diferencia).
- **Botones** debajo de la lista: ➕ capa vacía · 🖼 capa desde archivo · T capa de texto · ⧉ duplicar · ⬆ ⬇ subir o bajar · ⤓ combinar con la capa de abajo · 🗑 eliminar.
- En el menú **Capa** también está *Nueva capa de color…*, útil como fondo nuevo después de quitar un fondo.

## 5. Herramientas

| Herramienta | Tecla | Uso |
|---|---|---|
| ✥ **Mover** | V | Arrastra la capa seleccionada. |
| ⛶ **Recortar** | C | Dibuja el área que quieres conservar, elige la proporción si quieres (1:1, 16:9, 9:16…) y pulsa **Enter**. **Esc** cancela. |
| 🖌 **Pincel** | B | Pinta sobre la capa con el tamaño, el color y la opacidad que elijas. |
| ◻ **Borrador** | E | Vuelve transparente lo que tocas. |
| ↺ **Restaurar** | R | Recupera lo que *Quitar fondo* borró de más. Solo funciona en capas a las que les quitaste el fondo. |
| T **Texto** | T | Clic en la imagen para escribir un texto nuevo. |
| 💡 **Luz** | L | Clic o arrastre sobre la foto para mover la luz 3D. |
| ✋ **Mano** | H | Desplaza la vista. También se hace con el botón central del ratón. |

**[** y **]** achican o agrandan el pincel. Si pintas sobre una capa de texto, esta se convierte en imagen.

## 6. Ajustes y filtros

Pestaña **Ajustes**: exposición, brillo, contraste, saturación, temperatura (frío ↔ cálido), aclarar sombras, luces, nitidez, desenfoque y viñeta. En la lista **Filtro** están blanco y negro, sepia, vintage, frío, cálido, dramático e invertir colores.

Los ajustes **no dañan la foto original**: puedes cambiarlos o pulsar *Restablecer ajustes* cuando quieras. Cada capa tiene sus propios ajustes.

> Con fotos muy grandes, la vista previa en pantalla se calcula con una versión reducida para que responda rápido. Al exportar siempre se usa la resolución completa.

## 7. Texto

1. Elige la herramienta **T** y haz clic en la imagen (o usa el botón **T** del panel de capas).
2. En la pestaña **Texto** escribe el contenido (admite varias líneas) y elige la fuente, el tamaño, el color, la negrita o cursiva y la alineación.
3. Muévelo con la herramienta **Mover**.

El texto sigue siendo editable hasta que lo conviertas en imagen (*Capa → Convertir texto en imagen*) o pintes sobre él.

## 8. Quitar fondo con IA

![Quitar fondo: rápido y detallado](imagenes/quitar_fondo.png)

1. Selecciona la capa de la foto y pulsa **✨ Quitar fondo** (Ctrl+B).
2. Elige la calidad:
   - **Rápido:** unos 5 segundos.
   - **Detallado:** cabello y bordes finos, unos 10 segundos. Hace dos pasadas, ajusta el borde a los detalles reales de la foto y limpia el halo de color que deja el fondo (en la imagen de arriba, el acercamiento de la derecha es el detallado).
3. Pulsa **🔍 Detectar sujeto** y ajusta el resultado:
   - **Suavizar borde:** más suave o más nítido.
   - **Contraer ◀ ▶ expandir:** come un poco del borde o lo agranda.
4. Pulsa **Aplicar**.
5. Para retocar, usa **◻ Borrador** (quita restos) y **↺ Restaurar** (devuelve partes que se borraron de más).
6. Si quieres un fondo nuevo: *Capa → Nueva capa de color…*, y bájala con ⬇ debajo de la foto. También puedes traer otra foto con 🖼.

Si vuelves a usar *Quitar fondo* en la misma capa, el programa parte de la foto original y no del recorte anterior.

## 9. Volumen 3D en textos y logos

![Estilos 3D: relieve, texto 3D y neón](imagenes/estilos_3d.png)

- **🔤 Texto 3D** (barra superior) crea un texto con volumen listo para editar; si ya tienes un texto seleccionado, le aplica el volumen.
- Pestaña **Estilo 3D**: estilos rápidos (*Texto 3D*, *Relieve*, *Neón* y *Quitar*) que se ajustan solos al tamaño del texto, y efectos que puedes combinar:

| Efecto | Qué hace |
|---|---|
| **Extrusión 3D** | Da grosor al objeto, como si fuera un bloque. Ajusta la profundidad, la dirección y el color. |
| **Bisel y relieve** | Bordes redondeados con brillos y sombras, según el tamaño, la profundidad y la posición de la luz. |
| **Sombra** | Sombra proyectada, con distancia, ángulo, desenfoque, opacidad y color. |
| **Resplandor** | Brillo de color alrededor del objeto. |
| **Contorno** | Borde de color. |

Funciona con cualquier capa que tenga forma propia: textos, logos en PNG o una persona a la que le quitaste el fondo. Los estilos tampoco dañan la imagen: se pueden apagar en cualquier momento.

## 10. Luz 3D en fotos

![Luz 3D: original y con luz](imagenes/luz_3d.png)

La IA calcula qué partes de la foto están cerca y cuáles lejos, y con eso ilumina la foto como si fuera un objeto real.

1. Selecciona la capa de la foto y pulsa **💡 Luz 3D**.
2. En la pestaña **Luz 3D** pulsa **🧠 Calcular profundidad (IA)**. Se hace una sola vez por capa y queda guardado en el proyecto.
3. Con la herramienta **💡 Luz**, haz clic o arrastra sobre la foto para ubicar la fuente de luz.
4. Ajusta la altura de la luz, la intensidad, la **luz ambiente** (bájala para un efecto más dramático), el relieve, el brillo especular y el color de la luz (cálido, frío…).
5. *Ver mapa de profundidad como capa* agrega una capa en grises (blanco = cerca), útil para revisar o para otros usos.

## 11. Foto con movimiento 3D

![Foto con movimiento 3D](imagenes/foto_3d.gif)

Convierte una foto fija en una animación corta con profundidad (efecto paralaje), ideal para iniciar un video o una publicación.

1. Pulsa **🎞 Foto 3D animada**. Se usa la imagen completa, tal como se ve.
2. Elige el **movimiento** (círculo, lado a lado, arriba y abajo, acercar), la **intensidad**, el **punto fijo** (qué plano queda quieto: el fondo o el frente), la duración, la fluidez y el tamaño.
3. Pulsa **▶ Vista previa** y, cuando te guste, **💾 Exportar…** en **MP4**, **GIF** o **WEBP** animado.

El formato MP4 usa FFmpeg, que instala `instalar.bat`; si ya tienes HE Video, se usa el mismo. Si no está, solo aparecen GIF y WEBP.

> Consejo: el efecto se ve mejor en fotos con un sujeto claro delante y un fondo lejano. Una intensidad de 2–4 % suele verse natural.

## 12. Imagen: girar, voltear, tamaño y recorte

Menú **Imagen**:

- Girar 90° a la derecha o a la izquierda, y voltear horizontal o verticalmente.
- **Tamaño de la imagen…**: cambia el tamaño en píxeles, manteniendo la proporción si quieres.
- **Recortar al contenido de la capa**: ajusta el lienzo al objeto de la capa seleccionada, por ejemplo un logo sin fondo.

## 13. Exportar

**Archivo → Exportar** (Ctrl+E):

| Formato | Transparencia | Uso recomendado |
|---|---|---|
| **PNG** | Sí | Logos, recortes sin fondo, imágenes con texto. |
| **JPG** | No | Fotos para compartir (con control de calidad). |
| **WEBP** | Sí | Páginas web: buena calidad y archivos livianos. |
| **BMP** | No | Compatibilidad con programas antiguos. |
| **TIFF** | Sí | Impresión y archivo sin pérdida. |
| **GIF** | Sí (básica) | Gráficos sencillos. |
| **ICO** | Sí | Íconos de Windows (incluye varios tamaños). |
| **PDF** | No | Documentos e impresión (300 ppp). |

También puedes elegir el **tamaño** (de 5 % a 400 %), el **color de fondo** para los formatos sin transparencia y la opción de **exportar solo la capa seleccionada**.

## 14. Atajos de teclado

| Tecla | Acción |
|---|---|
| Ctrl+N / Ctrl+O | Nueva imagen / abrir |
| Ctrl+Shift+O | Abrir una imagen como capa |
| Ctrl+S / Ctrl+Shift+S | Guardar proyecto / guardar como |
| Ctrl+E | Exportar |
| Ctrl+Z / Ctrl+Y | Deshacer / rehacer |
| Ctrl+V | Pegar como capa nueva |
| Ctrl+Shift+C | Copiar la imagen completa |
| Ctrl+J | Duplicar capa |
| Ctrl+Shift+N | Nueva capa vacía |
| Ctrl+] / Ctrl+[ | Subir / bajar capa |
| Ctrl+B | Quitar fondo |
| V C B E R T L H | Herramientas: mover, recortar, pincel, borrador, restaurar, texto, luz, mano |
| [ / ] | Pincel más pequeño / más grande |
| Enter / Esc | Aplicar / cancelar el recorte |
| Rueda del ratón | Acercar o alejar |
| F1 | Abrir este manual |

## 15. Solución de problemas

| Problema | Solución |
|---|---|
| `instalar.bat` dice que falta una librería | Abre una ventana de comandos y escribe `py -m pip install PySide6 numpy Pillow onnxruntime`. |
| No se descarga un modelo de IA | Revisa tu conexión a internet. Si una descarga se interrumpe, basta con volver a intentarlo. |
| *Quitar fondo* dejó partes del fondo | Usa la calidad **Detallado**, mueve *Contraer ◀ ▶ expandir* hacia la izquierda o retoca con el ◻ Borrador. |
| *Quitar fondo* borró parte de la persona | Mueve el control hacia *expandir* o recupera esa zona con ↺ Restaurar. |
| La luz 3D no hace nada | Primero pulsa *Calcular profundidad* y verifica que *Activar luz 3D* esté marcado. |
| Los ajustes van lentos | Con fotos muy grandes, reduce el tamaño en *Imagen → Tamaño de la imagen…*. |
| No aparece MP4 en la foto animada | Falta FFmpeg: vuelve a ejecutar `instalar.bat` (lo instala si falta) o exporta en GIF o WEBP. |

## 16. Historial de versiones

### 0.1 — 10 de diciembre de 2026
- Paquete descargable para instalarlo en cualquier equipo con Windows; el instalador también instala FFmpeg si falta.
- Primera versión: capas con opacidad y modos de fusión; herramientas mover, recortar, pincel, borrador, restaurar, texto, luz y mano.
- Ajustes no destructivos y 7 filtros.
- **Quitar fondo con IA** local (rápido y detallado, con afinado del borde).
- **Volumen 3D:** extrusión, bisel, sombra, resplandor y contorno, con estilos rápidos.
- **Luz 3D** con mapa de profundidad por IA.
- **Foto con movimiento 3D** exportable a MP4, GIF y WEBP.
- Exportación a PNG, JPG, WEBP, BMP, TIFF, GIF, ICO y PDF; proyectos `.heimg`.

# Centro Operativo

**Centro Operativo** es un conjunto de herramientas de trabajo diario pensado para funcionar **100% sin conexión a internet** y sin instalaciones. Todo está contenido en un único archivo (`app.html`) que puedes abrir desde esta página o guardar en tu computador para usarlo cuando lo necesites.

Tus datos quedan guardados automáticamente en el navegador del computador que estés utilizando, sin enviarse a ningún servidor externo.

---

## Cómo abrir el programa

- **En línea (GitHub Pages):** Abre el enlace publicado del sitio desde cualquier navegador moderno (Chrome, Edge, Firefox o Safari). Una vez cargado, seguirá funcionando aunque pierdas la conexión a internet.
- **Directo en tu computador (sin internet):** Pulsa **? Ayuda → Descargar aplicación (HTML)** o descarga directamente `app.html` y haz **doble clic** sobre él para abrirlo en tu navegador.

---

## Primeros pasos y barra superior

Al entrar verás el panel de **Inicio** con tarjetas de resumen para tus herramientas activas y una barra superior siempre visible:

- **Centro Operativo (logo del planeta):** Vuelve al panel de **Inicio** desde cualquier herramienta.
- **Barra de pestañas:** Debajo de la barra superior tienes las pestañas fijas de tus herramientas activas en dos filas para cambiar con un clic.
- **Botón Sol / Luna:** Cambia entre **Modo Claro** y **Modo Oscuro** (tu preferencia se guarda automáticamente).
- **? Ayuda:** Muestra una guía rápida, el botón **Descargar aplicación (HTML)** para guardar una copia portátil sin conexión, la fecha de tu última copia de seguridad y los atajos de teclado.
- **Guardar copia:** Descarga un archivo JSON con todos tus datos, ajustes, borradores y preferencias para resguardarlos o llevarlos a otro computador.
- **Restaurar copia:** Carga una copia de seguridad guardada anteriormente.
- **Módulos:** Permite activar herramientas ocultas por defecto (**Banco / Mora**, **Compresor ZIP**, **Música**, **Contraseñas** y **Lector**), ocultar las que no utilices, reordenarlas o ejecutar la verificación del sistema.

---

## Guía rápida paso a paso por herramienta

### 1. Compromisos de Pago por Mes y Día
Lleva el control de pagos comprometidos y confirmados mes a mes:
1. Elige el **Mes** que deseas consultar en el panel superior.
2. *(Opcional)* Escribe una **Meta del Mes** y pulsa **Guardar Meta** (cada mes nuevo inicia en blanco).
3. Registra compromisos escribiendo **RUT**, **FECHA**, **MONTO ($)** y **Canal / Notas**, y pulsa **+ Agregar Compromiso**.
   - También puedes pulsar **Pegar** para rellenar el formulario desde un texto copiado, o **Copiar datos** para copiar Fecha, Lugar (en blanco) y Monto listo para pegar en otra planilla.
4. En la tabla inferior puedes filtrar por **Día**, buscar por RUT/nota/monto, **Agrupar** por día agendado o guardado, y hacer **clic en los encabezados de columna** para ordenar de menor a mayor, mayor a menor o volver al orden original.
5. Marca la casilla **CONFIRMADO** a medida que los pagos se completen, o usa **Editar** / **✕** en cada fila.

### 2. Calculadora de Descuentos
1. Ingresa el **Capital ($)** y el **% Descuento** para ver el **Monto Descuento** y el **Monto a Pagar**.
2. En el panel derecho (**Convenio**), revisa el **Pie Inicial ($)** sugerido (10% por defecto) y el **N° de Cuotas**, o escribe los tuyos para calcular el **Monto de cada cuota**.
3. Usa **Copiar a pagar** o **Copiar cuota** para copiar el resultado con un clic.

### 3. Calculadora Bancaria (Mora y Topes) *(activar en Módulos)*
1. Activa **Calculadora Bancaria (Mora y Topes)** desde el botón **Módulos**.
2. Selecciona **Modalidad** (*Pago Total* o *Convenio*), ingresa **Capital Total ($)** y **Días sin pagar (Mora)**.
3. Revisa el tramo, porcentaje aplicado, tope máximo y **Capital Neto a Pagar**.
4. Puedes pulsar **Copiar capital neto** o **Abrir en Calculadora de Descuentos →** para simular cuotas con ese monto, y editar los topes desde **Matriz de Parámetros de Condonación**.

### 4. Lista de Tareas
Organiza tus pendientes diarios de forma rápida:
1. Agrega una tarea con título, **prioridad**, fecha límite opcional y notas.
2. Filtra por estado (*pendientes / completadas / todas*), por prioridad o mediante búsqueda, y cambia el orden según necesites.
3. Marca tareas como completadas, edítalas en línea o limpia las finalizadas cuando termines. Tus filtros y preferencias se guardan automáticamente.

### 5. Compresor y Cifrado ZIP *(activar en Módulos)*
1. Activa **Compresor y Cifrado ZIP** desde **Módulos**.
2. En **Comprimir**, agrega archivos o carpetas completas, define el nombre del archivo `.zip`, elige si aplicar compresión Deflate y, si lo necesitas, renombra extensiones en lote o activa cifrado **AES-256** (compatible con 7-Zip).
3. En **Descomprimir**, abre un `.zip` local para inspeccionar y extraer sus archivos (individualmente o todos juntos), con soporte para archivos cifrados y cambio de extensión opcional al extraer.
4. La contraseña usada para cifrar o abrir archivos nunca se guarda en el navegador ni en las copias de seguridad.

### 6. Utilidades
Reúne cinco herramientas cotidianas en una sola vista, con persistencia automática de tu reloj, cronómetro/temporizador e historial de cálculos:
1. **Reloj mundial:** Muestra la hora con segundos en distintas zonas horarias, permite agregar ciudades y alternar formato de 12 h / 24 h.
2. **Cronómetro y Temporizador:** Cronómetro con vueltas y cuenta regresiva con aviso al finalizar.
3. **Calculadora:** Calculadora rápida con soporte de teclado e historial lateral reutilizable.
4. **Calculadora de Días Atrás y Fechas:** Vista simple para restar días a una fecha, o modo avanzado para sumar/restar días, horas y minutos (con atajos de `30d`, `60d`, `90d`, `180d`, `365d`) y calcular la diferencia exacta entre dos fechas y horas.
5. **Contador de Caracteres:** Escribe o pega cualquier texto para contar caracteres al instante, con vista de detalles (sin espacios y palabras), copiar y limpiar.

### 7. Recordatorios
1. Elige la **Fecha y hora** (o usa los botones rápidos **+15 min**, **+1 hora**, **+3 horas**, **Mañana 09:00**).
2. Escribe el mensaje del recordatorio y guárdalo.
3. Ajusta el **Sonido** (pitidos clásicos o cualquier melodía del catálogo, incluidas canciones importadas), el **Volumen** y pulsa **Probar sonido** para escucharlo. Si quieres alertas del sistema, activa las notificaciones desde el botón superior.

### 8. Música *(activar en Módulos)*
1. Activa **Música** desde **Módulos**.
2. Elige una categoría y haz clic en cualquier melodía para escucharla (incluye el **Generador Infinito**, que crea música continua sin parar).
3. Cambia el tipo de **Sonido**, **Velocidad**, **Volumen**, **Repetir** o abre el **Piano** interactivo. Todas estas preferencias y la última canción seleccionada se guardan en el navegador y en tus copias de seguridad. Presiona **Espacio** para detener la música al instante.
4. Pulsa **Administrar Canciones** para arrastrar o importar archivos `.json` de canciones nuevas (una o varias juntas, incluso creando secciones nuevas automáticamente), actualizar existentes por ID, descargar la plantilla de referencia, ocultar canciones de fábrica o restaurarlas cuando quieras.

### 9. Notas
1. Escribe tu apunte en **Contenido** y pulsa **Guardar nota**.
2. Si deseas un aviso automático, marca **Agregar recordatorio vinculado** y define fecha y hora antes de guardar.
3. En tus notas guardadas puedes **Fijar** arriba las más importantes, reordenarlas con **↑ / ↓** o arrastrando **⋮⋮**, buscar por texto, expandir notas largas, editar, copiar o eliminar.

### 10. Gestor de Contraseñas *(activar en Módulos)*
1. Activa **Gestor de Contraseñas** desde **Módulos**.
2. Configura una **contraseña maestra** para crear tu bóveda cifrada localmente en el navegador.
3. Guarda, busca y edita credenciales usando el **generador de contraseñas** integrado (longitud y tipos de caracteres configurables).
4. En ajustes puedes cambiar la contraseña maestra, bloquear la bóveda y activar el **cifrado completo de copias de seguridad** para proteger todo el archivo JSON exportado con tu contraseña maestra.

### 11. Lector de Documentos *(activar en Módulos)*
1. Activa **Lector de Documentos** desde **Módulos**.
2. Arrastra o selecciona archivos **PDF, EPUB, DOCX, ODT, CBZ, Markdown o TXT** para leerlos sin conexión.
3. Ajusta el zoom, tamaño de letra, **Recortar márgenes** (en PDF), **Papel oscuro** o **Expandir** a pantalla completa.
4. Abre **Marcadores** para agregar marcadores y notas por página o capítulo. El lector recuerda automáticamente en qué lugar quedaste en tus documentos recientes.

---

## Copias de seguridad y cambio de computador

Cada **7 días** con datos nuevos verás un aviso amigable recordándote respaldar tu información:
- Pulsa **Guardar copia** para descargar tu archivo de respaldo (incluye tus módulos, preferencias de interfaz y, si tienes la bóveda configurada, tus contraseñas cifradas o el respaldo completo cifrado).
- Para pasar tus datos a otro equipo, abre el programa allí, pulsa **Restaurar copia** y elige:
  - **Combinar con datos actuales (por ID):** Agrega lo nuevo y conserva la versión más reciente de cada registro, ajuste o canción.
  - **Reemplazar meses y ajustes incluidos:** Sustituye los apartados que vienen en el archivo.

---

## Atajos de teclado

- **`Ctrl + K`** *(Windows/Linux)* o **`Cmd + K`** *(Mac)*: Abre la paleta rápida para ir a cualquier herramienta o ejecutar acciones comunes.
- **`N`**: Enfoca directo el primer campo principal de la herramienta que estés usando.
- **`Alt + 0`**: Vuelve al panel **Inicio**.
- **`Alt + 1` a `Alt + 9`**: Abre la herramienta en esa posición de tu barra superior.
- **`Espacio`** *(dentro de Música)*: Detiene la reproducción al instante.

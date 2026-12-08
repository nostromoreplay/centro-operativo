# Centro Operativo

**Centro Operativo** es un conjunto de herramientas de trabajo diario pensado para funcionar **100% sin conexión a internet** y sin instalaciones. Todo está contenido en un único archivo (`app.html`) que puedes abrir desde esta página o guardar en tu computador para usarlo cuando lo necesites.

Tus datos quedan guardados automáticamente en el navegador del computador que estés utilizando, sin enviarse a ningún servidor externo.

---

## Cómo abrir el programa

- **En línea (GitHub Pages):** Abre el enlace publicado del sitio desde cualquier navegador moderno (Chrome, Edge, Firefox o Safari). Una vez cargado, seguirá funcionando aunque pierdas la conexión a internet.
- **Directo en tu computador (sin internet):** Descarga el archivo `app.html` y haz **doble clic** sobre él para abrirlo en tu navegador.

---

## Primeros pasos y barra superior

Al entrar verás el panel de **Inicio** con tarjetas de resumen para tus herramientas activas y una barra superior siempre visible:

- **Centro Operativo (logo del planeta):** Vuelve al panel de **Inicio** desde cualquier herramienta.
- **Barra de pestañas:** Debajo de la barra superior tienes las pestañas fijas de tus herramientas activas para cambiar con un clic.
- **Botón Sol / Luna:** Cambia entre **Modo Claro** y **Modo Oscuro**.
- **? Ayuda:** Muestra una guía rápida, la fecha de tu última copia de seguridad y los atajos de teclado.
- **Guardar copia:** Descarga un archivo con todos tus datos para resguardarlos o llevarlos a otro computador.
- **Restaurar copia:** Carga una copia de seguridad guardada anteriormente.
- **Módulos:** Permite activar herramientas ocultas (**Banco / Mora**, **Música** y **Lector de Documentos**), ocultar las que no utilices, reordenarlas o revisar el estado del sistema.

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

### 4. Contador de Caracteres
1. Escribe o pega cualquier texto en **Texto / Comentario** para contar caracteres al instante.
2. Pulsa **Más detalles** para ver también el conteo **Sin espacios** y total de **Palabras**.
3. Usa **Copiar texto** o **Limpiar** según necesites.

### 5. Calculadora de Días Atrás y Fechas
1. En la vista simple, indica la **Fecha de referencia** y la **Cantidad de días atrás** para obtener la fecha exacta y el día de la semana.
2. Pulsa **Modo avanzado** para sumar o restar días, horas y minutos (con atajos de `30d`, `60d`, `90d`, `180d`, `365d`) y calcular la **Diferencia entre Fechas y Horas** exacta en días, semanas, horas y minutos.

### 6. Recordatorios
1. Elige la **Fecha y hora** (o usa los botones rápidos **+15 min**, **+1 hora**, **+3 horas**, **Mañana 09:00**).
2. Escribe el mensaje del recordatorio y guárdalo.
3. Ajusta el **Sonido:** (pitidos clásicos o cualquier melodía del catálogo, incluidas canciones importadas), el **Volumen** y pulsa **Probar sonido** para escucharlo. Si quieres alertas del sistema, activa las notificaciones desde el botón superior.

### 7. Notas
1. Escribe tu apunte en **Contenido** y pulsa **Guardar nota**.
2. Si deseas un aviso automático, marca **Agregar recordatorio vinculado** y define fecha y hora antes de guardar.
3. En tus notas guardadas puedes **Fijar** arriba las más importantes, reordenarlas con **↑ / ↓** o arrastrando **⋮⋮**, buscar por texto, expandir notas largas, editar, copiar o eliminar.

### 8. Música *(activar en Módulos)*
1. Activa **Música** desde **Módulos**.
2. Elige una categoría y haz clic en cualquier melodía para escucharla (incluye el **Generador Infinito**, que crea música continua sin parar).
3. Cambia el tipo de **Sonido** (*Timbre Lavadora*, *Pitido Retro*, *Campana Suave*), **Velocidad**, **Volumen**, **Repetir** o abre el **Piano** interactivo. Presiona **Espacio** para detener la música al instante.
4. Pulsa **Administrar Canciones** para arrastrar o importar archivos `.json` de canciones nuevas (una o varias juntas, incluso creando secciones nuevas automáticamente), actualizar existentes por ID, descargar la plantilla de referencia, ocultar canciones de fábrica o restaurarlas cuando quieras.

### 9. Lector de Documentos *(activar en Módulos)*
1. Activa **Lector de Documentos** desde **Módulos**.
2. Arrastra o selecciona archivos **PDF, EPUB, DOCX, ODT, CBZ, Markdown o TXT** para leerlos sin conexión.
3. Ajusta el zoom, tamaño de letra, **Recortar márgenes** (en PDF), **Papel oscuro** o **Expandir** a pantalla completa.
4. Abre **Marcadores** para agregar marcadores y notas por página o capítulo. El lector recuerda automáticamente en qué lugar quedaste en tus documentos recientes.

---

## Copias de seguridad y cambio de computador

Cada **7 días** con datos nuevos verás un aviso amigable recordándote respaldar tu información:
- Pulsa **Guardar copia** para descargar tu archivo de respaldo y guardarlo en un lugar seguro.
- Para pasar tus datos a otro equipo, abre el programa allí, pulsa **Restaurar copia** y elige:
  - **Combinar con datos actuales (por ID):** Agrega lo nuevo y conserva la versión más reciente de cada mes, recordatorio, nota o canción.
  - **Reemplazar meses y ajustes incluidos:** Sustituye los apartados que vienen en el archivo.

---

## Atajos de teclado

- **`Ctrl + K`** *(Windows/Linux)* o **`Cmd + K`** *(Mac)*: Abre la paleta rápida para ir a cualquier herramienta o ejecutar acciones comunes.
- **`N`**: Enfoca directo el primer campo principal de la herramienta que estés usando.
- **`Alt + 0`**: Vuelve al panel **Inicio**.
- **`Alt + 1` a `Alt + 9`**: Abre la herramienta en esa posición de tu barra superior.
- **`Espacio`** *(dentro de Música)*: Detiene la reproducción al instante.

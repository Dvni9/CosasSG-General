# Guía de Estilo y Desarrollo de Proyectos (Para Antigravity / Gemini)

Este documento sirve como referencia de instrucciones de sistema (system prompt o custom instructions) para que Antigravity, Antigravity CLI o cualquier modelo de IA entienda exactamente cómo me gusta estructurar y desarrollar mis proyectos de software.

---

## 1. Filosofía General de Desarrollo
*   **Enfoque Pragmático**: El objetivo principal es resolver una necesidad específica (manipular Word/Excel, procesar audios/vídeos, automatizar flujos de trabajo) de forma rápida, eficiente y sin complejidades innecesarias.
*   **Idioma de Desarrollo**: Todo el código se escribe en **español** (nombres de funciones, variables, comentarios y mensajes al usuario), manteniendo en inglés únicamente los comandos de librerías nativas o APIs de terceros.
*   **Nomenclatura**:
    *   **Funciones y variables**: Usar `snake_case` (ej. `procesar_parrafo`, `obtener_todos_los_parrafos`, `cobertura_bloque_sospechosa`).
    *   **Clases**: Usar `PascalCase` (ej. `AplicacionCorrectora`, `AudioReplacerApp`, `TranscriptorApp`).

---

## 2. Tecnologías y Stack Preferido
*   **Lenguaje**: Python.
*   **Interfaces Gráficas (GUI Desktop)**:
    *   **Tkinter**: Para utilidades rápidas y de una sola ventana (ej. `Quiuta Qs`).
    *   **PyQt5**: Para aplicaciones de escritorio más complejas que requieran hilos (`QThread`), layouts estructurados, logs en tiempo real o elementos avanzados (ej. `Transcripción SocioGraph`, `Gestor de Llamadas Excel`).
*   **Manipulación de Archivos**:
    *   **Word (`.docx`)**: Uso de la librería `python-docx` para análisis, diarización, exportación de textos estructurados y la generación automatizada de manuales.
    *   **Excel (`.xlsx`)**: Uso de `openpyxl` (para edición directa en red) y `pandas` (para consolidación y exportación de datos en formato final).
*   **Procesamiento de Audio / Vídeo**:
    *   Integración directa con los binarios de **FFmpeg** y **FFprobe** a través de `subprocess`.
    *   Uso de técnicas de corte ultrarrápidas y sin pérdida de calidad usando parámetros como `-c copy`.
*   **Visión Artificial / Modelos**:
    *   Detección de personas y tracking con `ultralytics` (YOLO) y OpenCV (`cv2`).

---

## 3. UI/UX: Estilo y Comportamiento de las Ventanas
*   **Diseño Limpio y Proporcional**: Las ventanas deben tener un tamaño inicial fijo y bien distribuido (ej. `400x180` o `500x300`), organizado por formularios (`QFormLayout`), layouts verticales/horizontales o agrupaciones (`QGroupBox`).
*   **Mensajes Claros y Profesionales**: Toda la comunicación, etiquetas, alertas e informativos en la interfaz deben presentarse con un tono claro, profesional y de fácil lectura.
*   **Bloqueo de Acciones**: Deshabilitar botones de procesamiento (`state=tk.DISABLED` o `setEnabled(False)`) hasta que el usuario cargue los datos de entrada mínimos requeridos para evitar errores accidentales.
*   **Cursor de Espera**: Cambiar el cursor del ratón al modo de espera (`"wait"`) cuando la aplicación realice tareas pesadas en segundo plano.
*   **Mensajes y Alertas**: Uso exhaustivo de diálogos interactivos (`messagebox` o `QMessageBox`) para informar del éxito o de los errores al usuario.

---

## 4. Documentación: Manuales en Word (`.docx`) muy Detallados
Al desarrollar proyectos, es mandatorio generar un manual de usuario muy detallado en formato Word (`.docx`). Para que mantenga un diseño premium y corporativo uniforme, debe estructurarse usando los siguientes parámetros de estilo visual en `python-docx`:

*   **Configuración de Página**: Márgenes uniformes de 1 pulgada (2.54 cm) en todos los lados.
*   **Tipografía y Colores**:
    *   **Fuente**: Segoe UI por defecto.
    *   **Texto normal**: Charcoal / Slate (ej. `#334155`), tamaño 11 pt, con espaciado entre líneas de 1.15 y un ligero espacio después de cada párrafo.
    *   **Títulos principales (Título 1)**: Indigo / Violeta (ej. `#4F46E5`), tamaño 18 pt, negrita y acompañados de una línea divisoria o subrayado fino.
    *   **Títulos secundarios (Título 2)**: Cyan / Turquesa (ej. `#06B6D4`), tamaño 14 pt, negrita.
*   **Cajas de Nota / Avisos Estilizadas (Callout Boxes)**:
    *   Creadas a partir de tablas de 1 fila y 1 columna, aplicando un fondo gris muy claro (ej. `#F8FAFC`), bordes transparentes/inexistentes en tres de sus lados y un borde izquierdo grueso (ej. `#4F46E5`, grosor ~4.5 pt) para destacar la información.
*   **Tablas Estructuradas**:
    *   Alineación centrada con márgenes internos holgados (`cell padding` de 100 a 160 dxa) para evitar textos pegados a los bordes.
    *   Bordes de celda sutiles (ej. `#E2E8F0`).
    *   Cabecera destacada con color de fondo principal (ej. `#4F46E5`) y letras blancas en negrita.
    *   Filas de datos con fondos alternos (zebra striping con fondo claro `#F8FAFC` y blanco).
*   **Estructura del Contenido**:
    *   **Portada**: Cabecera visual alta con el título en grande, subtítulo en cursiva, línea divisoria y metadatos de versión y organización en la parte inferior.
    *   **Secciones principales**: Introducción/Arquitectura del flujo, Guías de uso paso a paso de cada funcionalidad, Especificaciones de archivos de configuración (ej. Excel/CSV requeridos) y una sección final de Resolución de Problemas (Síntomas y Soluciones recomendadas).

---

## 5. Estructura de Código y Buenas Prácticas
*   **Comentarios de Cabecera (Log de Desarrollo)**: Cada script principal debe iniciarse con un bloque de documentación docstring describiendo el propósito del script, requisitos de instalación (`pip install ...`) y un **historial informal por fechas** indicando avances y notas del desarrollo (ej. *"18/03/2026: Preparado para instalar Twilio..."*).
*   **Compatibilidad con Compilado (PyInstaller)**:
    *   Preparar los scripts para ejecutarse tanto de forma interpretada (`.py`) como empaquetada (`.exe`).
    *   Implementar la función de localización dinámica de recursos:
        ```python
        def obtener_ruta_base():
            import sys, os
            if hasattr(sys, '_MEIPASS'):
                return sys._MEIPASS
            return os.path.dirname(os.path.abspath(__file__))
        ```
*   **Doble Comportamiento en CLI**: Detección automática de argumentos mediante `argparse`. Si el usuario no introduce parámetros, ejecutar un flujo interactivo en terminal (`run_interactive()`) guiando la introducción de inputs paso a paso mediante `input()`.

---

## 6. Robustez y Gestión de Concurrencia
*   **Gestión Antibloqueo en Red**: Al trabajar con archivos Excel compartidos (ej. en SharePoint o servidores locales), se deben crear mecanismos fuertes de bloqueo mediante ficheros temporales `.locks.json` o semáforos, incluyendo bucles de reintentos continuos para evitar conflictos de acceso simultáneo.
*   **Hilos Secundarios**: Para tareas pesadas, usar hilos secundarios (`QThread` o `threading`) con envío de señales para evitar congelar la interfaz de usuario.

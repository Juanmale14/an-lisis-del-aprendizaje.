Análisis Gráfico del Aprendizaje

Una herramienta web avanzada y ligera diseñada para docentes y centros educativos. Permite procesar datos de evaluación exportados en formato Excel para generar visualizaciones interactivas, informes de rendimiento por competencias y criterios de evaluación, así como reportes individuales detallados.

🚀 Características Principales

Procesamiento de Datos Local: El análisis se realiza directamente en el navegador, garantizando la privacidad de los datos de los estudiantes.

Visualización Dinámica: Gráficos interactivos (mediante Chart.js) para comparar el rendimiento grupal e individual.

Análisis por Categorías: Desglose automático por Competencias Específicas (CE) y Criterios de Evaluación.

Cálculo de Dificultad: Identificación automática de los criterios y competencias que presentan mayor desafío para el alumnado.

Generación de Informes PDF: Exportación de reportes individuales y generales listos para imprimir o compartir.

Interfaz Responsiva: Diseño moderno y fluido adaptable a diferentes tamaños de pantalla.

🛠️ Tecnologías Utilizadas

HTML5 & CSS3: Estructura y diseño con degradados modernos y transiciones suaves.

JavaScript (Vanilla): Lógica central de la aplicación.

Chart.js: Motor de renderizado de gráficos.

SheetJS (XLSX): Lectura y procesamiento de archivos Excel.

jsPDF & html2canvas: Generación de documentos PDF a partir del contenido del navegador.

📋 Requisitos de los Archivos de Datos

Para que la aplicación funcione correctamente, los archivos de Excel cargados deben cumplir con la siguiente estructura (basada en exportaciones estándar de plataformas de gestión educativa):

Datos de Evaluación: Columna con nombres de alumnos y columnas consecutivas con las calificaciones de los criterios.

Estructura de Competencias: El sistema identifica las competencias a partir de las cabeceras de los criterios de evaluación.

📦 Instalación y Uso

No requiere instalación de servidor ni bases de datos externas.

Clonar el repositorio:

git clone [https://github.com/tu-usuario/analisis-grafico-aprendizaje.git](https://github.com/tu-usuario/analisis-grafico-aprendizaje.git)


Ejecución:
Abre el archivo index.html (o el nombre del archivo principal) en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).

Pasos para el análisis:

Ve a la pestaña Cargar Datos.

Sube el archivo Excel con las calificaciones.

Haz clic en Iniciar Análisis.

Navega por las pestañas de Competencias, Criterios o Informe Individual para explorar los resultados.

🤝 Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar la lógica de cálculo, añadir nuevos tipos de gráficos o mejorar la interfaz:

Haz un Fork del proyecto.

Crea una rama para tu mejora (git checkout -b feature/MejoraIncreible).

Haz un Commit de tus cambios (git commit -m 'Add some MejoraIncreible').

Haz un Push a la rama (git push origin feature/MejoraIncreible).

Abre un Pull Request.

📄 Licencia

Este proyecto es de código abierto. Puedes utilizarlo y modificarlo libremente para fines educativos.

Desarrollado para optimizar el tiempo de análisis docente y mejorar la retroalimentación al alumnado.

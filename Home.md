Welcome to the DataDriven wiki!

### Wiki para Proyecto de Automatización con Selenium y Python

#### 1. Introducción
   - **Autor**: Javier Jiménez
   - **Rol**: QA Analyst
   - **Contacto**: 
     - Email: [ing.javierdavidjp@gmail.com](mailto:ing.javierdavidjp@gmail.com)
     - LinkedIn: [Javier Jiménez on LinkedIn](https://www.linkedin.com/in/javierjim%C3%A9nez1021/)
   - **Descripción del Proyecto**: Este proyecto tiene como objetivo automatizar flujos de trabajo específicos utilizando Selenium con Python, empleando la metodología Page Object para mejorar la mantenibilidad y reusabilidad del código.

#### 2. Configuración del Entorno
   - **Requisitos del Sistema**
     - Python 3.x
     - Selenium WebDriver
     - Editor de código (por ejemplo, VS Code, PyCharm)
     - Navegador web compatible (por ejemplo, Chrome, Firefox)
   - **Instalación y Configuración**
     - Instalación de Python: Descargar e instalar Python desde [python.org](https://www.python.org).
     - Configuración de entorno virtual (opcional pero recomendado):
       ```bash
       pip install virtualenv
       virtualenv env
       .\env\Scripts\activate  # Windows
       source env/bin/activate  # macOS/Linux
       ```
     - Instalación de Selenium:
       ```bash
       pip install selenium
       ```
     - Configuración del WebDriver:
       Descargar el WebDriver correspondiente al navegador deseado y asegurarse de que esté en el PATH del sistema.

#### 3. Estructura del Proyecto
   - **Directorios y Archivos Principales**
     - `Funciones/funciones.py`: Contiene funciones de utilidad y métodos generales de Selenium.
     - `Excel/Funciones_ex.py`: Funciones específicas para interactuar con archivos Excel.
     - `Functions/Page_login.py`: Implementación de Page Objects para las páginas de login.
     - `LoginQA/ToolsLogin.py`: Archivo principal de pruebas utilizando unittest para ejecutar las pruebas.
   - **Explicación de Archivos**
     - Detalles sobre cada archivo, incluyendo su propósito y cómo se relacionan con el flujo de automatización.

#### 4. Automatización con Selenium y Python
   - **Metodología de Page Object**
     - Implementación de Page Objects para abstraer la lógica de la interfaz de usuario.
   - **Funcionalidades Automatizadas**
     - Automatización del login en una aplicación web de prueba, utilizando datos almacenados en un archivo Excel.

#### 5. Uso de Data-Driven Testing
   - **Configuración de Datos**
     - Lectura de datos desde un archivo Excel (`Datos.xlsx`) para casos de prueba.
   - **Ejemplos de Casos de Prueba**
     - Ejecución de pruebas con diferentes conjuntos de datos para verificar el login en la aplicación.

#### 6. Ejecución de Pruebas y Reporting
   - **Instrucciones para Ejecutar Pruebas**
     - Ejecución de pruebas utilizando `unittest`:
       ```bash
       python -m unittest LoginQA.ToolsLogin
       ```
   - **Generación de Reportes**
     - Integración con frameworks de reportes para visualizar y analizar resultados de pruebas.


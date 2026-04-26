# Proyecto de Scraping con Selenium (Amazon + X)

## 1. Descripcion del proyecto
Este proyecto corresponde a una practica de tratamiento de datos en la que se realiza scraping web con Python.

Se trabajaron dos casos principales:

1. Extraccion de informacion desde resultados de busqueda de Amazon (ejemplo: laptops).
2. Extraccion de publicaciones (tweets) desde una cuenta en X (Twitter), en este caso `https://x.com/EcuadorPlay`.

El flujo usa Selenium para controlar el navegador, BeautifulSoup para parsear HTML y pandas para estructurar datos en DataFrame.

---

## 2. Estructura actual del proyecto

```text
Scraping_practica_2/
├── .venv/                # Entorno virtual local (NO se sube a GitHub)
├── chromedriver          # Driver local (si existe de forma manual)
├── scraping.ipynb        # Notebook principal con toda la practica
├── README.md             # Documentacion del proyecto
└── .gitignore            # Exclusiones para Git
```

---

## 3. Tecnologias y librerias usadas

- Python 3.14.x
- Selenium
- webdriver-manager
- pandas
- numpy
- beautifulsoup4
- Jupyter Notebook

---

## 4. Preparacion del entorno (paso a paso)

### 4.1 Crear y activar entorno virtual

En Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 4.2 Actualizar pip

```bash
python -m pip install --upgrade pip
```

### 4.3 Instalar dependencias

```bash
python -m pip install selenium webdriver-manager pandas numpy beautifulsoup4 jupyter
```

---

## 5. Ejecucion del notebook

Abrir Jupyter Notebook:

```bash
jupyter notebook
```

Luego abrir el archivo `scraping.ipynb` y ejecutar las celdas en orden.

Recomendacion importante:

- Siempre correr primero la celda de imports.
- Si aparece un NameError, normalmente significa que falta ejecutar una celda anterior.

---

## 6. Flujo de trabajo implementado en el notebook

### 6.1 Inicializacion

Se importan librerias y se crea el driver de Chrome con `webdriver-manager`, que descarga y configura automaticamente la version correcta de ChromeDriver.

Ejemplo de inicializacion:

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(service=service)
```

### 6.2 Scraping de Amazon

1. Se define una URL de busqueda de laptops en Amazon.
2. Se abre la pagina con Selenium.
3. Se espera la carga de contenido dinamico.
4. Se extrae una seccion HTML con selector CSS.
5. Se parsea con BeautifulSoup.
6. Se extraen etiquetas de interes (titulos, precios, etc.).

### 6.3 Scraping de X (Twitter)

1. Se abre la URL de una cuenta (`https://x.com/EcuadorPlay`).
2. Se seleccionan los articulos/tweets con XPath.
3. Se extrae texto y fecha de cada publicacion.
4. Se guarda la informacion en una lista de diccionarios.
5. Se convierte a DataFrame con pandas.

---

## 7. Errores encontrados y solucion

### Error 1: NameError - Service is not defined
Causa:
- No se habia ejecutado la celda de imports.

Solucion:
- Ejecutar primero la celda que contiene:
  - `from selenium.webdriver.chrome.service import Service`

### Error 2: ModuleNotFoundError - No module named pandas
Causa:
- Dependencia no instalada en el entorno virtual activo.

Solucion:

```bash
python -m pip install pandas numpy beautifulsoup4
```

### Error 3: FileNotFoundError - No such file or directory: chromedriver
Causa:
- Selenium intentaba usar `chromedriver` local sin ruta valida.

Solucion recomendada:
- Usar `webdriver-manager` para evitar configurar rutas manuales.

---

## 8. Buenas practicas para este proyecto

- Ejecutar siempre el notebook en orden (de arriba hacia abajo).
- Mantener activado el entorno virtual antes de instalar paquetes.
- Evitar guardar rutas absolutas del sistema en el notebook.
- Preferir `webdriver-manager` en lugar de manejar el binario de ChromeDriver manualmente.

---

## 9. Consideraciones legales y eticas de scraping

- Revisar terminos de uso de cada sitio antes de extraer datos.
- Respetar robots.txt cuando aplique.
- No saturar servidores con solicitudes excesivas.
- No recolectar ni publicar datos personales sensibles.

---

## 10. Como subir este proyecto a GitHub

### 10.1 Inicializar Git (si aun no lo hiciste)

```bash
git init
```

### 10.2 Agregar archivos

```bash
git add .
```

### 10.3 Crear commit

```bash
git commit -m "Primer commit: practica de scraping con Selenium"
```

### 10.4 Conectar con tu repositorio remoto

```bash
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
```

### 10.5 Subir rama principal

```bash
git branch -M main
git push -u origin main
```

---

## 11. Estado actual

El proyecto ya tiene:

- Entorno virtual configurado.
- Dependencias principales instaladas.
- Selenium operativo con webdriver-manager.
- Notebook funcional para continuar el analisis de datos.

---



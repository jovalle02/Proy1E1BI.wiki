# Etapa 1

Este proyecto desarrolla un modelo de analítica de textos para clasificar automáticamente opiniones ciudadanas en los Objetivos de Desarrollo Sostenible (ODS) 1, 3 y 4: Fin de la pobreza, Salud y bienestar, y Educación de calidad. Aplicamos una metodología completa de ciencia de datos que incluyó entendimiento y preparación de datos, construcción de pipelines de preprocesamiento, experimentación con modelos (Regresión Logística, Naive Bayes y KNN) y evaluación con validación cruzada. Los resultados muestran un desempeño robusto (F1 ponderado cercano al 97%), lo que permite transformar la voz de la ciudadanía en insumos concretos para la toma de decisiones públicas alineadas con la Agenda 2030.

## Video Explicativo
- [Video Explicativo](https://youtu.be/nnrEbWaYrB8)

## Machine Learning Canvas
- [Link al Canvas](https://github.com/jovalle02/Proy1E1BI/blob/main/Machine%20Learning%20Canvas%20(v1.2).pdf)

## Notebook
- [Link al Notebook](https://github.com/jovalle02/Proy1E1BI/blob/main/Proy1E1Corregido.ipynb)

## Conjunto de Datos despues de la etapa de Entendimiento y Preparación.
- [Link al Conjunto de Datos](https://github.com/jovalle02/Proy1E1BI/blob/main/datos_procesados_completo.xlsx)

## Resultado de las Predicciones
- [Link a las Predicciones](https://github.com/jovalle02/Proy1E1BI/blob/main/resultado_predicciones.xlsx)

## Distribuciones de trabajo en equipo (Sección 5)
- [Link a la distribución](https://github.com/jovalle02/Proy1E1BI/blob/main/Distribucion%20de%20Trabajo.pdf)

# Etapa 2

## Sección 1. (20%) Aumentación de datos y reentrenamiento del modelo
- [Link al Notebook](https://github.com/jovalle02/Proy1E1BI/blob/main/notebooks/Seccion1_Aumentaci%C3%B3n%20de%20datos%20y%20reentrenamiento%20del%20modelo.ipynb)

## Sección 2. (15%) Proceso de automatización del proceso de preparación de datos
construcción del modelo, persistencia del modelo y acceso por medio de API:
- El desarrollo del API esta dentro del repositorio, fue desarrollada con FastAPI y las instrucciones para ejecutarlas se indicaran posteriormente.
- [Link al Documento](https://github.com/jovalle02/Proy1E1BI/blob/main/docs/Seccion2_Proceso%20de%20automatizaci%C3%B3n%20del%20proceso%20de%20preparaci%C3%B3n%20de%20datos.pdf)

**Nota:** Notese que en la sección 2 nunca se pide extraer la probabilidad de ocurrencia en ninguno de los endpoints, sin embargo, en la seccion 3 si se pide esto como requerimiento, por lo tanto, para cumplir con este objetivo, se añadio un nuevo endpoint durante el desarrollo de la seccion 3 el cual extrae dichas probabilidades requeridas.

## Sección 3. (25%) Desarrollo de la aplicación y justificación
- El desarrollo de la aplicación esta dentro del repositorio, fue desarrollada con Streamlit y las instrucciones para ejecutarlas se indicaran posteriormente.
- [Link al Documento](https://github.com/jovalle02/Proy1E1BI/blob/main/docs/Seccion3_DESARROLLO%20DE%20LA%20APLICACI%C3%93N%20Y%20JUSTIFICACI%C3%93N.pdf)

## Sección 4. (18%) Resultados.
- [Link al Documento](https://www.youtube.com/watch?v=MeYW2Y1frM0)

## Sección 5. (10%) Trabajo en equipo.
- [Link al Documento](https://github.com/jovalle02/Proy1E1BI/blob/main/docs/Trabajo%20en%20equipo.pdf)

# Guía Rápida de Ejecución – Sistema ODS Clasificador

## Requisitos Previos

**Hardware mínimo:**
- CPU: 2 núcleos  
- RAM: 4 GB  
- Espacio libre: 2 GB  

**Software necesario:**
- Docker Desktop
- Docker Compose
- Sistema operativo: Windows 10/11, macOS o Linux  

**Puertos usados:**
- 8000 API (FastAPI)  
- 8501 Interfaz (Streamlit)  

---

## Ejecución Paso a Paso

### 1. Clonar el repositorio
```bash
git clone https://github.com/usuario/proyecto-ods-clasificador.git
cd proyecto-ods-clasificador
````

Verificar que el archivo `models/model_pipeline_augmented.pkl` esté presente.

### 2. Construir las imágenes Docker

```bash
docker-compose build
```

Instala dependencias, descarga corpus NLTK y copia el código fuente.

### 3. Iniciar los servicios

```bash
docker-compose up -d
```

Inicia API (puerto 8000) y Streamlit (puerto 8501) en segundo plano.

### 4. Verificar estado

```bash
docker-compose ps
```

Ambos contenedores deben aparecer con estado “Up”.

### 5. Acceder a la aplicación

* Interfaz web: [http://localhost:8501/](http://localhost:8501)
* Documentación API: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Comandos Útiles

**Ver logs en tiempo real:**

```bash
docker-compose logs -f
```

**Reiniciar servicios:**

```bash
docker-compose restart
```

**Detener todo:**

```bash
docker-compose down
```

**Reconstruir tras cambios:**

```bash
docker-compose build --no-cache
docker-compose up -d
```

**Monitorear recursos:**

```bash
docker stats
```

---

## Persistencia y Backup

**Volúmenes persistentes:**

* `./models` → modelo entrenado
* `./logs` → registros del sistema

# Otros Entregables Etapa 2

## Conjunto de datos completo despues de augmentacion
- [Link al Conjunto de Datos](https://github.com/jovalle02/Proy1E1BI/blob/main/docs/complete_augmented_data.csv)
# task_manager

Proyecto de ejemplo en Python utilizado para una práctica de revisión estática de código fuente.

## Descripción

`task_manager` es una aplicación de consola para registrar, almacenar y resumir tareas.  
El proyecto está preparado para ser analizado con Pylint y contiene ejemplos intencionales de hallazgos relacionados con:

- Convención de nombres (`C0103`)
- Variable no utilizada (`W0612`)
- Función con demasiadas instrucciones (`R0915`)

## Requisitos

- Python 3.10 o superior
- Pylint

## Instalación de dependencias

```bash
pip install -r requirements.txt
```

## Ejecución del proyecto

```bash
python main.py
```

## Ejecución del análisis estático

```bash
pylint main.py
```

## Archivos principales

- `main.py`: punto de entrada y archivo usado para la evidencia del análisis.
- `models.py`: modelos de dominio.
- `storage.py`: persistencia simple en JSON.
- `reports.py`: generación de reportes.
- `validators.py`: validaciones básicas.
- `.pylintrc`: configuración para mostrar los hallazgos principales del laboratorio.

## Nota

El proyecto supera las 500 líneas de código considerando todos sus archivos, de acuerdo con lo solicitado para el laboratorio.

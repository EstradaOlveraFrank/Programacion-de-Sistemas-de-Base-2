# Transpilador Python a Java (Analizador Léxico y Sintáctico)

Transpilador educativo de Python a Java mediante ANTLR 4.13.2, con análisis léxico, análisis sintáctico, inferencia de tipos y generación de árboles sintácticos. Proyecto integrador de Programación de Sistemas de Base 2.

## Información académica

* **Universidad:** Universidad Autónoma de Tamaulipas
* **Facultad:** Facultad de Ingeniería
* **Carrera:** Ingeniería en Sistemas Computacionales
* **Profesor:** Muñoz Quintero Dante Adolfo
* **Fecha:** 01 Diciembre 2026

## Integrantes

* Suarez Martínez Maciel Francisco - Matricula: 2213332213
* Estrada Olvera Frank - Matricula: 2211330015
* Antonio Guzman Iris Lucero - Matricula: 2203339020

## Descripción del proyecto

PythonSubset es un lenguaje de propósito educativo basado en un subconjunto de Python.

El proyecto implementa un transpilador capaz de procesar archivos fuente mediante análisis léxico y sintáctico, construir un árbol sintáctico y generar código equivalente en Java.

La implementación utiliza ANTLR 4.13.2 y el patrón de diseño Visitor para recorrer el árbol sintáctico.

## Objetivo

Diseñar e implementar un analizador léxico y sintáctico funcional que permita transformar programas escritos en PythonSubset a código Java.

## Características

* Reconocimiento de tokens.
* Análisis léxico y sintáctico.
* Construcción del árbol sintáctico.
* Visualización del árbol mediante Graphviz.
* Traducción de expresiones aritméticas y lógicas.
* Inferencia básica de tipos de datos.
* Asignación de variables.
* Estructuras condicionales if, elif y else.
* Ciclos while.
* Sentencias print.
* Reporte de errores léxicos y sintácticos.
* Generación de archivos Java.

## Tecnologías utilizadas

| Tecnología | Función |
| :--- | :--- |
| Python | Implementación del transpilador |
| ANTLR 4.13.2 | Generación del lexer y parser |
| Graphviz | Visualización del árbol sintáctico |
| Java | Lenguaje de salida |
| GitHub | Control de versiones |

## Requisitos

* Python 3.12 (versión documentada).
* ANTLR Python Runtime 4.13.2.
* Graphviz instalado en el sistema.
* JDK, opcional para compilar el código Java.

## Instalación

1. Clonar el repositorio:
```bash
  git clone https://github.com/TU-USUARIO/PythonSubset-Transpilador.git
  cd PythonSubset-Transpilador
```
2. Instalar las dependencias:
```bash
  python -m pip install -r requirements.txt
```
## Ejecución

Desde la carpeta principal del proyecto:
```bash
  python src/main.py

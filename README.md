# Gestor de Tareas en Python

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-yellow)
![Documentación](https://img.shields.io/badge/Documentación-Completa-green)

## Contenido

- [Descripción](#descripción)
- [Objetivo](#objetivo)
- [Funciones principales](#funciones-principales)
- [Requisitos](#requisitos)
- [Forma de ejecución](#forma-de-ejecución)
- [Documentación](#documentación)
- [Estado del proyecto](#estado-del-proyecto)
- [Datos del Estudiante](#datos-del-estudiante)

## Descripción

Este proyecto es una aplicación sencilla desarrollada en Python que permite gestionar una lista de tareas desde la consola. El usuario puede añadir tareas, visualizar las tareas existentes y eliminar aquellas que ya no necesite.

## Objetivo

El objetivo de este proyecto es poner en práctica conceptos básicos de programación en Python, como variables, listas, estructuras de control, bucles, entrada de datos por teclado y manejo básico de errores.

## Funciones principales

- Mostrar la lista de tareas.
- Añadir nuevas tareas.
- Eliminar tareas existentes.
- Salir de la aplicación.

## Requisitos

Para ejecutar este proyecto es necesario disponer de:

- Python 3.x instalado.
- Un editor de texto o IDE (Visual Studio Code, PyCharm, etc.).
- Terminal o consola de comandos.

## Forma de ejecución

1. Descargar o copiar el archivo `gestor_tareas.py`.
2. Abrir una terminal en la carpeta donde se encuentra el archivo.
3. Ejecutar el siguiente comando según el sistema operativo:

### Windows

```powershell
python gestor_tareas.py
```

o

```powershell
py gestor_tareas.py
```

### Linux / macOS

```bash
python3 gestor_tareas.py
```

Resultado esperado:

![Evidencia del funcionamiento](docs/img/imagen.png)

## Documentación

- [Manual de Usuario](docs/manual_usuario.md)
- [Manual Técnico](docs/manual_tecnico.md)

## Estado del proyecto

- [x] Programa principal (`gestor_tareas.py`)
- [x] README
- [x] Manual de usuario
- [x] Manual técnico
- [x] Evidencia del funcionamiento
- [ ] Guardar las tareas en un archivo
- [ ] Mejorar el manejo de errores (`except` específico)

## Datos del Estudiante

- Nombre: Kevin Andres Moreira Vincenti
- Carrera: Ingeniería Informática
- Semestre: Quinto

## Próximas mejoras

- Guardar las tareas en un archivo para que no se pierdan al cerrar el programa.
- Validar que la tarea no se agregue vacía.
- Agregar la opción de marcar una tarea como completada.

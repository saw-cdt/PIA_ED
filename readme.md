# Sistema de gestión de alumnos (PIA_ED)

Autores:

-   Lia Fernanda Pardo Mireles — 2096765
-   Alejandro Quintanilla Leal — 2010568
-   Angel Joseph Meraz Hernandez — 2067151
-   Luis Fernando Segobia Torres — 2177528

## Descripción

Proyecto en C++ que implementa un sistema de gestión de alumnos usando estructuras dinámicas (listas enlazadas, pila y cola). Provee un menú interactivo con operaciones para dar de alta alumnos, dar de baja (parcial/total), recuperar alumnos, generar reportes, modificar datos, controlar inscripciones mediante una cola ordenada y crear grupos equilibrados.

Características principales

-   Alta de alumnos con validación de campos (matrícula, nombre, edad, promedio, dirección, teléfono).
-   Baja parcial: mover alumno de la lista de activos a inactivos y apilar cambios recientes (permite deshacer).
-   Baja total: eliminar permanentemente al alumno (desde lista de inactivos).
-   Recuperar alumno: restaura desde la pila/lista de inactivos a la lista de activos.
-   Reportes: alumnos aprobados, porcentajes, datos generales, lista de inactivos.
-   Modificación de datos: cambio de matrícula, nombre, edad, promedio, dirección y teléfono.
-   Control de inscripciones: generar una cola ordenada por promedio y desencolar.
-   Crear grupos: repartir alumnos activos en N grupos de forma equitativa.

Estructura de archivos

-   `main.cpp` — código fuente principal con toda la lógica del proyecto.
-   `readme.md` — este archivo.

## Compilación y ejecución

Requisitos: compilador C++ moderno (g++/clang++)

Desde Linux/macOS (ejemplo con g++):

```bash
g++ -std=c++17 main.cpp -o PIA_ED
./PIA_ED
```

En Windows con Visual Studio o MinGW, compila el `main.cpp` con la herramienta que uses y ejecuta el binario generado.

## Notas sobre portabilidad

El código usa llamadas a `system("cls")` y `system("pause")` para limpiar la pantalla y pausar la ejecución, respectivamente. Estas llamadas son específicas de Windows. Para ejecutar correctamente en Linux/macOS, reemplaza:

-   `system("cls")` por `system("clear")`
-   `system("pause")` por `system("read -n 1 -s -p \"Presiona una tecla para continuar...\"`)` o implementa una función portable de pausa.

## Validación de entrada

El programa incluye utilidades `leerValor<T>(menor, mayor)` y `leerCadena()` para validar numéricos y cadenas no vacías, evitando entradas inválidas y datos extra en la misma línea.

## Uso (resumen del flujo)

Al ejecutar el programa aparecerá un menú con las opciones:

1. Alta de alumnos
2. Baja de estudiantes (submenú: baja parcial, deshacer última baja, baja total)
3. Recuperar alumno
4. Reportes (aprobados, porcentajes, datos, inactivos)
5. Modificación de datos
6. Control de inscripciones (cola ordenada)
7. Creación de grupos
8. Salir

El usuario interactúa por consola ingresando opciones y completando formularios solicitados.

## Ejemplo rápido

1. Compila el proyecto.
2. Ejecuta `./PIA_ED`.
3. Selecciona `1` para dar de alta un alumno y sigue las instrucciones.
4. Usa `4` → `1` para listar alumnos aprobados (promedio >= 70).

## Contacto

Proyecto realizado como parte de actividades del curso Estructuras de Datos.

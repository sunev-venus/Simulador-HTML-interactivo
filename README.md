#  Simulador de Asignación de Memoria (Best Fit vs. Worst Fit)

Este proyecto es una herramienta interactiva diseñada para visualizar y comparar cómo funcionan los algoritmos de gestión de memoria en los sistemas operativos. A través de una interfaz web intuitiva, los podemos pueden experimentar con bloques de memoria y procesos para entender la eficiencia y la fragmentación.

## 🔗 Repositorio y Acceso
* **GitHub:** [ https://sunev-venus.github.io/Simulador-HTML-interactivo ]
* **Desarrollado por:** Jesús Uc, Mario de la Fuente, Roberto Balmes y Venus Semino.

---
## Introducción
El simulador permite gestionar dinámicamente bloques de memoria física y asignar procesos de diferentes tamaños utilizando dos estrategias clásicas: **Best Fit (Mejor Ajuste)** y **Worst Fit (Peor Ajuste)**. El objetivo es proporcionar una comparativa en tiempo real sobre cómo cada algoritmo impacta en el aprovechamiento del espacio y la creación de fragmentación.

---

## Instrucciones de Uso

### ¿Qué se debe de hacer ?
1.  **Configurar la Memoria:** Ingrese el tamaño en KB en el panel de "Configuración de Memoria" y haga clic en "Agregar Bloque" para crear el mapa de memoria inicial.
2.  **Crear Procesos:** Ingrese el tamaño de los procesos que desea cargar en el sistema en "Configuración de Procesos".
3.  **Seleccionar y Asignar:** Elija un algoritmo (Best Fit o Worst Fit) y presione "Asignar Proceso". 
    > *(El simulador intentará asignar el proceso en ambos algoritmos simultáneamente para facilitar la comparación.)*
4.  **Reiniciar:** Puede limpiar la memoria o liberar los procesos en cualquier momento con los botones de control.

### ¿Qué va a observar?
* **Visualización Gráfica:** Bloques verdes para memoria libre y bloques con degradado (morado/azul) para memoria ocupada.
* **Panel de Estadísticas:** Porcentajes de fragmentación calculados dinámicamente.
* **Barras de Utilización:** Comparativa visual de cuánta memoria total está siendo aprovechada por cada método.

---


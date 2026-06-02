## Métricas de Pruebas

Las siguientes métricas se recogerán durante el transcurso de ejecución de las pruebas correspondientes a este hito, enfocadas en **Pruebas Unitarias (automatizadas en DEV)** y **Pruebas Funcionales (manuales de caja negra en QA)**.

### 1. Métricas de Cobertura y Diseño

* **Cobertura de requisitos:** $$\text{Cobertura} = \left( \frac{\text{Cantidad de requisitos probados}}{\text{Requisitos totales}} \right) \times 100\%$$

* **Cobertura de código (Code Coverage):** Target $\ge 85\%$  
  *(Porcentaje de código fuente cubierto por las Pruebas Unitarias en el ambiente DEV).*

* **Número de casos de prueba por requisito:** *(Cantidad de escenarios diseñados para validar cada funcionalidad).*

* **Cantidad de líneas de código:** *(Líneas de código efectuadas exclusivamente para la implementación de los casos de prueba unitarios).*

### 2. Métricas de Ejecución y Calidad

* **Número de casos de prueba ejecutados:** *(Total de pruebas de caja negra corridas de forma manual en el entorno controlado).*

* **Número de casos de prueba resueltos:** *(Cantidad de casos de prueba completados y cerrados tras su evaluación).*

* **Número de casos de prueba resueltos por requisito:** *(Distribución de casos finalizados según cada funcionalidad del sistema).*

* **Tasa de éxito de pruebas:** $$\text{Tasa de Éxito} = \left( \frac{\text{Casos de prueba exitosos}}{\text{Total de casos de prueba ejecutados}} \right) \times 100\%$$

* **Tasa de detección de defectos:** $$\text{Tasa de Detección} = \frac{\text{Defectos detectados en las pruebas}}{\text{Total de casos de prueba ejecutados}}$$

### 3. Métricas de Eficiencia y Esfuerzo

* **Esfuerzo por caso de prueba:** $$\text{Esfuerzo} = \frac{\text{Total de horas dedicadas}}{\text{Total de casos de prueba ejecutados}}$$

---

### Métricas en Estado "Pendiente" (Excluidas para el Hito 3)
* **Tiempo promedio de resolución de defectos:** Excluido temporalmente debido a que en el Hito 2 solo se formula el Plan de Pruebas de Integración y no se cuenta con un flujo continuo de re-testeos con el equipo de desarrollo.
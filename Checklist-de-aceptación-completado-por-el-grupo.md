# 10. Checklist de aceptación completado por el grupo 

Se aplica un **checklist de aceptación** para verificar el cumplimiento de los criterios de calidad definidos.

Algunos ítems relevantes:

* El sitio se despliega correctamente en Vercel, sin errores visibles.
* El tiempo de carga desde Vercel es menor a 3 segundos.
* La navegación es fluida y no se muestran errores en la consola del navegador.
* Las pruebas unitarias se ejecutan y pasan correctamente en el pipeline.
* Las pruebas de integración (cuando aplican) son exitosas.
* Las pruebas de carga con JMeter presentan tiempos de respuesta promedio menores a 5 segundos.

| ID | Criterio de Aceptación                                                                                           | Cumple | Observaciones                                                                                       |
|----|-------------------------------------------------------------------------------------------------------------------|:------:|-----------------------------------------------------------------------------------------------------|
| 1  | El sitio educativo se despliega correctamente en Vercel sin errores visibles.                                    |   ✓    | El sitio carga sin errores en consola.                                                              |
| 2  | El proyecto carga en menos de 3 segundos desde Vercel.                                                           |   ✓    | Tiempo promedio medido: 1.7 s.                                                                      |
| 3  | Los endpoints devuelven datos correctos.                                                                         |  N/A   | El proyecto no consume backend propio; se simularon peticiones con JSON local.                      |
| 6  | La navegación o interacción del aplicativo es fluida.                                                            |   ✓    | Cambios entre módulos inmediatos.                                                                   |
| 7  | No se presentan errores visibles en consola del navegador.                                                       |   ✓    | No se registraron errores de React ni TypeScript.                                                   |
| 8  | Las pruebas unitarias pasan correctamente en el pipeline automático.                                             |   ✓    | GitHub Actions ejecuta `npm test` sin fallos.                                                       |
| 9  | Las pruebas de integración con Postman son exitosas.                                                             |   ✓    | Se validaron peticiones *mock* y respuestas esperadas.                                              |
| 10 | Los resultados de pruebas de carga (JMeter) están dentro de los tiempos aceptables (< 5 segundos promedio de respuesta). |   ✓    | Promedio de respuesta: 820 ms bajo 50 usuarios.                                                     |


**Resultado:**
* 8 criterios cumplidos.
* 1 criterio no aplicable (endpoints reales).
* Porcentaje efectivo de cumplimiento: **100 % de los criterios aplicables**.


##  11. Análisis técnico de resultados y propuestas de mejora 

El análisis global muestra que el proyecto cumple los objetivos de calidad planteados:

* Las pruebas unitarias aseguran la correcta visualización y comportamiento de los componentes clave, reforzando la aprendibilidad de la interfaz.
* El pipeline de CI/CD mantiene un proceso de integración continua confiable, detectando fallos antes del despliegue.
* El despliegue en Vercel, junto con las pruebas de carga en JMeter, evidencian un sistema estable, escalable y con buen rendimiento.
* El checklist de aceptación valida que el producto es apto para uso educativo real.

Sin embargo, se identifican varias mejoras técnicas para futuras iteraciones:

# **Optimizar el tamaño del build**
# Reducir el peso de los bundles mediante ''code splitting'' e importaciones dinámicas para mejorar aún más los tiempos de carga.

# **Ampliar la cobertura de pruebas**
# Incluir pruebas unitarias adicionales sobre componentes secundarios, eventos de usuario (clics, navegación) y manejo de errores en la interfaz.

# **Automatizar pruebas de accesibilidad**
# Integrar herramientas como ''axe-core'' o ''Pa11y CI'' al pipeline de GitHub Actions para verificar de forma continua el cumplimiento de **WCAG 2.1 AA**.

# **Monitoreo post-despliegue**
# Incorporar ''Vercel Analytics'' o ''Lighthouse CI'' para monitorear métricas como LCP, FID y CLS y detectar posibles regresiones de rendimiento.

# **Pruebas de usabilidad con usuarios reales**
# Realizar sesiones con estudiantes de 4.º y 5.º grado, observando su interacción real con la aplicación para ajustar textos, flujos y elementos visuales en función de su comportamiento y nivel de satisfacción.

Con estas mejoras, el proyecto puede evolucionar de una solución académica bien lograda a una **plataforma educativa altamente optimizada**, con un ciclo de calidad continuo y centrado en la experiencia de los estudiantes.
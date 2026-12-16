# Gestor de Préstamos de Equipos y Libros

Aplicación para registrar, controlar y dar seguimiento al préstamo y devolución de libros, laptops, herramientas o equipos en una biblioteca, laboratorio o taller.

## Contexto del problema

En muchas bibliotecas escolares, laboratorios o talleres, el control de préstamos se lleva en hojas sueltas o cuadernos, lo que provoca:
- **Pérdida de visibilidad:** Es difícil saber rápidamente qué equipo o libro está disponible y quién lo tiene en ese momento.
- **Retrasos sin seguimiento:** Las fechas de devolución pasan desapercibidas y no se detectan entregas tardías a tiempo.
- **Errores de registro:** Los datos incompletos o duplicados dificultan auditar el estado real del inventario.

**Objetivo de la solución:** Centralizar el catálogo de recursos y el historial de préstamos para validar la disponibilidad antes de prestar, calcular fechas límite de devolución y mantener un registro ordenado y confiable.

## Análisis de requerimientos

### Requerimientos funcionales (RF)
- **RF-01 — Gestión de inventario:** Registrar nuevos libros o equipos (código, nombre, categoría, estado inicial: *Disponible*) y consultar el catálogo.
- **RF-02 — Registro de usuarios:** Registrar o consultar los datos del estudiante, docente o solicitante habilitado para pedir préstamos.
- **RF-03 — Registro de préstamo:** Seleccionar un recurso y un usuario, verificar que el recurso esté *Disponible*, asignar la fecha de préstamo y calcular la fecha prevista de devolución.
- **RF-04 — Registro de devolución:** Marcar el recurso como *Devuelto*, actualizar su estado a *Disponible* (o *En revisión / Dañado* si aplica) y registrar la fecha real de entrega.
- **RF-05 — Consulta y control de retrasos:** Listar préstamos activos, historial por usuario o recurso e identificar préstamos vencidos.

### Requerimientos no funcionales (RNF)
- **Usabilidad:** Formularios claros y pantallas sencillas para registrar préstamos y devoluciones en pocos pasos.
- **Integridad de datos:** Impedir prestar un recurso que ya se encuentra *Prestado* o *No disponible*, y exigir campos obligatorios.
- **Rendimiento:** Consultar disponibilidad y guardar movimientos de forma ágil.
- **Mantenibilidad:** Estructura de carpetas, código y base de datos ordenados y documentados en el repositorio.

## Diagrama de flujo de la aplicación

El siguiente diagrama muestra el recorrido principal al registrar un préstamo y validar la disponibilidad del recurso:

![Diagrama de flujo del gestor de préstamos]<img width="2352" height="3975" alt="diagrama-gestor-prestamos" src="https://github.com/user-attachments/assets/4dbb59ab-0acc-402e-8ac3-f75e066aa492" />



### Flujo paso a paso (para dibujar tu diagrama)
1. **Inicio:** El encargado o usuario abre el sistema y elige **Registrar préstamo**.
2. **Entrada de datos:** Ingresa o selecciona el código del equipo/libro, los datos del usuario y los días de préstamo.
3. **Decisión — ¿Recurso disponible?:**
   - **No:** Muestra un mensaje indicando que el recurso no está disponible (y quién lo tiene o cuándo vence) y vuelve al menú o fin.
   - **Sí:** Continúa al registro.
4. **Decisión — ¿Datos completos y usuario válido?:**
   - **No:** Solicita corregir o completar los datos faltantes.
   - **Sí:** Guarda el préstamo, calcula la fecha de devolución y cambia el estado del recurso a *Prestado*.
5. **Salida y fin:** Muestra la confirmación del préstamo con su fecha de devolución y finaliza el proceso.

## Tecnologías, instalación e integrantes

- **Tecnologías:** [Indica aquí tu lenguaje, base de datos o herramientas, por ejemplo: Python, MySQL, HTML/CSS o draw.io para el diagrama].
- **Instalación y uso:** [Escribe aquí los pasos para clonar, configurar y ejecutar el proyecto].
- **Integrantes:** [Nombres y roles de cada estudiante].


## AUTORAS
-Integrantes; Krista Peralta, Mery Tenecora
-Curso: 2do Informática A

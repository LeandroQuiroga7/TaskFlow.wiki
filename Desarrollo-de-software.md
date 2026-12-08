# _¿En base a lo trabajado en la cursada, cómo estructurar la gestión de este proyecto?_

### **1. TaskFlow como proyecto**

Según el PMI (2021), un proyecto es un esfuerzo temporal para obtener un producto, servicio o resultado único. TaskFlow cumple esas características:

* **Temporal:** tiene fecha de cierre, la defensa en la Mesa Examinadora.
* **Único:** es un sistema de gestión de tareas con backend en Django REST Framework y frontend en Angular.
* **Progresivo:** se fue construyendo y detallando por etapas.
* **Orientado a objetivos:** listar y registrar tareas, ampliado después a modificarlas y eliminarlas.
* **Con recursos limitados:** una persona.

### **2. Ciclo de vida: fases críticas aplicadas**

Se siguió el ciclo de vida de Pressman (2010) con las seis fases críticas de la cursada:

Fase | Aplicación en TaskFlow
-- | --
Análisis de requisitos | Se definió qué debía hacer el sistema: listar y registrar tareas, con una base MySQL con datos de ejemplo. Luego se agregaron editar, eliminar y mostrar la descripción.
Diseño | Arquitectura cliente-servidor: API REST (`/api/tareas/` y `/api/tareas/<id>/`) que consume un frontend Angular, organizado en servicio, componente y template. Modelo Tarea con título, descripción, estado y fecha de creación.
Implementación | Corrección de los errores del backend (models, serializers, views, urls) y del frontend, más las funciones nuevas, con código claro y nombres coherentes.
Pruebas y validación | Pruebas manuales de integración (frontend, API y base de datos) y de sistema y aceptación contra la consigna: listado, alta, edición, cambio de estado y eliminación, incluyendo casos de error (título vacío, tarea inexistente). No se hicieron pruebas unitarias automatizadas; es una mejora pendiente.
Despliegue | Instalación local documentada en el README: clonar, crear la base con `taskflow.sql`, configurar `.env`, migrar, y levantar backend y frontend. Se verificó clonando el repositorio desde cero.
Mantenimiento | La consigna parte de código con fallas, lo que es mantenimiento correctivo. Después se agregaron funciones y estilos, que es mantenimiento evolutivo.

### **3. Modelo de desarrollo: Incremental**

Para gestionar TaskFlow el modelo más adecuado es el Incremental (Pressman, 2010). Consiste en entregar el software en incrementos, cada uno operativo, que suman funcionalidad, y cada incremento pasa por todas las fases críticas. El historial del repositorio refleja ese enfoque, con seis pull requests, cada uno con una entrega parcial:

1. Estructura inicial del backend y script SQL.
1. Corrección de errores del backend.
1. Estructura inicial del frontend.
1. Corrección de errores del frontend y registro de tareas.
1. Edición y eliminación de tareas, más el README.
1. Estilos.

Frente a los otros modelos de la cursada:

* Cascada es lineal y de flexibilidad muy baja, y los errores se detectan tarde. No convenía porque el alcance se amplió durante el trabajo.
* Prototipado sirve cuando los requisitos son poco claros. Acá la base estaba definida, salvo detalles de interfaz.
* Espiral es el de mayor gestión de riesgo, pero es complejo y no apto para proyectos pequeños o simples.
* Incremental equilibra bien: entregas parciales y funcionales, menor riesgo total, y las partes más importantes primero (primero la API, después la interfaz).

Sus desventajas (difícil determinar el número de incrementos, requiere una buena arquitectura inicial) se mitigaron definiendo desde el principio la separación entre backend y frontend.

### **4. Fases críticas y costo de los errores**

Según la regla 1:10:100 (Labovitz y Chang, 1992, citada en el material de la cátedra), corregir un problema cuesta 1 en diseño, 10 en desarrollo y 100 en producción. Por eso se priorizó definir requisitos y diseño antes de programar, y probar en cada incremento. Los errores detectados en este proyecto, como `max_lenght` mal escrito, el campo `completado` del serializer contra `completada` del modelo, el `many=True` faltante en la lista, o `apiUrl` sin `this` en Angular, se encontraron y corrigieron durante el desarrollo, que es la etapa más barata posible, y no en producción.

### **5. Gestión del repositorio y la configuración**

Se usó Git con un flujo por ramas:

* `main`: versión estable, que recibe el trabajo recién al finalizar.
* `develop`: integración.
* `feature/Leandro-Quiroga`: rama de trabajo individual.

Cada incremento se integró a develop mediante pull request, con commits descriptivos. Para que el proyecto sea reproducible se versionaron el script `taskflow.sql`, el `requirements.txt`, el `.env.example` y el README con los pasos de instalación.

### **6. Gestión de riesgos (inspirada en el análisis de riesgos del modelo en espiral)**

Riesgo | Respuesta
-- | --
El entorno de quien evalúa es distinto | README paso a paso, script SQL y `.env.example`, probados clonando el repositorio desde cero
Cambios o ampliaciones de requisitos | Trabajo por incrementos, en ramas y con pull requests
Errores detectados tarde | Pruebas al terminar cada incremento

**Conclusión:** TaskFlow se gestionó como un proyecto incremental, con entregas parciales operativas, control de versiones por ramas y atención a las fases críticas. Así se detectaron los errores temprano, cuando corregirlos cuesta menos.

**Referencias:** Pressman (2010); Sommerville (2011); PMI (2021); Boehm (1988); IEEE (1998); ISO/IEC (2008).

[Ciclo de Vida del Proyecto de Software](https://docs.google.com/document/d/1miRNqNnrmFE6QCYp4Hf6ZS9Wj1oW8cEY/edit)

[Modelos Tradicionales](https://docs.google.com/document/d/1RCjBJcUTzcPeztcYYDgL_jQ6N8eA-s_I/edit)

[Fases Críticas del Desarrollo de Software](https://docs.google.com/document/d/1oC9R1MS7qYKv6R1Av4Q8jfUdg3Hnc0vq/edit)
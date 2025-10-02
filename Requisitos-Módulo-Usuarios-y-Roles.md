La gestión de usuarios debe ser un proceso estructurado para aplicar las políticas de préstamo y los permisos de acceso de manera coherente.

* El sistema debe registrar a los usuarios con la capacidad de categorizarlos por su rol en la universidad: estudiante, profesor, o personal administrativo, con la posibilidad de añadir otros roles como usuarios externos.

* Debe permitir la configuración de reglas de préstamo y otros permisos específicos para cada categoría de usuario.

* El sistema debe poder gestionar el registro de usuarios externos, incluyendo aquellos que no forman parte de la comunidad universitaria pero necesitan acceso a los servicios de la biblioteca.

* El sistema debe permitir la creación, modificación y eliminación de perfiles de usuario.

* Cada usuario debe tener un rol asignado: estudiante, profesor, personal administrativo o personal de biblioteca.

* El sistema debe permitir asociar a cada usuario con su información académica o laboral (carrera, departamento, entre otros).

* Permisos mínimos a definir:
  * view-search-module (Acceso al Módulo de Búsqueda)
  * manage-loans (Acceso a Préstamos y Devoluciones)
  * admin-full-access (Acceso total de Administrador/Catalogador)

* Creación de Roles:
    * Crear los cinco (5) roles requeridos en la base de datos con un seeder:
    * estudiante
    * profesor
    * personal-administrativo
    * bibliotecario
    * catalogador
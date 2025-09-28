Este módulo regula la interacción de los usuarios con el fondo físico y digital, y su correcta funcionalidad es clave para una experiencia de usuario fluida.

* El sistema debe gestionar de manera eficiente el préstamo y la devolución de material bibliográfico.

* El sistema debe registrar la fecha de préstamo y la fecha de devolución esperada.

* La lógica de préstamo debe ser configurable y dependiente del rol del usuario y del tipo de material. 

* El límites de cantidad y duración pueden variar según el tipo de usuario (estudiante, profesor, personal administrativo) y el tipo de documento (libro, revista, manual, monografía, video).

* Los usuarios con rol Externo solo tendrán préstamo interno.

* El sistema debe soportar la renovación de préstamos, con un límite configurable de renovaciones por material, y debe incluir una función de renovación automática si el material no ha sido reservado por otro usuario.

* Debe permitir a los usuarios reservar material que se encuentra prestado a otra persona, entrando en una lista de espera.

* El sistema debe permitir el proceso de devolución de un ejemplar.

* El sistema debe validar la devolución y actualizar el estado del ejemplar a 'disponible'.

* Se debe enviar correo a los usuarios que tengan préstamo vencido.


## Reglas de Préstamo por Rol de Usuario

| Rol de Usuario | Tipo de Material | Límite de Préstamo <br> (Documentos) | Duración <br> del Préstamo | Renovaciones <br> Permitidas |
| :--- | :--- | :---: | :---: | :---: |
| **Estudiante** | Libros | 5 | 3 días | 2 |
| **Estudiante** | Novelas | 2 | 10 días | 2 |
| **Estudiante** | Periódicos, Revistas | 6 | Interno | 0 |
| **Profesor** | Libros | 6 | 3 días | 2 |
| **Profesor** | Novelas | 2 | 15 días | 2 |
| **Profesor** | Periódicos, Revistas | 6 | Interno | 0 |
| **Personal Administrativo** | Libros | 5 | 3 días | 2 |
| **Personal Administrativo** | Novelas | 2 | 10 días | 2 |
| **Personal Administrativo** | Periódicos, Revistas | 6 | Interno | 0 |

---

### Notas Adicionales sobre el Préstamo

* Los días serán calculados según **días hábiles**.
* Las renovaciones solo están permitidas si **no hay lista de espera**.
* **Sólo los Libros, Tesis, Pretesis y Novelas tendrán préstamos externos, los otros tipos de documentos serán de préstamo interno**.
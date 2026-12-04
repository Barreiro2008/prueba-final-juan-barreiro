# Respuestas de la prueba

**a. ¿Qué diferencia hay entre fork, clone y rama?**
- **Fork:** Es hacer una copia de un repositorio en GitHub para trabajar aparte.
- **Clone:** Es descargar el repositorio de GitHub a mi computador.
- **Rama:** Es una línea de trabajo dentro del mismo repositorio para hacer cambios sin dañar `main`.

**b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?**
- `git revert` se usa cuando el commit ya se subió a GitHub y hay que deshacerlo creando un commit nuevo sin borrar el historial.
- `git reset --soft` se usa cuando el commit todavía está en local y uno lo quiere devolver para volver a hacer el commit.

**c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?**
- Si se agrega una funcionalidad sigue la versión `1.3.0`.
- Si se corrige un error sigue la versión `1.2.1` (aunque si ya iba en la 1.3.0 sería `1.3.1`).

**d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?**
Sirve para pedir que fusionen los cambios de una rama hacia `main`. Lo revisa otra persona para verificar que el código esté bien y no vaya a dañar lo que ya funciona.

**e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?**
No se deben subir archivos con contraseñas, llaves o archivos `.env`. Se evita creando un archivo `.gitignore` y poniendo ahí los nombres o extensiones de esos archivos.

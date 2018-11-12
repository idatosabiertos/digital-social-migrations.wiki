# Tips de la migracion:
- Es necesario setear un ownerId en projects y organisations sino va a romper la app
- Es importante que el dump de la migracion este en UTF8 sino el servidor de base de datos que estamos utilizando no lo va a levantar
- Se debe agregar una pk en la tabla organisations-projects ya que no tiene y el orm no lo interpreta
- Se debe agregar una pk en la tabla organisations-tags ya que no tiene y el orm no lo interpreta



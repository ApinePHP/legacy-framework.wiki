# Build Factories for Your Entities
*This article requires prior knowledge about [Entity Models](https://github.com/Youmy001/apine_framework/wiki/Entity-Model) and [Database Access](https://github.com/Youmy001/apine_framework/wiki/Connect-to-Database)*

A factory is a way to find and instantiate one or many entities from the database. It acceses to database to fetch corresponding data and build enities. It is the completion of the Data Access Layer(DAL) of VocalVideo and for entities. The entity instanciation is directly lent to the entity data mapper so the factory only include the required methods to find and lauch the instanciation.

### Basic Factory

The Factory Class on its own can't create anything. It only contains methods to ease database access in factories due to the lack of a generic all purpose data mapper. It is used by the `ApineFactory` class.

#### Methods

`Array ApineFactory::get_table_row(string $table_name, string $row_id)`

  *Deprecated* Returns a database table row from an id

`int ApineFactory::set_table_row(string $table_name, Array $ar_row)`

  *Deprecated* Adds a row to a table in the database

`null ApineFactory::update_table_row(string $table_name, Array $ar_row, Array $ar_cond)`

  *Deprecated* Updates a row to a table in the database

`bool ApineFactory::removeTableRow(string $table_name, Array $ar_cond)`

  *Deprecated* Deletes a row to a table in the database

### User Defined Entity Factory

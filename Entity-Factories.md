# Build Factories for Your Entities
*This article requires prior knowledge about [Entity Models](https://github.com/Youmy001/apine_framework/wiki/Entity-Model) and [Database Access](https://github.com/Youmy001/apine_framework/wiki/Connect-to-Database)*

A factory is a way to find and instantiate one or many entities from the database. It accesses to database to fetch corresponding data and build entities. The entity instanciation is directly lent to the entities so the factory only include the required methods to find and launch instanciations.

### Factory Interface

The `ApineEntityFactory` class on its own can't create anything. It's an abstract class containning methods to be implemented by concrete factories. Because it is a abstract class, the concrete factory must extend from `ApineEntityFactory`.

Concrete entities must implement these three methods :

`Boolean ApineEntityFactory::is_exists_id(string $a_id)`

Verify if an entry has the provided ID value

`ApineEntityModel ApineEntityFactory::create_by_id(string $a_id)`

Return an entity instantiated from the provided ID

`Liste<ApineEntityModel> ApineEntityFactory::create_all()`

Return a collection of instantiated every entries
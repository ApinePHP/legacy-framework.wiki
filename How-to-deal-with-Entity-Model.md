# How to deal with Entity Model
## From a basic Entity to the User Defined Entity
***
### Introduction

On APIne, an entity is a domain representation of an entry in a database table.

The entity implements the data mapper and the factory design patterns. The entity class is on its own a generic data mapper flexible enough for any type of entries. It is used to fetch data from the database and keep local changes until these are saved back to the database or deleted. However it is imposible to use it alone as it is only a member of the Data Access Layer(DAL), it is not the domain representation of the entry and it isn't part of your buisness logic. Through the Factory pattern it is possible to extend the DAL of the Entity by offering flexibility on the finding and creating procedure.

Its basic member is an ID which can be either an integer or a string depending on your database diagram. It also requires a table name in order to know where to fetch and write data. The Interface is there to standardize User Defined Entities by requiring few methods to be implemented — whose complement the data mapper design with the ability to create customized saving, deleting and loading procedures.

The APIne also includes a basic Entity class which extends the entity class and provides an rich and flexible interface for any kind of simple entity.

***

### Basic Entity

The Basic Entity is the type of Entity that is the least complex to use. However, it is closer to a data mapper than anything else. In facts, it is a simple overlay to the data mapper class. It works directly with the data stored in the mapper which are the same as those stored in the database. It means that any of your buisness logic code will be done outside of it.

#### Usage Example
`
<?php
    require_once(SCRIPT_PATH."/lib/entity/Entity.php");
    
    $foo=new Entity();
    $foo->initialize("Foo");
    $foo->setField("name","Cat");
    $foo->save();
    
    $bar=new Entity("Foo",$foo->getId());
    $bar->setField("name","Dog");
    $bar->delete();
?>
`
Users are one of the basic features of the framework however on their own they lack flexibility for larger projets built around users. In order to extend users, it is currently necessary to overwrite some parts of the APIne library which would result in compatibility issues and feature loss when upgrading APIne Framework. The goal of this new features is to allow to extend users without actually needing to modify anything. This feature also comes with important guidelines to follow in order to prevent any bugs due to the database.

## Configuration

This feature requires an optional entry in the framework section of the configuration file. This entry should contain the name of the module (name of the folder inside the `modules/` directory) in which the extended user and/or its extended factory is located, and the class name of the extended user class. The framework will then load the whole content of the folder as a core component of the framework.

### Example

    [runtime]
        user_class = "user/CustomUser"

### Effects

Not only the framework will load the whole module but it will also change the output across the session and user module. Per exemple, the default factory will return the extended user instead of the regular one. Idem for the session's get_user method.

## Usage

Data for the extended entity must not be saved on the same table than the basic user (`apine_users`). It is highly recommended to create a new table with an id column linked to the user id and containing field for the extended user.

### Example

    class CustomUser extends ApineUser {
         
         private $extended_entity;
         
         public function __construct ($a_id=null) {
             
             parent::__construct ($a_id);
             $this->extended_entity = new ApineEntity ('custom_users', $a_id);
             
         }
         
         public function get_property () {
             
             if ($this->loaded == 0) { 
                 $this->load(); 
             } 
             
             return $this->extended_entity->get_field('property');
             
         }
         
         public function set_property ($a_value) {
             
             if ($this->loaded == 0) { 
                 $this->load(); 
             } 
             
             $this->extended_entity->set_field('property', $a_value);
             
         }
         
         public function save () {
             
             parent::save();
             $this->extended_entity->save();
             
         }
         
         public function delete () {
             
             $this->extended_entity->delete();
             parent::delete();
             
         }
         
    }

## Extended Factories

Create a new factory extending `ApineUserFactorty` then add you own methods to it for you to use. On the other hand, the Framework will still use the default factory.

### Example

    class CustomUserFactory extends ApineUserFactory {
         
         // Have fun with your own custom factory methods
         
    }
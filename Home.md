# DMLite ORM

DMLite ORM is an [Object Relational Mapper](http://en.wikipedia.org/wiki/Object-relational_mapping) written in [PHP](http://php.net/) for [CodeIgniter 3](http://codeigniter.com/). It is designed to map your database tables into easy to work with objects, fully aware of the relationships between each other.

DMLite ORM is the simple ORM for CodeIgniter 3 made by looking at it's big brother DataMapper ORM (lastly) developed by [WanWizard](http://datamapper.wanwizard.eu/). After development of the original DataMapper stopped and CodeIgniter 3 was released, I've decided to make this project in order to easily transfer my code to CI3 (without rewriting everything). No code from the original DataMapper was used in making this ORM (except two functions from the inflector helper), although many ideas and concepts were borrowed from it.

Unlike original DataMapper ORM, which was a CodeIgniter library, this ORM is simply an extension to core *CI_Model* class.

## Features

* Everything is an object!
* Easy to setup, easy to use.
* Relations and their integrity are automatically managed for you.
* One to Many and Many to Many relations (fully) supported.
* Select data in the style of [Active Record](http://www.codeigniter.com/userguide3/database/query_builder.html) (with or without Method Chaining).
* In-table foreign-keys for singular relationships.
* The ability to include data from singularly related objects.
* The ability to query and include data from deep relationships.

## Support DMLite ORM

Please contribute to the code!
# Setting up

DMLite ORM is very easy to set up and use.

## Installation

All you need is [MY_Model.php](https://github.com/avramovic/DMLite-ORM/blob/master/application/core/MY_Model.php) file. Put it into your `application/core/` folder and start creating your models!

> Note: If you have changed [subclass prefix](http://www.codeigniter.com/userguide3/general/core_classes.html?highlight=prefix#extending-core-class) for custom classes, you will have to rename both the file to `YOURPREFIX_Model.php` and class itself to `YOURPREFIX_Model`!

## Tables

Consider having these tables:

1) books

`books` table holds published books. 

| id | title | isbn | year | 
| ---: | :----- | ----: | ----: | 
| 1  | Also sprach Zarathustra | 9789562919760 | 1883 | 
| 2  | The Teachings of Don Juan | 9780671787486 | 1960 | 

2) reviews

`reviews` table holds book reviews.

| id | name | text | book_id |
| ---: | :---- | :---- | -------: |
| 1  | Nemanja | Great book | 1 |
| 2  | Karolina | Very trippy experience | 2 |

Since each book can have many reviews but each review applies to only one book, this is the `one-to-many` relationship. Thus, this table has a foreign key `book_id` to reference book being reviewed.

3) authors

`authors` table holds book authors information.

| id | name | dob | cash |
| ---: | :---- | ---: | ----: |
| 1  | Friedrich Nietzsche | 1844 | 0 |
| 2  | Carlos Castaneda | 1925 | 9530 |

Now, since every book can have many (*more than one*) authors and each author can be author of many books, this is the `many-to-many` relationship and we need another table to join them.

4) authors_books

`authors_books` holds many-to-many relationships between two tables.

| id | author_id | book_id |
| ---: | ---------: | -------: |
| 1  | 1 | 1 |
| 2  | 2 | 2 |
| 3  | 2 | 1 |

The last row in this table is not correct because *Carlos Castaneda* wasn't even born when *Also sprach Zarathustra* was written, but is here only for the sake of example.

### Naming conventions

* table names must be lowercase, e.g. `books`
* table names must be in a `plural` form of the model name (Book->*books*)
* primary key must be named `id`, be of `INT` (BIGINT, or similar) data type and `AUTO_INCREMENT`
* join table names are made by joining names of the tables it is joining, sorting them alphabetically, e.g. `authors_books`
* foreign keys must be lowercase, with model name as a prefix, e.g. `book_id`

## Models

Models are simply PHP classes extended from `MY_Model` class. Here is an example for our tables:

1) Book

```php
<?php if ( !defined( 'BASEPATH' ) ) exit( 'No direct script access allowed' );

class Book extends MY_Model {

	//book can have many authors and many reviews
	public $has_many = array('author', 'review');

	//standard constructor
	public function __construct()
	{
		parent::__construct();
	}

	//custom method
	public function reverse()
	{
		return strrev($this->title);
	}
}
```
2) Review

```php
<?php if ( !defined( 'BASEPATH' ) ) exit( 'No direct script access allowed' );

class Review extends MY_Model {

	//review applies to only one book
	public $has_one = array('book');

	//standard constructor
	public function __construct()
	{
		parent::__construct();
	}

	//custom method
	public function reverse()
	{
		return strrev($this->name);
	}
}
```

3) Author

```php
<?php if ( !defined( 'BASEPATH' ) ) exit( 'No direct script access allowed' );

class Author extends MY_Model {

	//author can write many books
	public $has_many = array('book');

	//standard constructor
	public function __construct()
	{
		parent::__construct();
	}

	//custom method
	public function reverse()
	{
		return strrev($this->name);
	}
}
```

### Naming conventions

* all models must extend `MY_Model` class, or however you named the class, if you've renamed it
* model names must be lowercase, with only the first letter capitalized, e.g. `Book`
* model names must be in a `singular` form of table name (books->*Book*)
* model file names are written in lowercase, e.g. `book.php`

## Loading models

Contrary to the old DataMapper which was loading all models automatically, here you must load them manually OR list them in `application/config/autoload.php`
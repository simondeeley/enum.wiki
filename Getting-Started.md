ENUM requires `PHP 7.1` or higher to work as it uses its type-checking and return-type declarations to ensure a better and more consistent coding experience.

To install, run this command in terminal (or bash or whatever you use)

```
composer require simondeeley\enum
```

Once added to your project you can start using it in your classes via the accepted approach of a `use` statement:

```php
use simondeeley\Enum;
```

This package only provides one other usable item which is the interface describing the methods used in the Enum object and can be useful if you need to roll your own Enum object but still maintain compatibility with other `Type` objects. This interface is described in the file `EnumType`.
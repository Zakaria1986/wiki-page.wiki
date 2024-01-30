
## Null coalescing Operator and nullsafe operator

Using null coalescing operator, long if and else string can be avoided for example:

```````````````

$country =  null;
 
if ($session !== null) {
    $user = $session->user;
 
    if ($user !== null) {
        $address = $user->getAddress();
 
        if ($address !== null) {
            $country = $address->country;
        }
    }
}

```````````````

Short hand of null safecheck:

```````````````

$country = $session?->user?->getAddress()?->country;

```````````````


## Property visibilities: 

This is where you use strict mode of datatype for example if array use the key work 'array' if int use the work 'int' before declaring a variable. 


## Constructor property promotion

````````
class CustomerDTO
{
    public function __construct(
        public string $name, 
        public string $email, 
        public DateTimeImmutable $birth_date,
    ) {}
}

`````````

Now in PHP 8, properties can be use declared once in the constructor methods simply by adding visibility modifier, public or private. 

## Match() and Witch Statement:

In php 8 has Match statement that case achieve the same things as witch statement. but Match() function much of concise than witch statement. 

Example: ['https://stitcher.io/blog/php-8-match-or-switch'](https://stitcher.io/blog/php-8-match-or-switch)

## Attributes

Attributes are why to add metadata to your php code code. This is usually done using array with leading hash i.e.  #['atribute']

This attribute is used along with reflection class, which is a build in php object (class), use to gather information at the run time. 

['Reference'](https://stitcher.io/blog/attributes-in-php-8)

## trow new: 

this is replacement for try, catch error convention. working with null coalesce  for example:
```` $somenullablea ?? throw new invalidargumentException().  ````

## Str_contains('1 2 3 4','2'):

in PHP 7 strpost use to find matching string then check agaist boolean value, in php 8 uisng str_contains get the same result without adding extra effort. 
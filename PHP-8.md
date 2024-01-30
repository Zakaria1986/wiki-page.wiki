
## Null coalescing Operator 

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


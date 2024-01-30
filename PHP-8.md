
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

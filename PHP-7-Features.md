declare(strict_types = 1);

**Function initiates at the run time, this take two parameters:** ini_set('display_errors','1'); 

### **If you want strict type input for methods then the following line of code must be declared at the beginning of the file**

`` declare(strict_types = 1); `` 

**### Short hand if statement even made shorter by using '??' Null coalesce Operator. for example:**

`` $name = isset($_GET['name']) ? $_GET['name'] : 'Not Found'; ``

** Short hand of tannery: **

`` $name = $_GET['name'] ?? 'Not Found'; ``

### Groped Imports and Namespaces: 

Name space is used to group classes 

To import new class or library the work 'USE' used to import files and libraries, for example:

``namespace Test\Api\Smoke; ``

`` use \PHPUnit\Framework\TestCase; ``

Note:_ in php7 the namespace and imports are done slightly differently_


## Combined Comparison/Spaceship Operator:

`` <=> ``

##  Anonymous class in PHP 7:
`` $anonymou = new class ``

Classes can be extended by the use of keyword "extend" follow up by a class name. Which will inherit all the property of class and accessible by the current class. 


## Closure::call()

This is a way to bind a method/function to a class for example: 

`````````````````
 <?php 

class User { 
	private $username; 
	private $email; 

public function __construct($username, $email) { 
		$this->username = $username; 
		$this->email= $email; 
	} 
} 

$getUserEmail = function() { 
	return $this->username. ' email address is '.$this->email; 
}; 

$user = new User('abc','abc@gmail.com'); 

// Using PHP5 
$email = $getUserEmail->bindTo($user, 'User'); 
echo $email().' '; 

// Using PHP7 
echo $getUserEmail->call($user); 
?> 

`````````````````

## Error handling

When handling  error use error handling instead of exception. Error handling give you more information about the error. 

where as exception error handling is used for more of front end. 

Example of error handling block of code:

````````````````````
try { 
    $user = new User(); 
    run(null); 
  
// Use Error instead of exception to 
// generate custom error message     
} catch (Error $e) { 
    echo '<strong>Error on Line: '.$e->getLine().' in '
        .$e->getFile().'</strong>'. $e->getMessage().'<br>'; 
} finally { 
    echo 'Finally Ran...<br>'; 
} 
   
?> 

````````````````````


exception error handing example:


``````````````````````````````

try { 
    $user = new User(); 
      
    // Syntax error for var_dump in below line 
    $result = eval("var_dup(1);"); 
} catch(Exception $e) { 
    echo $e->getMessage(); 
} catch(Error $e) { 
    echo '<strong>'.get_class($e). ' on line '.$e->getLine() 
        .':</strong>'.$e->getMessage().'<br>'; 
} 
   
?> 

``````````````````````````````

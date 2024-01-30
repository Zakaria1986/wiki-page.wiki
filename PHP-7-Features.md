declare(strict_types = 1);

**Function initiates at the run time, this take two parameters:** ini_set('display_errors','1'); 

### **If you want strict type input for methods then the following line of code must be declared at the beginning of the file**

`` declare(strict_types = 1); `` 

**### Short hand if statement even made shorter by using '??' Null coalesce Operator. for example:**

`` $name = isset($_GET['name']) ? $_GET['name'] : 'Not Found'; ``

**### Short hand of tannery: **

`` $name = $_GET['name'] ?? 'Not Found'; ``
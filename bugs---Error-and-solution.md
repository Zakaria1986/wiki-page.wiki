### Array to string conversion:
This means  _print_r()_ function need to be used. example: echo print_r() o used var_dump(); 


Preg_match() error: needed an update line 1424 from 

\simple_html_dom.php on line 1378 from "/^[\w-:]+$/" to "/^[\w\-:]+$/";
\simple_html_dom.php on line 679 from $pattern = "/([\w-:\*]*)(?:\#([\w-]+)|\.([\w-]+))?(?:\[@?(!?[\w-:]+)(?:([!*^$]?=)[\"']?(.*?)[\"']?)?\])?([\/, ]+)/is"; to $pattern = "/([\w\-:\*]*)(?:\#([\w\-]+)|\.([\w\-]+))?(?:\[@?(!?[\w\-:]+)(?:([!*^$]?=)[\"']?(.*?)[\"']?)?\])?([\/, ]+)/is";

url: https://github.com/sunra/php-simple-html-dom-parser/issues/87

Note: library error, look into issues reported to the library. There might be a possible fixes. 
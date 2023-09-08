## Creating a PHP Environment
1. I created an index.php file to create a simple page to create a testing environment. My index.php file used the following code:
```
<a href="index.php?page=page1.html"><button>page1</button></a><br/>
<a href="index.php?page=page2.html"><button>page2</button></a><br/>
<a href="index.php?page=page3.html"><button>page3</button></a><br/>
<?php
$page = $_GET['page'];
echo "<div>";
if(isset($page))
{
  
  include("$page");
}
else
{
  echo "<p>select a page</p>";
}
echo "</div";
?>
```
2. I also created three simple html files containing arbitrary code, called page1.html, page2.html, and page3.html
  > * It is important to note that all of the files, including index.php, are in the same directory

3. Using the ```php -S``` command can be used to create an adhoc-web server that can interpret PHP code. 
  > * Using the command ```php -S 127.0.0.1:9000``` opens connections to the local address on port 9000.
# Local File Inclusion


# Remote File Inclusion
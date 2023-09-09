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

4. Browsing to 127.0.0.1:9000/index.php in a browser will open the webpage for the index.php file. There are also buttons to navigate to page 1, page 2, and page 3, all which navigate to their associated html file.

# Local File Inclusion
When a button is clicked to navigate to page 1, 2, or 3, the URL changes to reflect this. An example of the URL when on page 1 is shown in the screenshot below.
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/a39c42bb-d77e-4b67-b162-d582bd97f8b2)

There is a vulnerability here where the URL can be manipulated to show the contents of files that the user is not meant to see from the web page. For example, the url ```127.0.0.1:9000/index.php?page=../../../etc/passwd``` can be used to show the contents of the /etc/passwd file. The image below shows what the URL looks like in the URL bar.
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/b15ec759-6e13-4d03-a928-7db6479370ad)

That is the Local File Inclusion vulnerability. In that example, someone could get information that they are not supposed to see. Another example is with the url ```127.0.0.1:9000/index.php?page=../../../etc/os-release```. That URL will show the contents of the os-release file, which includes information about the operating system of the device hosting the web server.

# Remote File Inclusion

## Setup
I took the following steps to set up an environment to test remote file inclusion:
- Create an html file called rfi.html, containing arbitrary code.
- Copy the php.ini file into the directory containing all my other file inclusion filed
  - > Note: On my system, I had to copy php.ini from /etc/php/8.1/cli/php.ini
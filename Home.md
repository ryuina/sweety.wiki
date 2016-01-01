Welcome to the sweety wiki!




# What is a PHP File?
`PHP files can contain text, HTML, CSS, JavaScript, and PHP code`

`PHP code are executed on the server, and the result is returned to the browser as plain HTML`

`PHP files have extension ".php"`

# php form
    <?php
    // PHP code goes here
    ?>
A PHP file normally contains HTML tags, and some PHP scripting code.
like this
> 
<div class="w3-code notranslate">
	&lt;!DOCTYPE html&gt;<br>
	&lt;html&gt;<br>
    &lt;body&gt;<br><br>
    &lt;h1&gt;My first PHP page&lt;/h1&gt;<br><br>
	<span class="marked">&lt;?php<br>
	echo &quot;Hello World!&quot;;<br>?&gt;</span><br><br>
    &lt;/body&gt;<br>
    &lt;/html&gt;
</div>
>

**Note**: PHP statements end with a semicolon (;).

## comments
>
<HTML>
<HEAD>
<style>
html,body {
    font: 15px Consolas,'Courier New',Verdana, Arial, Helvetica;
}
</style>
</HEAD>
&lt;!DOCTYPE html><br>&lt;html><br>&lt;body><br>&nbsp; <br><FONT COLOR=#ff0000>&lt;?php<br>// This is a single-line comment<br><br># This is also a single-line comment<br><br>/*<br>This is a multiple-lines comment block<br>that spans over multiple<br>lines<br>*/<br><br>// You can also use comments to leave out parts of a code line<br>$x = 5 /* + 15 */ + 5;<br>echo $x;<br>?&gt;</FONT><br>&nbsp; <br>&lt;/body><br>&lt;/html><br>

</HTML>
>

## cases
In PHP, all keywords (e.g. if, else, while, echo, etc.), classes, functions, and user-defined functions are NOT case-sensitive.
>
<div class="w3-code notranslate">
    <span class="marked">&lt;?php<br>
	ECHO &quot;Hello World!&lt;br&gt;&quot;;<br>echo &quot;Hello World!&lt;br&gt;&quot;;<br>
	EcHo &quot;Hello World!&lt;br&gt;&quot;;<br>?&gt;</span><br><br>
</div>
>

_However; all variable names are case-sensitive._


***

## Variables
**In PHP, a variable starts with the $ sign, followed by the name of the variable:**

`$txt = "Hello world!";`

**A variable can have a short name (like x and y) or a more descriptive name (age, carname, total_volume).**

Ex)
>
<div class="w3-code notranslate">
&lt;?php<br>
$txt = &quot;W3Schools.com&quot;;<br>
	echo &quot;I love &quot; . $txt . &quot;!&quot;;<br>?&gt;
</div>
>

result)

`I love W3Schools.com!`

this makes same result also

`echo "I love " . $txt . "!";`

**can deal with multiple variables**

>
<?php<br>
$x = 5;<br>
$y = 4;<br>
echo $x + $y;<br>
?>
>

**PHP automatically converts the variable to the correct data type, depending on its value.**

**Variables have its scope**
PHP has three different variable scopes:

* local
* global
* static

Ex)

>
<div class="w3-code notranslate">
	&lt;?php<br>$x = 5; // global scope<br><br>function myTest() {<br>&nbsp;&nbsp;&nbsp; // using x 
	inside this function will generate an error<br>&nbsp;&nbsp;&nbsp; echo 
	&quot;&lt;p&gt;Variable x inside function is: $x&lt;/p&gt;&quot;;<br>} <br>myTest();<br><br>echo 
	&quot;&lt;p&gt;Variable x outside function is: $x&lt;/p&gt;&quot;;<br>?&gt;
</div>
>

Result) 

`Variable x inside function is:`

`Variable x outside function is: 5`

Ex) "using global variables"

>
<div class="w3-code notranslate">
&lt;?php<br>
$x = 5;<br>$y = 10;<br><br>
function myTest()
{<br>
&nbsp;&nbsp;&nbsp; global $x, $y;<br>
&nbsp;
&nbsp;
$y = $x + $y;<br>
}<br><br>
myTest();<br>
echo $y; // outputs 15<br>
?&gt;
</div>

another way; `$GLOBALS['y'] = $GLOBALS['x'] + $GLOBALS['y'];`


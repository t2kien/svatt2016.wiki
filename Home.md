source code:<br />
<blockquote class="tr_bq">
&nbsp;&nbsp;&nbsp; function checksig($filename, $timestamp, $sig, $secretkey)<br />
&nbsp;&nbsp;&nbsp; {<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $realsig = substr(md5($filename.$timestamp.$secretkey),0,16);<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; if ($sig == $realsig)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $filename = './'.str_replace('/','',$filename);<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; readfile($filename);<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; die(0);<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; echo "Invalid Signature!";<br />
&nbsp;&nbsp;&nbsp; }<br />
<br />
$secretkey = "XXXXXXXXXXXXXXXXXXXXXXXXX";//This is not real $secretkey, ignore it !!!<br />
echo "<html><br />&nbsp;&nbsp;&nbsp; <title>Web100</title><br />&nbsp;&nbsp;&nbsp; <body><br />&nbsp;&nbsp;&nbsp; <br />Dare to read flag.php???<br /><br />&nbsp;&nbsp;&nbsp; <a href="https://www.blogger.com/web100.php?filename=test.php&amp;timestamp=13371337&amp;sig=d7a52c3ed325ef19">Click me</a><br /><br />&nbsp;&nbsp;&nbsp; </body>";<br />if (isset($_GET['filename'])&amp;&amp;isset($_GET['sig'])&amp;&amp;isset($_GET['timestamp']))<br />&nbsp;&nbsp;&nbsp; {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; checksig($_GET['filename'],$_GET['timestamp'],$_GET['sig'], $secretkey);<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; die(0);<br />&nbsp;&nbsp;&nbsp; }<br />echo "Something's missing!!";<br />echo "</html>";<br />

?&gt;

</blockquote>
This task is exploited based on the PHP operator and expected Behavior of PHP equal to operator.<br />
take a look at function checksig. In this function, there is a comparison<br />
<blockquote class="tr_bq">
&nbsp;if ($sig == $realsig)</blockquote>
<br />
$sig is a signature that we send to server and $realsig is the calculated signature. Server will compare 2 values to decide whether or not the signature is correct.&nbsp; <br />
Since the coder use the operator == to compare 2 strings, we can exploit it via the way php performs the comparison operand. When using this operator (==), <i>the comparison will be performed based on the active types of the operands. If the operands are strings or nulls, they are compared as strings, if eithers is a Boolean, they are converted to Boolean values and compared, and otherwise they are converted to numbers and compared. [Advanced PHP programming - George Schlossnagle]</i><br />
<br />
let's take an example "0e1" ==&nbsp; "0". This operand will return True even the two strings are different.<br />
in this case, with the left side, "0e1", php considers it as a scientific notation, and treats it as 0*10^1 = 0 first, then the right side also will be converted form "0"(string) to 0 (number) (since the left side is considered as a number). from now, php will compare these 2 numbers and return the true result.<br />
<br />
Then, we just pass the filename argument as "flag.php", sig=0 and the value of timestamp will be varied until we get the flag (when the real calculated signature contains "0exx" (xx must be the number) at the beginning.<br />
<br />

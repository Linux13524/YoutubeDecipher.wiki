# Load Decipher JavaScript:
The decipher function is stored in a JavaScript file.

**Needs:** Youtube video HTML string  
**Gives:** JavaScript file ("s.ytimg.com/**path-to-javascript**")  

**RegEx:**
<pre>(ytplayer.config\s=\s{.*"assets":({.*?}))</pre>  
**RegEx Match (Group 2):**
<pre>{ "css" : ... , "js" : <b>path-to-javascript</b> }</pre>  

# File Inclusion:

To start the website I copied the code from the assignment page

`<html>
`
`<body>
`
`<!--StartFragment-->`
`<a href="index.php?page=page1.html"><button>page1</button></a><br/><a href="index.php?page=page2.html"><button>page2</button></a><br/><a href="index.php?page=page3.html"><button>page3</button></a><br/><?php$page = $_GET['page'];echo "<div>";if(isset($page)){   include("$page");}else{  echo "<p>select a page</p>";}echo "</div>";?>`
`--`


`<!--EndFragment-->
`
`</body>
`
`</html>`

And I used this simple code for the HTML pages:

`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
    `<meta charset="UTF-8">`
    `<title>J's Test Site</title>`
`</head>`
`<body>`
    `<h1>Welcome to J's Test Site</h1>`
`</body>`
`</html>`

The text on each page was changed slightly each time.

![image](https://github.com/user-attachments/assets/007bea6a-27a3-4e33-84d1-acc0bf86b6cc)

***
# Deliverable 1:

![image](https://github.com/user-attachments/assets/f314c0bf-fdce-4d01-8c66-b1a87843639e)

For context, this output can happen for many reasons such as: Lack of input validation, improper file handling, a directory traversal vulnerability, or just a misconfigured web server to name a few reasons.

***
# Deliverable 2:

![image](https://github.com/user-attachments/assets/cca84231-5c6f-4c82-93e8-1cf864a2fab8)

To get it to show this output all I had to do was use the same method as last time with "os-release" at the end of the URL. This happens because of the same reasons listed above.

***
# Deliverable 3:


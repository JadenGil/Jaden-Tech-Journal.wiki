# Editing the php code to include "rockyou.txt"

`<form id="logform" method="post">`
  `<div>`
      `Search Term: <input type="text" name="search">`
  `</div>`
  `<div class="full-width"><br>`
      `<button type="submit">Search</button>`
  `</div>`
`</form>`

`<?php`
`if (isset($_POST['search'])) {`
    `$searchterm = $_POST['search'];`
    `echo "<div>";`
    `echo "<h1>Search term: " . $searchterm . "</h1>";`
    `echo "</div>";`

    `echo "<pre>";`
    `passthru("grep " . $searchterm . " /usr/share/wordlists/rockyou.txt");`
    `echo "</pre>";`
`}`
`?>`

When you run `php -S 127.0.0.1:9000 -c grepper.php` you should be able to search the "rockyou.txt" wordlist like so:

![image](https://github.com/user-attachments/assets/3a3b1cee-2a09-4f13-8b80-70591f9e3cbb)

***
# Command Injection:

![image](https://github.com/user-attachments/assets/fcfe2864-fd19-4c2d-befc-456a6135f0d0)

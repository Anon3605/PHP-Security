# PHP Worker

Now let's see inside PHP-FPM, superglobal and exactly where attacker input enters the program because that's the situation where we can see if the vulnerability and exploiting the issues.

When PHP-FPM takes the request and it fills the superglobals, automatic variables holding client-controlled data. 
* ```$_GET```: query-string params (?id=5)
* ```$_POST```: form body fields
* ```$_COOKIE```: cookies, incl. PHPSESSID
* ```$_REQUEST```: GET + POST + COOKIE merged (sloppy; source of bugs)
* ```$_SERVER```: headers and server info (```$_SERVER['HTTP_USER_AGENT']```, also attacker-controlled, people forget)
* ```$_FILES```: uploaded files

The core rule is every one of these is 100% attacker controlled and cannot be trusted. Any superglobal value is a string that attacker uses for exploitation. All done from the browser. A vulnerability is almost everytime a superglobal value reaching a dangerous sink without the validation that needs. Like the DB using SQLi, the page using CSS, the filesystem with path traversal and the shell like command injection.

Let's trace the code:

```php
$username = $_POST['username'];
$password = $_POST['password'];
$query = "SELECT * FROM users WHERE username = '$username' AND password = '$password'";
```

Here ```$_POST['username']```, ```$_POST['password']``` are the untrusted source. 

## Think... Will you?

1. The query wraps the value in single quotes: username = '$username'. If I submit the username alice' -- (note trailing space), write out the exact final string the DB receives, and tell me what the -- does to the rest of the line.
2. Given that, what do I type in the username field to log in as the first user in the table without knowing any password? Explain why your payload works, referencing the quote you're closing.
3. Separate from injection: the code does WHERE password = '$password' against the stored value. What does that tell you about how passwords are stored, and why is that independently a critical finding even if the SQLi were fixed?


## Note: The 9 PHP Superglobals

|Superglobal|Purpose & Data Stored|Common Use Case|
|----------------|-------------------------------|-------------------|
|$GLOBALS|References all variables available in the global scope.|Accessing or modifying global variables from inside a function.|
|$_SERVER|Holds information about headers, paths, and script locations.|Checking the request method ($_SERVER['REQUEST_METHOD']) or current script path.|
|$_GET|Collects data sent via URL query parameters (HTTP GET).|Handling search queries, pagination, or non-sensitive filters (e.g., page.php?id=5).|
|$_POST|Collects data sent in the HTTP request body (HTTP POST).|Processing HTML form submissions and sensitive data like passwords.|
|$_REQUEST|Contains the merged contents of $_GET, $_POST, and $_COOKIE.|Retrieving input regardless of how it was sent (though using $_GET or $_POST directly is safer).|
|$_FILES|Stores metadata and temporary paths for items uploaded via HTTP POST.|Handling file uploads from HTML forms (enctype="multipart/form-data").|
|$_COOKIE|Holds values of HTTP cookies sent by the client's browser.|Remembering user preferences or tracking identifiers across visits.|
|$_SESSION|Stores user-specific variables on the server across multiple pages.|Maintaining user login states and shopping carts (requires session_start()).|
|$_ENV|Contains environment variables passed to the PHP parser.|Reading server configurations, database credentials, and API keys.|

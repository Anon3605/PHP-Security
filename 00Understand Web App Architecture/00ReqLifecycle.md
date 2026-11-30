# The Request Lifecycle

Where the state actually lives?

## Concept

When you log in and exactly one HTTP request matters and that is a POST. And the browser build it like this:

```http
POST /login HTTP/1.1
Host: arafatsarkar.vercel.app
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=abc123

username=alice&password=hunter2
```

The DNS and TLS handshake happens before this and the session is cached, so they are not part of per request flow. DNS and TLS is the setup for web communication. 

## Internal Mechanism

Nginx recieves on 443, terminates TLS and looks at the path. So if that's a static file like .css or .jpg, then it serves itself and stops. If it's PHP then nginx doesn't run it. It forwards the request over FastCGI to PHP-FPM with sockets like localhost:9000 or /run/php/php-fpm.sock. Nginx is a routing or traffic director and the interpretor and database client is someting else.

PHP-FPM is a pool of pre-swaped PHP woker processses where each takes a request, creates the superglobals like,
* ```$_POST['username']```
* ```#_SERVER```
* ```$_COOKIE```
and executes the script. PHP is interpreted the source is compiled to opcodes at runtime and cached by OPcachee. No seperate build step, no binary like C or C++.

The app is the PHP code, not the nginx. This opens it's own connection to database like MySQL on 3306 port and ususally on a private network like localhost. Runs the query, checks the result and this is the only thing that interact with the Database. 

On valid credentials the app calls the ```session_start()``` and PHP geneerates a random session ID. This writes the real session data to the server side storage by defalut flat files unless someone changes the configuration like ```/var/lib/php/sessions/``` or Redit in real deployment using:
* user_id
* role
* is_authenticated
and attaches ```Set-Cookie: PHPSESSID=<id>``` to the response.

Response travels from PHP-FPM->nginx->browser. Browser stores the cookie and everylater request automatically carries ```Cookie: PHPSESSID=<id>```, and the server knows exactly who the fuck you are checking the cookies. 

## Attacker Prespective

So basically the browser holds the pointer not the data itself. Standard servers onlu contains the session and cookie or session ID is contained by the browser or a claim ticket. The server trust the ticket. 

3 consequesnces that I live my life on:
* Whoever posseses a valid session ID is that session. So that's session hizacking in one sentence and why coolies need ```HttpOnly```, ```Secure``` and ```SameSite```?
    * JS can't read a site without ```HttpOnly```, so it's a must.
    * ```Secure``` means HTTP only.
    * ```SameSite``` is for the CSRF defense. 
* A client can lie about everything except the session ID's validity. The server must re-verify every claim. 
* Some stacks put the actual data in the cookie, signed or encrypted. Now the browser holds the state itself. This is different attack surface and entirely another category. Tampering, weak signing keys. alg:none. Knowing which model an app uses is on of the first recon I go with. 

## Think... Will you?

1. In the correct chain I gave above, which single component opens the connection to the database? And why does it matter to an attacker that it's not nginx?
2. A server-side session stores the role on the server. If an attacker steals a victim's ```PHPSESSID``` cookie and pastes it into their own browser, do they get the victim's role? Tell me why going through the chain, using the pointer-vs-data idea.
3. But the app uses a JWT in the cookie that encodes ```{"user":"alice","role":"user"}```. The attacker edits it to ```"role":"admin"```. Does it work? What one thing determines the answer?

**Answer 01:** IT's the PHP-FPM or specifically the app code running inside the worker opens the DB connection. Nginx doesn't matter to the attacker because nginx has no fucking idea where the databse is or the database says. It's a pipe for PHP resources, the dumb one. DB driven decisions like the right password or user own invoices happens inside the PHP layer, not the proxy (BTW,NGINX is a proxy.) **Access Control** and **Injection Control** bugs stays in app and nginx misconfig is  aseparate surface where developers leaks their sensitive paths or leaks headers. 

**Answer 02:** Yes, paste stolen PHPSESSID in the browser will give away the access. The server just looks up the ID and hands back whatever the data it points to. It never re-check who presented the ticket. The ID is a random, unguessable token, not a hash of anything meaningful. The security rests on secrecy and randomness entirely. That's why two things kills this in practice, 
* The Cookie flags: ```HttpOnly```, ```Secure```, ```SameSite```
* Session Binging/Randomness

Cookie flags stops the theft and binding creates the ID on login and sometimes tie it with a context loosely. 

**Answer 03:** Nope, it'll not work. Here's why, with a JWT token, the server typically doesn't hit the DB at all to check the role. That's the entire selling point of JWT or JSON Web Token. They self contained. The server reads the role out of the token itself. 
A JWT is three base64 paths:
* header
* payload
* signature

or together: ```header.payload.signature```
Suppose a JWT token: ```eyJhbGci.eyJ1c2VyIjoiYWxpY2UiLCJyb2xlIjoidXNlciJ9.SflKxwRJ```
Don't think this is that small, trust me, for god sake I am always tired when I'm typing like this.

A valid I found from google: 
```eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkphbmUgRG9lIiwicm9sZSI6InVzZXIiLCJpYXQiOjE3MDAwMDAwMDAsImV4cCI6MTg5MzQ1NjAwMH0.fJhtxpsXdH2g4lBU9ifoYJlnSxwWSlCVWxt1FgwVIl0```

First part: ```eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9```
```JSON
{
  "alg": "HS256",
  "typ": "JWT"
}
```
Second part: ```eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkphbmUgRG9lIiwicm9sZSI6InVzZXIiLCJpYXQiOjE3MDAwMDAwMDAsImV4cCI6MTg5MzQ1NjAwMH0```
```JSON
{
  "sub": "1234567890",
  "name": "Jane Doe",
  "role": "user",
  "iat": 1700000000,
  "exp": 1893456000
}
```

Third part: ```fJhtxpsXdH2g4lBU9ifoYJlnSxwWSlCVWxt1FgwVIl0``` which is a HMACSHA256 signature with encoded header and encoded paylod and the secret which is 256 bit. 

And yeah, encoded data and plain data has no difference, encrypted is one thing, encoded is another. Just remember, encoded == plain data.

Here we need to know , does the server actually verify the signature and is the signing key strong and secret? if so, the changing ```'role'='admin'``` won't do a damn. 

Three ways to find if the process will work or not. As an attacker, let's learn where it won't work, yaaahoooooo. less go babyyy:

1. ```alg: none``` and some libraries honor a header that says this toke is unsigned. Attacker will set ```alg: none```, strips the signature, edit role to admin and the dumb bitch ass server will accept it. A real, repeated, common historic bug. 
2. Weak secret: Crack it with a hashcat and forge valid signature with it. I mean the server has random funiction for a reason right?
3. Algorithm Confusion: The server expects asymmentric signing but the trick is veryfying with the public key as an HMAC secret. And yeah you know, the public keys isn't a secret. Forge it anyway. 

So basically you can't cause the signature stops the attacker. A penetration tester's job is to test whether the signature is actually engorces as developers misconfigure it cause they bunked the math classes and developed fear from cryptography. **Never assume the crypto is on. Verify it**

**The server trusts a token (session ID or JWT). Everything else the client sends is an unverified claim. Your job is to find every place the server forgot to re-verify a claim it should have.**
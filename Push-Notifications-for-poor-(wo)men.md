My website is hosted by one.com and I like to offer push notifications for my blog. I cannot alter the server. I could use some free plugin.

But:

How do I describe in my data security description thing what exactly happens in the browsers of my readers? I want simple and plain javascript. Ideally with an invitation to my readers to check it.

I implemented three parts:

-frontend in plain javascript to subscribe and unsubscribe push notifications 
-- First generate your key files with genkey.sh
-- Requires openssl (should be on your mac OS)
-- just take index.html as a starter. 

-php backend to store (and retrieve) this subscriptions into a MariaDB 
-- create a table first: CREATE TABLE `subs` (
 `endpoint` VARCHAR(255) NOT NULL,
 `expirationTime` VARCHAR(45) NULL,
 `keysP256dh` VARCHAR(255) NOT NULL,
 `keysAuth` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`endpoint`));
-- set your dbname, servername, username and password in the header.

-python script to send the notifications
-- do it in virtualenv
-- pip install pywebpush first
-- adapt main.py as you like.


Don't know what to write more.

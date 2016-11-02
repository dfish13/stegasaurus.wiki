
##Resolving issues with migrations when pulling commit c25d39f after stega.py was integrated into the site##

![screenshot](http://i.imgur.com/HcUScEV.png)

While postgresql is on, type `psql` in your command line to start psql shell.

`DROP DATABASE steganography;`

`CREATE DATABASE steganography;`

`ALTER ROLE team SET client_encoding TO 'utf8';`

`ALTER ROLE team SET default_transaction_isolation TO 'read committed';`

`ALTER ROLE team SET timezone TO 'UTC';`

`ALTER USER team CREATEDB;`

`GRANT ALL PRIVILEGES ON DATABASE steganography TO team;`

`\q`

Then in the `site` directory type `python manage.py makemigrations`

Then `python manage.py migrate`

If you got no errors, try running the site again with `python manage.py runserver` and going to the encrypt page.

***

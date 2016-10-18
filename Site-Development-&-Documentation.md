##Setting Up for Local Development for the First Time (Mac, but similar for Linux)##
If you have not gone through this set up please follow it thoroughly!

***

###Pre-requisites (Get these if you do not have them already!)###
**Get Python 3.0 or newer**

<https://www.python.org/downloads/>

**Get git**

I recommend getting Homebrew for installing packages on mac (<http://brew.sh/>)

If you have Homebrew just type `brew install git` into your command line.

If you do not have Homebrew, <https://git-scm.com/book/en/v1/Getting-Started-Installing-Git>.

**Get PostgreSQL**

Mac: <http://postgresapp.com/>

Other: <https://www.postgresql.org/download/>

**Get VirtualEnv**

Once you have Python on your system type `pip3 install virtualenv` into your command line. Virtualenv will let you create a virtual environment for you to install packages into for development.

###Set Up a PostgreSQL Database###

Once you installed PostgreSQL, launch it.

On mac you should see this window, and a small elephant in your top bar:

![PostgreSQL Window](http://i.imgur.com/AikBe9v.png)

cd into a directory you want to work out of






Do your work in a new branch!! **Do not work directly out of master.** Let Deborah know if you plan on merging site changes from site-dev or another branch to master before you do. If you need help doing this let someone know.

When you pull from this repository, in the main level of it you will see a requirements.txt file. This has the required dependencies to be able to work on the site (aka Django mainly). Just to keep things consistent, if you haven't already installed Django, you can run `pip install -r requirements.txt` to get the same version I have been using to work on the site. Or you can open the `requirements.txt` file and check the Django version and pip install it manually within your virtual environment. If you need help setting up a virtual environment just ask!


***

## Stegasaurus Django Site Breakdown ##
If you get curious and look through the Site folder in this repo you will notice there is a directory called `main` and a directory called `stegasaurus`. `stegasaurus` is the Django project overall. The directory called `main` is our "main app" which holds all of our views, templates, forms, etc. for the site.

***

## How to Run and Work on the Stegasaurus Web App Locally on Your Machine ##
(Assuming Linux/Unix or OSX environment... let me know if you have issue with Windows we can try there.)

Once you have all of the files pulled from the repo, go into the site directory within the repo with `cd site`.

You should now be in `stegasaurus/site/`. If you do `ls` you should see `manage.py` among a couple of other files - this means you are in the right place. From where you are execute this command `python manage.py runserver`. You should see the following message in your terminal:

![Screenshot of runserver](http://i.imgur.com/eyL02Hv.png)

If you do, open your browser and go to `http://127.0.0.1:8000/`. You should now be able to interact with the site.

**To access the admin side of the site:**
Go to `http://127.0.0.1:8000/admin`


***


##Paths to important directories and files needed to work on the site are listed below.#

Site/Database Settings: `cd site/stegasaurus/settings.py`

Database Models: `cd site/main/models.py`

Adding/Modifying Views: `cd site/main/views.py`

Site URLS: `cd site/main/urls.py`

Site Templates (html): `cd site/main/templates/main/<page>.html`

Site Static Files (images, CSS, JavaScript ...): `cd site/main/static/main/`





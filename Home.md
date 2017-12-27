Welcome to the Axxelerate wiki!

Tools Used:

For this project we will be implementing a search engine. We'll figure out how to best store the neccessary information in MariaDB, collect data from a limited number of pages, and create a simple web server and web interface for quering our database.
One of the things that makes or breaks a search engine is the quality of its ranking. We'll likely start with a really simple ranking system and see how much time we have left after that.

Technologies we expect to use:

Scrapy to collect data and insert it in the DB
MariaDB for our database
Flask to implement our webserver
Angular and Material Design for our web interface.

Requirements:

flask==0.12
flask-cors==3.0.3
scrapy==1.4
nltk==3.2.5
pymysql==0.7.11
wikipedia==1.4.0

Running:
  
This file will contain info regarding the process of getting this up and
running.

You will need `python` 2.7.x and `pip`.

Run `pip install virtualenv --user`. In this repo, you can now run `virtualenv
env && source env/bin/activate`. Then run `pip install -r requirements.txt` to
pull in the python packages that we require.

To run the webserver for the frontend, run `FLASK_APP=server.py flask run`.


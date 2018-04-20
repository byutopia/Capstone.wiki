## Server Configuration

### Initial Setup
Flask is a Python framework that allows for the creation and management of web content easily, and is very modular.
### Modularity Through Blueprint
Our project uses Flask primarily because it allows us to make different parts of the web app independently, and will not crash if one of the pieces breaks. This is an advantage because one of the goals of our project is that it be easily extensible, allowing for the addition of more modules and/or devices with little pain.
### Socket.io + Flask
We integrated Socket.io into our project to allow for a more seamless user experience. Fortunately, there is a Python package for Socket.io in Flask, which made the addition easy. When a client loads one of the socket-enabled pages, they are connected to the server over a websocket, and the server can send updates and receive requests from the client without needing a reload of the web page.

## Database Configuration

### Creating the Database
In order to interface with the database, you'll need to have mySQL/MariaDB installed. Please make sure to run
```
sudo pip install -r requirements.txt
```
Currently, none of the database creation will need to be done manually. A [script](https://github.com/byutopia/Capstone/blob/master/database.py) has been provided in the repository to construct a basic version of the database. 
### Managing Users & Passwords
Currently the database has an architecture that looks like so:
<br>
<img src="https://drive.google.com/uc?id=1vsTzF4byfE-cYfDbwUm-RqF7mMzQS-FZ">
Currently passwords are stored in an MD5 hash and users are also assigned a department along with a role as to ensure that [role-based access](https://github.com/byutopia/Capstone/wiki/Role-based-Access) is implemented. 
### Linking The Database
Currently credentials for the database are managed in app/includes/config.py like so:

```python
mysql = {
    'host': 'localhost',
    'user': 'smartcity',
    'passwd': 'manydevices',
    'db': 'SmartCity'
}
```
There are also two other scripts that handle the passing of the hashed passwords in the database, as well as the functionality of the database cursors. They can be found here:
<br>
[Hashing](https://github.com/byutopia/Capstone/blob/master/app/includes/db.py)
<br>
[Cursor](https://github.com/byutopia/Capstone/blob/master/app/includes/Mysql.py)
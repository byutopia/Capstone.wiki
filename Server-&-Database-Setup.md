## Server Configuration

### Initial Setup

### Modularity Through Blueprint

### Socket.io vs. Traditional Flask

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
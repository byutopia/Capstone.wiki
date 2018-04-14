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
<img src="https://doc-0g-84-docs.googleusercontent.com/docs/securesc/rihbd2v4tfogohlq6p8a8ebm050rel4d/si2p2uq9bgl7qpt31k4h40mbj9skt9ao/1523728800000/08849191314698127774/08849191314698127774/1vsTzF4byfE-cYfDbwUm-RqF7mMzQS-FZ")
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
[Hashing](https://github.com/byutopia/Capstone/blob/master/app/includes/db.py)
[Cursor](https://github.com/byutopia/Capstone/blob/master/app/includes/Mysql.py)
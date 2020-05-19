### Documentation of the database development process
After logging into [the server](http://covidbot.upc.edu) at port 2244 with SSH we started by creating the MongoDB database, and then setting up a REST API with Eve. PyMongo and MongoDB were already installed by Alex, the professor.

To run the API the following steps needs to be taken:
1. Start the MongoDB instance by typing `mongod` 
2. Open another window, SSH into the server and and navigate to `/PythonApi`
3. Start the api by running `api.py`. Take note of the URL which for now is `http://127.0.0.1:5000/`
4. Open another window, SSH into the server and requests can be performed to the URL. Example:
```
curl -i http://127.0.0.1:5000/
```
Note: The endpoints/domains and variables of the data can be configured in `/PythonApi/settings.py`

The database can also be checked out through the Mongo shell.
1. Make sure the MongoDB instance is running 
2. Type `mongo` into the terminal
3. Type `show databases` and there should be a database called CovidDatabase
4. `use CovidDatabase`
5. `db.test.find()` 
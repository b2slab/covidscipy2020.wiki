### Documentation of the database development process
After logging into [the server](covidbot.upc.edu) at port 2244 we started by creating the MongoDB database. PyMongo and MongoDB were already installed by Alex, the professor.

The database was created using the MongoDB shell. In the terminal the data can be accessed by typing:
```
mongo
use CovidDatabase
db.books.find()
```
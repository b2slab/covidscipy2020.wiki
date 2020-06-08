### Database documentation
The database is setup using a MongoDB database with an Eve Python REST API for communication.
As of now, the API is running locally on the server. In order to use it the following steps needs to be taken:

1. SSH into the server using the covidbot user, alternativeley a user with sudo permissions
2. Navigate to /covidscipy2020/PythonApi
3. Start the API: ```python3 api.py ```

In order for the API to start correctly the MongoDB instance needs to be running. It is set up as a system service which means it should already be running. If not contact an admin user so that it can be restarted since otherwise the API won't start.

4. Now, open another command window and ssh into the server again.
5. The API is running on `http://127.0.0.1:5000/data/`.
6. Check out the code in 'testDelete.py', 'testGet.py', testPost.py' for information on how to perform these requests in a python script.

8. To test a GET ALL request in the terminal: ```curl -i http://127.0.0.1:5000/```

Note: The endpoints/domains and variables of the data can be configured in `/PythonApi/settings.py` which is also where the schema and rules for how the observations stored in the database is configured.
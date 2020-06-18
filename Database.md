The database is setup using a MongoDB database with an Eve Python REST API for communication.
As of now, the API is running locally on the server. In order to use it the following steps needs to be taken:


API IS RUNNING IN THE BACKGROUND!! Don't start it again

1. SSH into the server using the covidbot user, alternatively a user with sudo permissions 
ssh -p 2244 covidbot@covidbot.upc.edu
2. Navigate to `tmp/covidscipy2020/PythonApi`
3. Start the API: ```python3 api.py ```. The API endpoint is now set up to be available at `http://127.0.0.1:5000/data/`

In order for the API to start correctly the MongoDB instance needs to already be running. It is set up as a system service which means it should already be running, and you should not have to do anything about that. If not contact an admin user so that it can be restarted since otherwise the API won't start.

4. Now, open another command window, ssh into the server again and navigate to:
 `/covidscipy2020/PythonApi`
5. Check out the code in `testDelete.py`, `testGet.py`, `testPost.py` for information on how to perform these requests in a python script. You will see you can select a user by both username or entry id. Usernames are automatically checked for uniqueness when posting.
6. Check out the file `settings.py` to see how the objects are required to be formatted before posting. In `testGet.py` an example dummy object is shown which could be helpful.
7. To parse the JSON into a python dictionary use the json library, example is provided in `testDelete.py`
8. You can also do a quick GET ALL request in the terminal: 
```curl -i http://127.0.0.1:5000/data?pretty```

Note: The endpoints/domains and variables of the data can be configured in `/PythonApi/settings.py` which is also where the schema for how the observations are stored in the database is configured.
**To run react:**
* cd into frontend folder -> npm install (only need to use on first run) -> npm run dev -> localhost:5137

**To run flask api:**
* flask run (in main folder) -> localhost:5000

**Notes:**
* Need to have flask api running at the same time in order to communicate with react
* An example of how to get data from api can be seen in goals page (frontend/src/pages/goals.jsx)
* An example of how to give data from the api to react is in the /api/goals route (main.py)
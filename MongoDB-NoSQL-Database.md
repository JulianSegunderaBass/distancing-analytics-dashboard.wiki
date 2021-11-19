### MongoDB Atlas was used for storing this application's data

It receives data from the Python GUI which is then reflected in the dashboard. Mongoose is being used for object modeling to manage the schema of this fetched data. It also ensures that when data is archived (transferred to the _"old records"_) collection, the data structure is kept consistent and required values are maintained.
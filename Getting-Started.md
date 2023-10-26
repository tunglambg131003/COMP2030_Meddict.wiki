# Getting Started 

When you started develop the project, you can follow this guide: 

1. Clone the repository.
2. Follow the mentioned [Installation Guide](https://github.com/tunglambg131003/COMP2030_Meddict#-installation). 

At this step, you can call the client's search API at [`\search`](https://github.com/tunglambg131003/COMP2030_Meddict/wiki/API-Documentation/#search-search-possible-words-from-a-pattern). 

## Import testing data.

In the development overview of the project, we will not have an initialization for the database, but making it as a function in admin dashboard to quick import a file. Therefore, in order to test with the API, you must import testing data first. 

Now, in order to import, you can run these command in your terminal:

```bash
docker exec -it mongodb bash
```
Now, you are having access to the Docker's container of `mongodb`. You can run the next script:

```bash
mongoimport --host mongodb --db MedDict --collection dictionary --authenticationDatabase admin --username ${MONGO_INITDB_ROOT_USERNAME} --password ${MONGO_INITDB_ROOT_PASSWORD} --type json --file /data/database.json --jsonArray
```

This command will authorize the database based on the environment variables that have been initialized in build script, and then import the test JSON file into the `MedDict` database, at `dictionary` collection. If the command runs successfully, you can access:

```
localhost:8081
```

And using the username:password `mexpress:mexpress` to view the sample data by MongoExpress.

## API Testing

At this step, you can test the API. For example, with the API `\search`, you can use Postman or your web browser can call a simple API like:

```
localhost/search?lang=en&word=oak
```

The return result should be like 

![image](https://github.com/tunglambg131003/COMP2030_Meddict/assets/50922576/c94d0cbe-d8a6-4f39-a5cf-914ef18ea897)

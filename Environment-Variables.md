The application allows for defining a few environment variables:

```
MONGO_URI="mongodb+srv://admin:Psdfl2838fdP@cluster0-mdsdf8.mongodb.net/data?retryWrites=true"
PORT=5000
JWT_SECRET="mylittlesecret"
```

`MONGO_URI` is **_required_**. This is the `srv` string from your MongoDB Atlas.

`PORT` is not required but exists as an override variable for running the application in development if you need to run the application on a different port.

`JWT_SECRET` is not currently used but can be used if sending JWTs with server requests and responses.

If running in development, these can be specified in a `.env` file in the root directory.

For running in production on Heroku, they will need to be specified as environment variables for your application within your dashboard or using the command line interface:

  - [Using the CLI](https://devcenter.heroku.com/articles/config-vars#using-the-heroku-cli)
  - [Using the Dashboard](https://devcenter.heroku.com/articles/config-vars#using-the-heroku-dashboard)
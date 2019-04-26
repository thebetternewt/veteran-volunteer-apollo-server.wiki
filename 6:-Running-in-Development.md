## Setup

`package.json` (in the root directory) contains a handful of helpful scripts run running and building the application.

Be sure to have the following items installed on your system:
  - [**NodeJS**](https://nodejs.org/en/)
  - **npm** (usually packaged with NodeJS)
  - **yarn** (installable via `npm i -g yarn`) 
  - [**redis**](https://redis.io/)

The following steps should get you up in running in a development environment to test the application locally. _Remember to create a `.env` file in the root directory containing the necessary [environment variables](https://github.com/thebetternewt/veteran-volunteer-apollo-server/wiki/Environment-Variables)._

1. `git clone` the repo.
2. `cd` into project directory.
3. `yarn setup`
4. `yarn dev`
  - This will concurrently run the server and client in the same terminal window.
  - If you wish to run the server and the client in separate terminals, then you can run them independently with `yarn server:dev` and `yarn client:dev`, respectively.

## GraphQL Voyager
The server also includes an endpoint `/voyager` that implements the GraphQL Voyager plugin for a high level view of the GraphQL schema. To view the [Voyager plugin](https://github.com/APIs-guru/graphql-voyager), visit http://localhost:4000/voyager (or your specified server port) while running in development.

⚠️ _**NOTE:** Currently, the Voyager plugin is also active in production for demonstration purposes. It is advised to disable the endpoint in production or at least remove `introspection: true` from the ApolloServer config before production deployment._

## GraphQL Playground
Apollo Server also implements the [GraphQL Playground](https://github.com/prisma/graphql-playground) for ease of developing the API. It can be accessed in development via http://localhost:4000/graphql.

⚠️ _**NOTE:** Currently, GraphQL Playground is also active in production for demonstration purposes. It is advised to disable introspection by removing `introspection: true` from the ApolloServer config before production deployment._
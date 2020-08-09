## 0. Requirements

- Running local install of mongodb-community
    - on macOS: `brew install mongodb-community && brew services start mongodb-community`
- Node
- A locally cloned fork of the repository. Check out [how to.](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo)

## 1. Set up the local database

1. Make sure mongodb is running locally at port `27017`
    - If using custom configuration, update `connectionString` in `gatsby-config.js`
2. Run the seed script: `npm run seed`
    - Again, if using custom configuration, update the `mongoimport` script at `./seed/run.sh`.
    - Running into problems? Check out [mongoimport docs](https://docs.mongodb.com/v4.2/reference/program/mongoimport/) or create an issue.

The script imports the example data at `./seed/data.json` into your local database.

## 2. Run the app

1. `cd` into the cloned repository.
2. `npm install`
3. `npm start`
4. Start hacking away.

## Running into problems?

Any trouble trying to make colorschemes.dev work locally? [Create an issue](https://github.com/reobin/colorschemes.dev/issues) and we'll be happy to help.
## Getting started

### 0. Requirements

- Local install of mongodb-community
- Node

### 1. Set up a local database

1. Make sure mongodb is running locally at port `27017`. (Or update `connectionString` in `gatsby-config.js`)
2. Run the seed script: `npm run seed`

The script imports the data in the file at `./seed/data.json` into your local database.

### 2. Run the app

1. `npm install`
2. `npm start`

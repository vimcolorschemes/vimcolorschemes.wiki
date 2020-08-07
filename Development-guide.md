## colorschemes.dev family


- [The Worker](https://github.com/reobin/colorschemes.dev-worker) (Fetches data and feeds the app)
- [The App](https://github.com/reobin/colorschemes.dev) (Web app presenting the data)
- Home (The landing page)
    - Only an idea for now. Follow [the related issue](https://github.com/reobin/colorschemes.dev/issue/54)
- The Studio (CMS-like app to manage data exceptions visually)
    - Only an idea for now. Follow [the related issue](https://github.com/reobin/colorschemes.dev/issues/15)


## Getting started with the app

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

## Acting agents

3 agents working in sync make colorschemes.dev possible:

- The Worker
- The App
- The Studio

## ⚙️ The Worker

The Worker is a [python](https://www.python.org/) function that runs daily. Its main goal is to fetch repositories using the [GitHub API](https://docs.github.com/en/rest) and then store them in a [MongoDB](https://www.mongodb.com/) database.

### A search for images

In each repository found with the query, the Worker also looks for images. Every image found gets its URL stored with the repository. The two ways it looks for an image is by reading the readme file looking for a potential image URL, and by looking through each directory of the repository looking for an image file. By default, the worker stops after finding 7 valid image URLs.

The reason the Worker only stores URLs is to keep its running time low.

### Other duties

The Worker also has side functionalities such as cleaning the database of duplicate or no longer valid images.

### Links

- [See the repository](https://github.com/reobin/colorschemes.dev-worker)
- [Read about the worker in more details](https://github.com/reobin/colorschemes.dev/wiki/The-worker)

## 🖼 The App

The App is a static website built with [Gatsby](https://www.gatsbyjs.org/). All the data fetching and content processing happen at build time.

### Data fetching

At build time, Gatsby creates [nodes](https://www.gatsbyjs.org/docs/node-model) out of all repositories stored in the MongoDB database. This is done with the help of [gatsby-source-mongodb](https://www.gatsbyjs.org/packages/gatsby-source-mongodb/).

### Image processing

Since only image URLs are stored in the database, Gatsby needs to download all the images at build time. With every image, it [creates remote nodes](https://www.gatsbyjs.org/docs/preprocessing-external-images/) so that the images can be used with [gatsby-image](https://www.gatsbyjs.org/packages/gatsby-image/). This makes all the site images lazy-loaded, speeding the website.

## 🎬 The Studio

The Studio is only an idea for now. Follow [the related issue](https://github.com/reobin/colorschemes.dev/issues/15) for updates.
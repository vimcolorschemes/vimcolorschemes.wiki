<p align="center">
  <img src="https://github.com/reobin/colorschemes.dev-worker/blob/develop/media/logo.png" alt="logo" width="400" />
</p>

Since the Worker is a big part of colorschemes.dev, and works in the shadow, I thought it deserved its own wiki page.

## 2 functions

The Worker does 2 things:

- [import repositories](#the-import)
- [clean them](#the-clean)

It is currently configured to do both of these things daily to ensure up-to-date, clean data.

## The import

The import is a sequence of actions resulting in a set of repositories stored in a MongoDB database.

1. Fetch repositories using [GitHub API's search](https://docs.github.com/en/rest/reference/search)
2. For each repository
    1. Fetch the date of the last commit of the default branch
    2. Check if images should be fetched for the repository
        - Images are fetched if the repository is not present in the database, or if the last commit to the default branch has been made after the last import of the repository.
    3. Fetch the readme file
    4. Search the readme file for image URLs
    5. Search the repository file tree for image files
        - If one is found, an URL is built using its path.
    6. Accumulate the URLs in a list.
    7. Upsert the repository in the database with the need info.
3. Create an `import` entry in the database


### Repository Schema

Here is what a repository might look like the database:
```json
{
    "_id": {
        "$oid": "5f2c198ac4cc4b65a56e58d0"
    },
    "name": "gruvbox",
    "owner": {
        "name": "morhetz",
        "avatar_url": "https://avatars1.githubusercontent.com/u/554231?v=4"
    },
    "default_branch": "master",
    "description": "Retro groove color scheme for Vim",
    "github_created_at": {
        "$date": "2012-11-28T00:37:31.000Z"
    },
    "github_id": 6893638,
    "github_url": "https://github.com/morhetz/gruvbox",
    "homepage_url": "",
    "image_urls": [
        "http://i.imgur.com/GkIl8Fn.png",
        "http://i.imgur.com/X75niEa.png",
        "http://i.imgur.com/wRQceUR.png",
        "http://i.imgur.com/wa666xg.png",
        "http://i.imgur.com/49qKyYW.png",
        "http://i.imgur.com/5MSbe6T.png"
    ],
    "last_commit_at": {
        "$date": "2020-07-03T12:42:06.000Z"
    },
    "pushed_at": {
        "$date": "2020-07-28T21:26:50.000Z"
    },
    "stargazers_count": 7820,
    "blacklisted_image_urls": [
        "http://i.imgur.com/49qKyYW.png"
    ],
    "updated_at": {
        "$date": "2020-08-08T22:37:21.465Z"
    },
    "featured_image_url": null,
    "valid": true
}
```

### About repository fetching

To fetch a certain kind of repository, it is possible to configure which query it is going to use to make the calls to the API. For example, [vimcolorschemes.com](https://vimcolorschemes.com) uses `colorscheme OR scheme OR colors language:vim sort:stars`.

[See docs about GitHub API's query language.](https://docs.github.com/en/github/searching-for-information-on-github/understanding-the-search-syntax)

## The clean

The `clean` event goes through all the repositories, and makes sure the images stored with it are not duplicated, and that they are still valid.

To make sure they are valid, a `GET` call is done, and a `200` respone status is expected. 
**Dependencies :**

* NPM

FolderCMS was written in Javascript and runs with NodeJS. First, clone this repo on your computer/server and install dependencies :

``` zsh
git clone https://github.com/fred-corp/folderCMS

cd folderCMS

npm install
```

Then, add your webpages in the ```website``` folder. You can find example websites in the ```website-examples``` folder.

### Run with Node.JS

Launch the server with NodeJS !

``` zsh
node server.js
```

### Run with Docker

You can also run FolderCMS with Docker. First, build the image :

``` zsh
docker build . -t foldercms
```

Then, run the container with linked port 3000, linked directory website and linked directory config :

``` zsh
docker run -d -p 3000:3000 -v /path/to/website:/app/website -v /path/to/config:/app/config --name FolderCMS-site foldercms
```
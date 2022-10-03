This repo contains a example websites (in `website-examples`) with working structures. it should provide a good starting point for your own website.

To create your website, you'll have to modify `server-config.json` and create a website directory with the exlained folder structure.

## `config/server-config.json`

The `server-config.json` file in the `config` contains the following settings :

* siteTitle : The name of the website (Default : "folderCMS")  
* theme : The theme to use (Default : "default")  
* websiteDir : The directory with the website's folder structure (Default : "website-example")  
* refreshURL : The URL you'll have to access to update the Look-Up tables, should be something only you know, like a ling string (for example a UUID) (Default : "your-own-URL-wich-should-be-a-UUID")  

## Folder structure

The whole point of FolderCMS is to arrange your website's pages inside of folers the way you would like them to be displayed and accessed online.

The `website` folder structure should look like the following tree :

```zsh
website
├── pages
│   ├── 01-Home-none
│   │   └── page.md
│   │
│   ├── 02-Folder-none
│   │   ├── 01-Subpage 1-none
│   │   │   └── page.md
│   │   │
│   │   ├── 02-Subpage 2-none
│   │   │   └── page.md
│   │   │
│   │   ├── 03-Sub Folder-none
│   │   │   ├── 01-Subpage 1-none
│   │   │   │   └── page.md
│   │   │   │
│   │   │   ├── 02-Subpage 2-none
│   │   │   │   └── page.md
│   │   │   │
│   │   │   └── page.md
│   │   │
│   │   └── page.md
│   │
│   ├── 03-Page-none
│   │   └── page.md
│   │
│   ├── 04-About-right
│   │   └── page.md
│   │
│   └── 05-Page right-right
│       └── page.md
│
├── footer
│   ├── left.md
│   ├── middle.md
│   └── right.md
│
├── 404
│   └── page.md
├── files
│
├── images
│   └── favicon.ico
│
└── title
    └── page.md
```

### `pages`

The `pages` folder contains all the pages of the website. You can see there is a `<number>-<name>-<float>` naming scheme for the folders. This is used to sort the pages in the navbar.  
The `<number>` is the position in the navbar, the `<name>` is the name of the page, and the `<float>` is the float of the page (right / none).  
When float is set to `right`, the page will be displayed in the navbar on the right side *with the right most element being the one with the smallest number* (here "Page right" will be *before* "About" (see demo website)).

You can see that some folder contains sub-folders. This is used to create sub-pages and drop-down menus in the navBar. This only goes one layer deep (ex. in the `website-examples/Demo`, `pages/02-Folder-none/03-Sub Folder-none` will be displayed in a nabber dropdown menu, but `pages/02-Folder-none/03-Sub Folder-none/01-Subpage 1-none/ and `pages/02-Folder-none/03-Sub Folder-none/02-Subpage 2-none` in  won't be displayed in the navbar (but are accessible via their URL (see [URL generation](https://github.com/fred-corp/folderCMS/wiki/URLs)))).

Each folder has a `page.md` file. This is the file that will be displayed when the user accesses the page.

### `footer`

The `footer` folder contains the footer of the website. It is divided in three parts : `left.md`, `middle.md` and `right.md`.  
The content of each file will be displayed in the corresponding part of the footer, and the footer will be displayed on every page.

### `404`

The `404` folder contains the page that will be displayed when the user tries to access a page that doesn't exist.

### `files`

The `files` folder contains files that can be downloaded by the user (**not yet tested** and not used in demo)

### `images`

The `images` folder contains images that can be displayed in the markdown pages. The homepage of the demo website uses the `favicon.ico` file.

### `title`

The `title` folder contains the markdown file for the website title.

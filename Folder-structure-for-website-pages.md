The `pages` folder in the `website` directory contains all the pages of the website.  
Each page must be in its own folder, which must follow the `<number>-<name>-<float>` naming scheme. This is used to sort the pages in the navbar.  

The `<number>` is the position in the navbar, the `<name>` is the name of the page, and the `<float>` is the float of the page (right / none).  

When float is set to `right`, the page will be displayed in the navbar on the right side *with the right most element being the one with the smallest number* (ex. `05-Page right-right` will come before `04-About-right` when reading the nabber from left to right) on themes that use this parameter.

Page folders can contain sub-pages and sub-folders. This is used to create sub-pages and drop-down menus in the navBar. This only goes one layer deep (ex. in the `website-examples/Demo`, `pages/02-Folder-none/03-Sub Folder-none` will be displayed in a nabber dropdown menu, but `pages/02-Folder-none/03-Sub Folder-none/01-Subpage 1-none/ and `pages/02-Folder-none/03-Sub Folder-none/02-Subpage 2-none` in  won't be displayed in the navbar (but are accessible via their URL (see [URL generation](https://github.com/fred-corp/folderCMS/wiki/URLs)))).

Each `pages` folder must have a `page.md` file. This is the file that will be displayed when the user accesses the page.

> Note : The [section about `pages`](https://github.com/fred-corp/folderCMS/wiki/How-to-use#pages) in "How to Use" goes in detail about the `website-examples/Demo`
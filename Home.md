## Welcome to the code-travel-adventures wiki!

### Prerequisites
Install these stuff:

* [Jekyll](http://jekyllrb.com/docs/installation/) 
* [Rake](http://rake.rubyforge.org/) (Used for publishing to gh-pages)
* [Bower](http://bower.io/) (Used for managing front-end assets)
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### FAQ
#### Are we using github pages for organizations, users or projects?
- We are using github pages for organizations. This would mean that whatever stuff gets pushed to the master branch will appear in the public website.

#### How do I run this thing?
make sure you're on `gh-pages` branch.
```
git checkout gh-pages
```
To run:
```
jekyll serve
```

#### How do I push things to production?
You must be in the `gh-pages` branch.
```
git checkout gh-pages
```
Make your changes and commit.
```
git add <filename>
git commit -m '<your commit message>'
```
Push your changes to `pg-pages`
```
git push
```
Push your changes to `master/production`
```
rake publish
```

Please do test your changes first by running `jekyll serve` before pushing your changes to production. 

#### Why do we keep the generated files on the master branch? 
Currently, github only supports a [limited amount of plugins](https://help.github.com/articles/using-jekyll-plugins-with-github-pages/), other jekyll plugins found on this [page](http://jekyllrb.com/docs/plugins/) might only work locally and may fail on production. To prevent this from happening, we only put the generated files on `master` while the entire jekyll blog is in the `gh-pages` branch. 

Read more about it:

* [Plugins are disabled during deployment to github pages](https://github.com/jekyll/jekyll/issues/325)
* [Using Jekyll plugins on GitHub Pages](http://ixti.net/software/2013/01/28/using-jekyll-plugins-on-github-pages.html)
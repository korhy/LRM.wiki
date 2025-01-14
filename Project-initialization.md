# 1. Creating Symfony Applications

Create a new project with `symfony` command:

```
symfony new LRM --version="7.2.*" --webapp --docker
```

# 2. Create a new Github repository

create a new repository on https://github.com/new  nammed “LRM”.
Then create the README.md file and push the new project from your terminal with the folowing commands :

```
echo "# LRM" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M master
git remote add origin git@github.com:korhy/LRM.git
git push origin master
```

# 3. Install Tailwind CSS Bundle for the frontend integration

We are going to use Tailwind CSS for this project 
``` 
composer require symfonycasts/tailwind-bundle
php bin/console tailwind:init
```
source : [TailwindBundle](https://symfony.com/bundles/TailwindBundle/current/index.html)


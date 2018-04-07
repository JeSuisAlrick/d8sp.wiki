Source: [Alexis Findiesen](https://agencychief.com/blog/how-install-drupal-8-composer-then-set-drush)

## Install Drupal with Composer
The composer build includes a Drush file which will make running things easier down the road. With this build, Drupal lives inside of the “web” directory.

```
$ composer create-project drupal-composer/drupal-project:8.x-dev \
           drupal-composer-build --stability dev --no-interaction
```

## How to Maintain a Drupal 8 Site Built with Composer
 
### Update Drupal Core
You’ll need to follow the steps below to update your core files if you installed Drupal using the Composer build.

1) Run `composer update drupal/core --with-dependencies` to update Drupal Core and its dependencies.
2) Run `git diff` to determine if any of the scaffolding files have changed. Review the files for any changes and restore any customizations to `.htaccess` or `robots.txt`.
3) Commit everything all together in a single commit, so web will remain in sync with the core when checking out branches or running git bisect.
4) In the event that there are non-trivial conflicts in step 2, you may wish to perform these steps on a branch, and use git merge to combine the updated core files with your customized files. This facilitates the use of a three-way merge tool such as kdiff3. This setup is not necessary if your changes are simple—keeping all of your modifications at the beginning or end of the file is a good strategy to keep merges

## How to Install Drupal modules with Composer
If we want to add a Drupal contributed module, we need to find it on the Drupal Packagist and require it in our project via Composer:
```
composer require drupal/ctools
```
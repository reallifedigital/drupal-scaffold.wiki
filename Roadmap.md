# Roadmap

**Here is a list of tasks of additions we need to add:**

* Add example of dev/stage/prod PROJECT.aliases.drushrc.php
* Add a drupal console generator module (as another project on drupal.org) to scaffold out the base Real Life Digital theme. Task for this project is to add the composer dependency.
* Add a drupal console generator for drush aliases file creation and db push/pull script generation.
* Instructions in the README for cloning an existing scaffolded site. Perhaps even include a bash script such as `build.sh` which runs composer install and `drush` database pull scripts.
* Take a step to prevent: Your sites/default/settings.php file must define the $config_directories variable as an array containing the names of directories in which configuration files can be found. It must contain a sync key.
* Take a step to prevent: Configuration directory: sync The directory is not writable in site status messages.
* Take steps to prevent:
    * The file sites/default/settings.php is not protected from modifications and poses a security risk. You must change the file's permissions to be non-writable.
    * The file sites/default/settings.local.php is not protected from modifications and poses a security risk. You must change the file's permissions to be non-writable.
    * The file sites/default/services.yml is not protected from modifications and poses a security risk. You must change the file's permissions to be non-writable.
* Take a step to prevent: The trusted_host_patterns setting is not configured in settings.php. This can lead to security vulnerabilities. It is highly recommended that you configure this. See Protecting against HTTP HOST Header attacks for more information.

**Here is a list of tasks of additions we like to add:**

* Add instructions of how to add suitable build tasks to git post-receive hook 

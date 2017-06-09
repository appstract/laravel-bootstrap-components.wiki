# Config

To change the Bootstrap version, publish the config file by running the following command:
```bash
php artisan vendor:publish --provider="Appstract\BootstrapComponents\BootstrapComponentsServiceProvider"
```
Now change the version in ```config/bootstrap-components.php```

At this moment Bootstrap 3 and 4 are supported, however the available components can vary.

# Customization

If you want to change the components to your own needs, you can publish the files to your project. Run the following command:
```bash
php artisan vendor:publish --provider="Appstract\BootstrapComponents\BootstrapComponentsServiceProvider"
```
You can now find the files under ```resources/views/vendor/bootstrap-components```
Of course you can also copy the files manually if you only need to edit a few specific files.

# Components

[Components docs for Bootstrap 4](https://github.com/appstract/appstract/laravel-bootstrap-components/wiki/[bs4]-Components)

[Components docs for Bootstrap 3](https://github.com/appstract/laravel-bootstrap-components/wiki/%5Bbs3%5D-Components)



The old `php5-*` packages are coinstallable with the new `phpX.Y-*` scheme, so the first thing you need to do is to install and enable new packages:

If you haven't already add the new PPA:

    sudo add-apt-repository ppa:ondrej/php
    sudo apt-get update

## Apache 2.4

You need to install new `libapache2-mod-phpX.Y` packages and then disable the old php5, and enable new versioned module, f.e. for PHP 5.6:

    sudo apt-get install libapache2-mod-php5.6
    sudo a2dismod php5
    sudo a2enmod php5.6
    sudo service apache2 restart # You don't want to do this until you've run the compatibility install below

(Optional) And uninstall old PHP 5 packages

    # uninstall old php5 packages
    sudo apt-get --purge remove php5-common

## NGINX/Apache 2.4 with PHP-FPM

This is even more straightforward, just install `phpX.Y-fpm` and change the socket path in your webserver configuration to `/run/php/phpX.Y-fpm.sock` and copy the old configuration, f.e. for PHP 5.6:

    sudo apt-get install php5.6-fpm
    # now change the socket path in your nginx/apache2 configuration
    # from (/var)/run/php5-fpm.sock to /run/php/php5.6-fpm.sock
    # and restart the server

(Optional) If you have defined more FPM pools, you need to copy the old configuration to the new path.

    # stop old PHP 5 FPM
    sudo service php5-fpm stop
    # copy the old configuration from /etc/php5/fpm/pool.d/ to /etc/php/5.6/fpm/pool.d/
    # except www.conf
    sudo mv /etc/php5/fpm/pool.d/www.conf /etc/php5/fpm/pool.d/www.conf.bak
    sudo cp /etc/php5/fpm/pool.d/* /etc/php/5.6/fpm/pool.d/
    # disable old PHP 5 FPM
    sudo update-rc.d php5-fpm disable
    # restart PHP 5.6 FPM to read the new configuration
    sudo service php5.6-fpm restart

(Optional) And uninstall old PHP 5 packages

    # uninstall old php5 packages
    sudo apt-get --purge remove php5-common

## Compatibility php5-* packages

Now if you want to remove the old packages, you might run into some problems as there might be packages that require old php5* names (e.g. `phpmyadmin` on 14.04), you might want to add `ppa:ondrej/php5-compat` that provide thin layer of compatibility packages that map `php5-<foo>` to `php5.6-<foo>` for main php5* packages:

    sudo add-apt-repository ppa:ondrej/php5-compat
    sudo apt-get update
    sudo apt-get dist-upgrade

Definitely try this first in **non-production** environment!  The good side is that this keeps the old configuration in `/etc/php5` untouched, so you can migrate the old settings.

After updating the main PHP packages, you might want to lookup rest of the `php5-*` packages and install their equivalent, e.g.

    apt-get install php-apcu # for php5-apcu
    apt-get install php-memcached # for php5-memcached

I'll prepare an update to php5-compat repo, that will make this mappings automatically.

You can check all your currently installed PHP5 packages with:

    dpkg --get-selections | grep -v deinstall | grep php5

At some point, you may wish to remove the old ppa.  This can be done with ``sudo add-apt-repository --remove ppa:ondrej/php5-5.6``.

## Explaining php-pear dependency

`php-pear` and `pkg-php-tools` must depend on PHP CLI for default PHP version and that's PHP 7.1.  Installing `php-cli` pulls `php7.1-cli` that will install `/usr/bin/php7.1` and registers it as alternative with highest (`71`) priority to provide `/usr/bin/php`.

Installing PHP CLI binary is mostly harmless unless you need to run PHP scripts locally using command line.  I could recommend two approaches:

1. Rewriting those scripts to specify required version, e.g. changing `php <script>` to `php5.6 <script>`, or
2. Use `update-alternatives` to switch `/usr/bin/php` to your desired PHP version: a) switch to specific version `update-alternatives --set php /usr/bin/php5.6` or b) `update-alternatives --config php` configure the version by hand 

## Why is `php7.1-cli` always installed?

There are two possible causes:

1. The default APT settings also installs recommended packages.  As `php-pear` recommends `php-cli` it gets pulled by default even if you are installing PHP 5.5 or PHP 5.6 packages.  Use `--no-install-recommends` to prevent this.
2. The real packages has always precedence over virtual.  Thus although `php5.6-json` Provides `php-json`, the real `php-json` package is pulled by default.  This might happen when installing `php-memcached` package that Depends (has to depend) on `php-json`.  The workaround is to explicitly list the package providing virtual `php-json`, e.g. for PHP 5.6 you need to type: `apt-get install php5.6-json php-memcached`.

## Why does installing `php7.1` also install `libapache2-mod-php7.1`?

TL;DR: `apt-get install php7.1 php7.1-fpm` or `apt-get install php php-fpm`.

The `php7.1` package depends on one of the available web SAPIs (`libapache2-mod-php7.1 | php7.1-fpm | php7.1-cgi`).  The APT dependency resolver installs the first listed package if the dependency is not satisfied by different package.  Therefore if you required different web SAPI (f.e. FPM), you must explicitly list it as a package to be installed, e.g. instead of `apt-get install php` you need to run `apt-get install php php-fpm`.  If you require specific PHP version you need to use versioned package names, e.g. `apt-get install php5.6 php5.6-fpm`.  Or just install the specific web SAPI without the dummy dependency package, e.g. to install PHP 7.1 FPM SAPI you need to run `apt-get install php7.0-fpm`.
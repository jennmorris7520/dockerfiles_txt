# Use a base Ubuntu image
FROM ubuntu:24.04

# Set environment variables to avoid interactive prompts during apt installations
ENV DEBIAN_FRONTEND=noninteractive

# Update package lists and install Apache2 and PHP 8.4 with necessary modules
RUN apt  update 
RUN apt  upgrade 
RUN apt install nano
RUN apt install -y software-properties-common
RUN add-apt-repository ppa:ondrej/php
RUN apt update

RUN apt install --assume-yes curl
RUN apt install --assume-yes git
RUN apt install --assume-yes apache2
RUN apt install --assume-yes php8.4 
RUN apt install --assume-yes libapache2-mod-php8.4 
RUN apt install --assume-yes php8.4-fpm 
RUN apt install --assume-yes php8.4-cli 
RUN apt install --assume-yes php8.4-mysql 
RUN apt install --assume-yes php8.4-gd 
RUN apt install --assume-yes php8.4-curl 
RUN apt install --assume-yes php8.4-mbstring 
RUN apt install --assume-yes php8.4-xml 
RUN apt install --assume-yes php8.4-zip 
	
RUN apt clean
RUN rm -rf /var/lib/apt/lists/*

# Enable Apache modules (e.g., rewrite)
RUN a2enmod rewrite
RUN a2enconf php8.4-fpm
RUN service php8.4-fpm restart

#PHP Composer
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
RUN php -r "if (hash_file('sha384', 'composer-setup.php') === 'dac665fdc30fdd8ec78b38b9800061b4150413ff2e3b6f88543c636f7cd84f6db9189d43a81e5503cda447da73c7e5b6') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
RUN php composer-setup.php
RUN php -r "unlink('composer-setup.php');"
RUN mv composer.phar /usr/local/bin/composer

RUN apt update

# Install Symfony CLI
RUN curl -sS https://get.symfony.com/cli/installer | bash
RUN mv /root/.symfony5/bin/symfony /usr/local/bin/symfony


# Set the working directory for the web content
WORKDIR /var/www/html

# Command to run Apache in the foreground
CMD ["apache2ctl", "-D", "FOREGROUND"]
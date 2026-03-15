Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "php-server"

  # Private IP
  config.vm.network "private_network", ip: "192.168.56.17"

  # Sync project folder with Apache
  config.vm.synced_folder ".", "/var/www/html"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 1
  end

  config.vm.provision "shell", inline: <<-SHELL

    sudo apt update

    # Install Apache
    sudo apt install -y apache2

    # Install PHP
    sudo apt install -y php libapache2-mod-php php-mysql php-mbstring php-xml php-cli

    # Install MySQL
    sudo apt install -y mysql-server

    # Configure MySQL user and database
    sudo mysql <<EOF
    CREATE DATABASE devdb;
    CREATE USER 'devuser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'devpassword';
    GRANT ALL PRIVILEGES ON *.* TO 'devuser'@'localhost' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
EOF

    # Install phpMyAdmin without prompts
    echo "phpmyadmin phpmyadmin/dbconfig-install boolean true" | sudo debconf-set-selections
    echo "phpmyadmin phpmyadmin/app-password-confirm password devpassword" | sudo debconf-set-selections
    echo "phpmyadmin phpmyadmin/mysql/admin-pass password devpassword" | sudo debconf-set-selections
    echo "phpmyadmin phpmyadmin/mysql/app-pass password devpassword" | sudo debconf-set-selections
    echo "phpmyadmin phpmyadmin/reconfigure-webserver multiselect apache2" | sudo debconf-set-selections

    sudo DEBIAN_FRONTEND=noninteractive apt install -y phpmyadmin

    # Enable phpMyAdmin config
    sudo phpenmod mbstring
    sudo systemctl restart apache2

    # Fix permissions
    sudo chown -R www-data:www-data /var/www/html

  SHELL

end
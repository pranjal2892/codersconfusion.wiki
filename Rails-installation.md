# Ruby on Rails Instalation

1. Enter following Command on Terminal and press enter
    * sudo apt-get install build-essential patch ruby-dev zlib1g-dev liblzma-dev libsqlite3-dev

1. To Check ruby version enter following command 
    * ruby -v
1. To install rails enter the following command on terminal 
    * sudo gem install rails
1. To check rails version following command 
    * sudo gem install rails
1. Node js installation
    * sudo apt-get install nodejs
1. Following command wil start the server 
    * rails s
1. Insert localhost:3000 



## Note: If the problem occurs in sqlite version (It might be version 1.4 is not compatible) following steps should be followed:
1. Firstly uninstall ruby with following command 
    * sudo gem uninstall sqlite3 -v 1.4.0
1. Update gemfile with following Command 
    * gem 'sqlite3', '~> 1.3.6'
1. Run following command 
    * cd Bundle Update sqlie3


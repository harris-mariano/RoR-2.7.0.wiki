# 1. Prepare Ubuntu Server VM (virtual machine)


## Requirements:


* ubuntu-16.04.2-server-amd64.iso
* putty or MobaXterm


**For those with own VMs:**

1. Setup username and password

2. Setup NAT Port forwarding (via OracleVM >> Settings >> Network >> Advanced >> Port Forwarding)

     * Rule 1:  2210 - 22 (SSH)
     * Rule 2:  3000 - 3000 (Rails Development)
     * Rule 3:  5432 - 3306 (MySQL)


# 2. Login through MobaXterm/putty

     ssh -p 2210 username@localhost


# 3. Update the system with the latest version of references/packages

     sudo apt update

REMEMBER:

'sudo' means switch user do; same as 'run as admin' on windows)

     sudo apt list --upgradable

REMEMBER:


'--' are often used when parameters are spelled out
'-' are usually for shortcut parameters)


     sudo apt upgrade


# 4. SSH Identity

     ssh-keygen

Generating public/private rsa key pair.

Enter file in which to save the key (/home/yourusername/.ssh/id_rsa): (Press Enter)

Created directory '/home/yourusername/.ssh'.

Enter passphrase (empty for no passphrase): (Press Enter)


REMEMBER:


*  This command produces:

     ~/.ssh/id_rsa (NEVER SHARE THIS FILE TO ANYONE)
     ~/.ssh/id_rsa.pub

*  If you need to look through a file, the quickest way to get all the contents on your screen is 'cat'.

     cat ~/.ssh/id_rsa.pub


### TO-DO:


1. Copy the contents of the id_rsa.pub file.
2. Login to your git.cybersoftbpo.com account.
3. Go to User Settings >> SSH Keys.
4. Paste the contents of the id_rsa.pub file.
5. Click 'Add Key'.



# 6. Install MySQL


     sudo apt install mysql-server mysql-client libmysqlclient-dev mysql-common


# 7. Install Git


     sudo apt install git-core


# 8. Install Ruby

REMEMBER:


NEVER RUN sudo apt install ruby.


### Install the command line program called ruby-install

     sudo apt-get install build-essential libpq-dev libcurl4-openssl-dev openssl libreadline-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev libgdbm-dev ncurses-dev automake libtool bison subversion pkg-config libffi-dev nodejs

     wget https://github.com/postmodern/ruby-install/releases/download/v0.9.3/ruby-install-0.9.3.tar.gz

     tar -xzvf ruby-install-0.9.3.tar.gz

     cd ruby-install-0.9.3/

     sudo make install

 

     ruby-install ruby 2.7.0

     ruby-install ruby 2.4.1


### Install chruby


     cd

     wget https://github.com/postmodern/chruby/releases/download/v0.3.9/chruby-0.3.9.tar.gz

     tar -xzvf chruby-0.3.9.tar.gz

     cd chruby-0.3.9/

     sudo make install


(copy and paste the 4 lines below)


     echo 'if [ -n "$BASH_VERSION" ] || [ -n "$ZSH_VERSION" ]; then

     source /usr/local/share/chruby/chruby.sh

     source /usr/local/share/chruby/auto.sh

     fi' | sudo tee /etc/profile.d/chruby.sh


# 9. Create a code directory under home

     mkdir ~/code

REMEMBER:

'~' refers to home.



# 10. Update a MySQL Super User


     sudo mysql -u root

     ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '';

     FLUSH PRIVILEGES;


# 11. Install tmux and zsh

REMEMBER:


tmux is a terminal multiplexer. It lets you switch easily between several programs in one terminal, detach them (they keep running in the background) and reattach them to a different terminal. And do a lot more.
The Z shell (zsh) is a Unix shell that can be used as an interactive login shell and as a powerful command interpreter for shell scripting.



     sudo apt install tmux

     sudo apt install zsh


### Change Shell


     chsh -s /bin/zsh

NOTE: When asked: "--- Type one of the keys in parentheses --- ", type 'q'.

     cd code

     pwd


# 12. Install dotfiles


     git clone git://github.com/innohub/dotfiles.git

     cd dotfiles

     ls -lah

     ./install.sh


# 13. Install Gems

(copy and paste the 4 lines below)

     echo 'if [ -n "$BASH_VERSION" ] || [ -n "$ZSH_VERSION" ]; then

     source /usr/local/share/chruby/chruby.sh

     source /usr/local/share/chruby/auto.sh

     fi' > ~/.zshenv

     exit

(re-login)

     chruby

(this code instals ruby-dev to recognize ruby commands)

     sudo apt-get install ruby-dev

(go to the project directory, assuming you already git cloned a git project) Note: Include `sudo` command for these gems if the code below doesn't work

     gem update --system
     gem install bundler
     gem install rails
     gem install tmuxinator
     bundle install


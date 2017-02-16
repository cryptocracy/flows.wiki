Welcome to the Preferred Server Setup Guide.

After you have these Server Prerequisites in place you will be able to [Setup Souq](https://github.com/cryptocracy/souq/wiki/Setup-Guide)

### System Requirements
Must: Ubuntu 16.04.1 LTS 
Must: 1TB SSD (at least)
Pref: Solid mainboard with decent cpu and moderate ram ('today's average hardware should suffice')

## Steps
Once OS and system environment is updated, you will need to install the following;

(DO NOT FORGET PASSWORDS DURING SETUPS)

1. Install & Setup [Blockstack](https://blockstack.org/docs) (assuming `pip` is already installed)

    $ sudo pip install blockstack

2. Install & Setup Redis (assuming this is the

    $ wget http://download.redis.io/releases/redis-3.2.8.tar.gz

    $ tar xzf redis-3.2.8.tar.gz

    $ cd redis-3.2.8

    $ make

3. Install & Setup [Node-Red](https://nodered.org/docs) (assuming node.js LTS 6.x or 6.x is already installed)

    $ sudo npm install -g node-red
    $ node-red

4. Install Additional Nodes into Node-red

    $ cd $HOME/.node-red
    $ npm install <npm-package-name>

    $ npm install node-red-contrib-redis
    $ npm install node-red-contrib-auth

5. Additional Changes to Node-Red 
    
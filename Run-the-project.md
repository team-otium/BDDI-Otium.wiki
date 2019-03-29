Be sure to have installed node.js before.

## Clone the repository :

    git clone https://github.com/RemiRuc/bddi_otium.git

## Know your private ip address :

To know your private ip address, run the following command on a termial :

### Windows :

    ipconfig
    
### Mac, Linux :

    ifconfig

Modify in public/dev/utils.js the value of config.ip with your private ip address :

    let config = {

		ip: "<your private ip address>",

		port: 1337

	}

## Launch the project

Run with the following command :

    node server.js
    
The web site run on http://localhost:1337

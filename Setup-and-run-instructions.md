## Setup node

You must have Docker and Docker Compose installed to run the Insolar node.

 * Download `insolar-node-v0.8.x.tar.gz` from the latest release.
 * Unpack it on your server (to /opt/insolar for example).
 * Open docker-compose.yml with a text editor and insert the public IP address of your server in the INSOLARD_TRANSPORT_FIXED_ADDRESS field.
 * Put your cert.json and keys.json (these files should be provided to you by Insolar) to the configs directory.
 * Run docker-compose up -d

To stop the node, run docker-compose stop.

## Ports used

Port | Protocol | Description
-----|----------|------------
7900, 7901 | TCP, UDP | Nodes intercommunication. The node must be publicly available on these ports
8090 | TCP | Node - Pulsar communication. The node must be publicly available on this port
18181, 18182 | TCP | Communication between the main node daemon and the smart-contract executor daemon
19191 | TCP | JSON-RPC node API
8080 | TCP | Prometheus metrics endpoint

## Logs and monitoring

Docker compose starts Kibana and Grafana services for logs and monitoring.
To see node’s logs open Kibana in a web browser: `http://<your server’s IP>:5601/`, click “Discover” in the menu.
To see monitoring dashboard open `http://<your server’s IP>:3000/`, log in to Grafana (login: `admin`, password: `pass`), click “Home” and there open “Insolar node” dashboard.

## Running tests

Once your node is up and has joined the network you can run some [[test scenarios|Test-scenarios]].
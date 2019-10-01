Attention: this documentation is obsolete as TestNet 1.1 is no longer running.

## Testnet goals

 * Functional goals
   * Registration of new members and nodes
   * API to access member functions from external software
   * Transferral of funds between member accounts (no user interface, only API)
 * Non-functional goals
   * Prove scalability by number of nodes
   * Prove that we can run a network of 50 or more nodes
   * Archive at least 5k TX/s (in number of basic operations, not user operations) per 20 nodes, or over 10k TX/s for a 50 node network

## Setup and run node
To setup and start your node follow [[this instructions|Setup-and-run-instructions]].

Once your node is up and has joined the network you can run some [[test scenarios|Test-scenarios]].

## Known issues and limitations
### Node maintenance
 * For now, only computational (aka Virtual) nodes are available to external participants. Data storage is provided by Insolar nodes.
 * All discovery nodes are hosted by Insolar. Other nodes use them to reconnect the network.
 * In the unlikely event that short-term storage (aka Light Material) nodes having to reconnect, multiple errors may occur for a few pulses.
 * Only one long-term (aka Heavy Material) node is deployed for TestNet 1.1, and the network will stop if this node is missing. If this happens, the network will recover when this node restarts.
 * Storage nodes crashing may lead to data loss in this version.
 * Also, TestNet1 uses only one Pulsar Node and the network will also stop if this Pulsar Node goes down, resuming only when it comes back online.
 * Under certain conditions, the node’s process (insolard daemon) may exit and Docker container will restart it automatically. Insolar may also ask node holders for assistance with a manual restart.
 * Nodes joining the network will produce errors when there are other nodes leaving the network. This issue will be addressed in future releases.

### Security & data consistency
 * Smart-contract validation is disabled in v1.1. Therefore, any execution result returned by a Virtual Node is treated as verified.
 * This version doesn’t have distributed transactions. This can lead to decorrelated object changes. For example, a “money” transfer from one wallet to another may be interrupted, so the balance of the source wallet decreases, but the balance of the target wallet will remain unchanged.
 * There is an issue with operations executed during Pulse changes. Such operations will be declined with the error: “Incorrect message pulse”. This issue will be addressed in future releases.
 * There is currently no data encryption. All data is stored and transferred unencrypted.
 * All network messages are signed, but signature checks are disabled.

### Performance
 * There is a simplistic rate limiter implemented for Light Material Nodes and it will reject incoming requests when the number of pending requests reaches a certain limit. This results as an exponential backoff in our benchmark tool.
 * This rate limiter is unfair and doesn’t consider request origin. So when one user applies an excessive load to the network, other users will suffer as well.

### Application level
 * Only pre-built contracts are available. Custom smart-contracts will be available in TestNet 2.0.
 * All user wallets are created with a starting balance of 1,000,000 coins.
 * There is only one contract that can be called from the node API. All other methods (like coin transfer) are called via the “Call” method on “member” object.

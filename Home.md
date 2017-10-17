<p align="center"><img src="https://github.com/Health-Nexus/drs/blob/master/assets/HN_token_transparent.png?raw=true" height="348"></p>

# Health Nexus :: DRS
The Health Nexus decentralized record service (DRS) smart-contract is the blockchain component of the phase one data access protocol. It contains flexible functionality to support a number of different data access applications. 

## Smart-contract Overview
The HealthDRS contract is designed to support multiple DRS implementations concurrently. This is accomplished, in part, by enabling first-in registration of unique endpoint urls, which creates an immutable record of that service and associated owner. As a service owner you can then create and issue keys for that service. 

Keys are unique ownable records that can be used to establish the identity of valid offchain service consumers, though a process that requires verifying messages signed by the key owner. Services can permission keys to extend the default functionality to enable trading, sharing, and selling. 

Enabling selling allow for keys to be sold using Health Cash (HLTH).  


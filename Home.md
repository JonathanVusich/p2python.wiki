# Welcome to the p2python wiki!

p2python is a secure P2P networking stack that is designed for use in decentralized systems like blockchains or torrent applications. 

# Design
p2python is based off of a modified version of the Kademlia protocol. This design choice was made to ensure efficient data transport and lookup times. 

# Security
The basic Kademlia protocol is vulnerable to a number of different attacks. However, perhaps the most dangerous attack from a decentralized system's perspective is the eclipse attack. This attack is where a malicious entity generates IDs that are similar to those of the target node, meaning that over time the malicious IDs will end up in the k-buckets of the target node. Once the malicious entity has successfully infiltrated the k-buckets of the target node, it controls all p2p network activity for that node and can easily perform man-in-the-middle attacks on the target node with impunity. 

In order to counteract this malicious behavior, p2python employs a proof-of-work ID system. This means that IDs are non-trivial to generate and that they are cannot be engineered to be similar to another node ID. This prevents malicious users from being able to infiltrate a node's k-buckets, and ensures that each node will always have access to multiple peers. 

These IDs are implemented as cryptographic hashes formed from node identifier data like its IP address or communication port. Because hashes are trivial to calculate by themselves, the hashes of these inputs are also required to have a certain number of leading 0s in order to be valid. In order to find a proper node ID, the node must generate many thousands of potential candidates for a node ID until that ID has the proper number of leading 0's. This increases the difficulty of brute-forcing attack IDs exponentially more difficult, while allowing honest users to generate their IDs in just a few seconds. 

# Contributing

This is currently a side project of mine, and is likely to take a long time. If you would like to contribute or suggest a new feature, feel free to open an issue or pull request.
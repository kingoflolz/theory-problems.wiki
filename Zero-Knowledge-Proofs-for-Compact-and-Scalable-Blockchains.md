# Description

A hash linked list of blocks is used, and this forms the backbone of the consensus algorithm. Data which is contained in each block is:
- Hash of previous block
- Merkel root of current state tree
- zkSNARK which proves the validity of the transition between the previous merkel tree root and the current merkel tree root
- POW hash of the above
- Nonce
- likely more stuff... 

The state tree is a merkel tree (with size 2^256/128) of the following data, with each value representing the state of a single address:
- Nonce
- Merkel root of the transaction output tree

The transaction output tree is a merkel tree (with size 2^256/128) which represents the output transactions to every other node from the owner of the output tree, it contains:
- Nonce
- End hash of a transaction output list

A transaction output list is a hash linked list which represents the transactions one node has sent to the other, it contains:
- Block which transfer was mined
- Amount
- Hash of previous block

TODO

# Assumptions made about ZkSNARK
(I'm no cryptographer, just from skimming a paper without understanding 90% of the symbols)
* 
### Signed Transaction Structure


| Description |      Type    |  Comments |
|:------------|:-------------|:-----------|
| data      	| %TxData{} 	     | Transaction data |
| signature   | %TxData{}       | Signed transaction with the private key of the sender |

#### From account
  The transaction data, see [[Transaction]]

***

#### signature
  Signature that the sender generates with his private key. After signing other
  nodes can verify the signature if they have the sender public key.

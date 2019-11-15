### How to sign transaction

The [how to sign transaction](https://github.com/nervosnetwork/ckb-system-scripts/wiki/How-to-sign-transaction) tells us how to sign ckb transaction.

### Java SDK Examples

Java SDK includes some examples of building and signing transaction:

- [Single private key and single signature transaction](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/example/src/main/java/org/nervos/ckb/SingleKeySingleSigTxExample.java)

- [Single private key and single signature transaction with indexer to collect live cells](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/example/src/main/java/org/nervos/ckb/SingleSigWithIndexerTxExample.java)

- [Multiple private keys and single signature transaction](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/example/src/main/java/org/nervos/ckb/MultiKeySingleSigTxExample.java)

- [Multiple private keys and multi-sig transaction](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/example/src/main/java/org/nervos/ckb/MultiSignTransactionExample.java)

- [Sending to multi-sig address transaction](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/example/src/main/java/org/nervos/ckb/SendToMultiSigAddressTxExample.java)

There are some stages to send transaction：

- Collecting live cells (estimating transaction fee at the same time) [CellCollector and CellCollectorWithIndexer](https://github.com/nervosnetwork/ckb-sdk-java/tree/develop/example/src/main/java/org/nervos/ckb/transaction)

- Building transaction structure [TransactionBuilder](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/ckb/src/main/java/org/nervos/ckb/transaction/TransactionBuilder.java)

- Signing transaction [Secp256k1MultisigAllBuilder and Secp256k1SighashAllBuilder](https://github.com/nervosnetwork/ckb-sdk-java/tree/develop/ckb/src/main/java/org/nervos/ckb/transaction) 

- Calling `send_transaction` rpc to send transaction to ckb blockchain [RPC Api](https://github.com/nervosnetwork/ckb-sdk-java/blob/develop/ckb/src/main/java/org/nervos/ckb/service/Api.java)
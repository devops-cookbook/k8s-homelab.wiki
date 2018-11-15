# Transaction families for Supply chain in Hyperledger Sawtooth
## Definition
A Transaction Family is a **group of operations or transaction types** that you allow on your ledger (e.g. the Integer Key family provides only 3 operations: increment, decrement, and set).

As messages containing transactions are received by a `validator`, they are validated and applied to the local state of the validator. The `transaction family` defines the message type and the business logic used for validation and state changes. There are three top-level components of a transaction family:
- a registration function
- a message class
- a transaction class

The motivation behind Transaction Families is to allow businesses to pick the level of versatility/risk that’s right for their network.

## Components
#### Registration function
The implementation of a `_register_transaction_types` could look like this:

```python
from journal.messages import transaction_message

def _register_transaction_types(journal):
    journal.register_message_handler(
        $msg,
        transaction_message.transaction_message_handler)
    journal.add_transaction_store($tx)
```
The journal object being passed into this function is a type derived from `journal.journal_core.Journal` from `sawtooth-core`. We register the standard transaction message handler to specify the message type of `$msg`, which is derived from `transaction_message.TransactionMessage`. Lastly, we add the transaction store. 

#### Message class
The implementation of a `$tx_msg` could look like this:

```python
from journal.messages import transaction_message

class $MyTransactionMessage(transaction_message.TransactionMessage):
    MessageType = "/My/Transaction"

    def __init__(self, minfo=None):
        if minfo is None:
            minfo = {}

        super($MyTransactionMessage, self).__init__(minfo) 
        tinfo = minfo.get('Transaction', {})
        self.Transaction = $MyTransaction(tinfo)
```

Where the `minfo` argument is used for deserialisation.

### Transaction class
The transaction class is the heart of a transaction family. It must define:

- A `TransactionTypeName` class attribute
- A `TransactionStoreType` class attribute
- A `MessageType` class attribute
- An `__init__()` method which implements deserialisation
- A `__str__()` method
- A `check_valid()` method which throws an exception if the transaction is not valid
- An `apply()` method which updates the store
- A `dump()` method which implements serialisation

The skeleton implementation is:

```python
class $MyTransaction(transaction.Transaction):
    TransactionTypeName = '/$MyTransaction'
    TransactionStoreType = global_store_manager.KeyValueStore
    MessageType = $MyTransactionMessage

    def __init__(self, minfo=None):
        if minfo is None:
            minfo = {}

        super($MyTransaction, self).__init__(minfo)

        LOGGER.debug("minfo: %s", repr(minfo))
        LOGGER.error("$MyTransaction __init__ not implemented")

    def __str__(self):
        LOGGER.error("$MyTransaction __str__ not implemented")
        return "$MyTransaction"

    def check_valid(self, store):
        super($MyTransaction, self).check_valid(store)
        LOGGER.debug('checking %s', str(self))
        raise InvalidTransactionError('$MyTransaction.check_valid is not implemented')

    def apply(self, store):
        LOGGER.debug('apply %s', str(self))
        LOGGER.error('$MyTransaction.apply is not implemented')

    def dump(self):
        result = super($MyTransaction, self).dump()
        LOGGER.error('$MyTransaction.dump is not implemented')
        return result
```

# Tutorial
To enable a new transaction family, the `txnvalidator.js` configuration must include it in the “TransactionFamilies” list:
```
"TransactionFamilies" : [
    "my_tx_family"
],
```
You can try executing the transaction validator to test if the new family is imported correctly. First, you must execute the genesis script.
```
$ genesis.sh
$ ./bin/txnvalidator -v --config /my_path/txnvalidator.js
```


Sources:
https://www.hyperledger.org/blog/2017/06/22/whats-a-transaction-family
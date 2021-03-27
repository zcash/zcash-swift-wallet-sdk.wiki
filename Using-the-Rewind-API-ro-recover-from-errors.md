Sometimes there are occasions when it's necessary to roll back some blocks and sync back to chain tip again.
That's why on version 0.10.0 we introduced the Rewind API. 


```` Swift
// Synchronizer protocol
/**
     Stops the synchronizer and rescans the known blocks with the current keys.
     - Parameter policy: the rewind policy
     - Throws rewindErrorUnknownArchorHeight when the rewind points to an invalid height
     - Throws rewindError for other errors
     - Note rewind does not trigger notifications as a reorg would. You need to restart the synchronizer afterwards
     */
    func rewind(_ policy: RewindPolicy) throws
````
We Identified three distinct types of rewinds

```` Swift
/**
 Type of rewind available
    birthday: rewinds the local state to this wallet's birthday
    height: rewinds to an arbitrary blockheight
    transaction: rewinds to the mined height of the provided transaction.
 */

public enum RewindPolicy {
    case birthday
    case height(blockheight: BlockHeight)
    case transaction(_ transaction: TransactionEntity)
}
````

You should use `rewind(.birthday)`  when you want to rescan the user's keys from the provided birthday 

When you require to go back to specific height you should use `rewind(.height(blockheight: aHeight)`

If you identified a transaction as problematic and you want to rewind to it and rescan it you can use `try self.synchronizer.rewind(.transaction(someTransactionEntity))`
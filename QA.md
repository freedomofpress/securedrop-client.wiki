Here is a list of client behavior that requires testing before merging a PR.

### Basic Client Testing

- [ ] I can successfully log in as journalist
- [ ] I can successfully logout as journalist
- [ ] I can send a document and message from the Source Interface and see it in the client
- [ ] I can send a reply to a source from the client and see it show up in the reply box
- [ ] I can see a pending reply in the client (for development environments, you can use: `wget https://gist.githubusercontent.com/creviera/7f19a7d10334359f40dbdbb2354cd13a/raw/a2ef94913a155aa4019b753cf916f844c9cffa3a/pending-reply && git apply pending-reply` then send a reply; alternatively, disconnect the network or `sd-whonix` after sending a reply)
- [ ] I can see a failed reply in the client (for development environments, you can use: `wget https://gist.githubusercontent.com/creviera/5ba70d50c12b6a6df6f98ed40ad09645/raw/5caef3339ceab1fc997ccb6b9e337bc8828ef12f/failed-reply && git apply failed-reply` then send a reply; alternatively, sign out after the previous step to confirm that the reply transitions to "failed" state)
- [ ] I can see new source messages appear in the client on a sync
- [ ] I can delete a source and their docs
- [ ] I can star and unstar a source and see the same star-state when I log back into the client
- [ ] I cannot send replies, delete sources, star sources, or refresh the client when in offline mode
- [ ] I can see an error message when I try to delete or star sources in the client when in offline mode
- [ ] I can read conversations when in offline mode

### Input Testing

* [Message Test Data](https://github.com/freedomofpress/securedrop-client/wiki/Message-Test-Data)
* https://github.com/minimaxir/big-list-of-naughty-strings/blob/master/blns.txt
* For reference, we also have a collection of UX prototyping data here: https://github.com/freedomofpress/securedrop-ux/blob/master/dummydata.txt

### Network Testing

**Given** that I have performed some operations on the client<br>
**And** I have temporarily lost (Tor) network connectivity<br>
**When** the client has performed a set number of automatic retries that have failed<br>
**Then** it should alert me to the error ("The server cannot be reached" or similar)<br>

**Given** that I have performed some operations on the client<br>
**And** some of those operations fail for reasons unrelated to Tor network connectivity (e.g., attempting to star a source that has since been deleted)<br>
**When** the client recognizes the failure<br>
**Then** it should **not** report this as a network error

**Given** that some operations have repeatedly failed due to network issues<br>
**When** I click "Retry"<br>
**Then** the error message should disappear, and the client should attempt to resume processing the queue

**Given** that some operations have repeatedly failed due to network issues<br>
**When** I do nothing<br>
**Then** the client should periodically test connectivity<br>
**And** the error message should disappear when connectivity is restored<br>
**And** the queue should be resumed when connectivity is restored

**Given** that I have retried an operation that has previously failed<br>
**And** the network is still down<br>
**When** the operation fails again after a limited number of retries<br>
**Then** it the client should again alert me to the network error

**Given** that the client is in the network error state<br>
**When** I perform an operation that requires connectivity (e.g., reply)<br>
**Then** that operation should be processed normally (added to queue)<br>
**And** the queue should continue to be paused until network connectivity is restored

**Given** that the client is in the network error state<br>
**When** I add a reply<br>
**Then** the reply should be displayed in "sending" state

**Given** that the client is in the network error state<br>
**When** I star a source<br>
**Then** the source should be displayed in "starred" state

TBD, pending https://github.com/freedomofpress/securedrop-client/issues/534:

**Given** that the client is in the network error state<br>
**When** I delete a source<br>
**Then** the source should be displayed in "deletion pending" state
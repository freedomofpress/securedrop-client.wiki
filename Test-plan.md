Here is a list of client behavior that requires testing before merging a PR.

### Basic Client Testing

- [ ] I can successfully log in as journalist
- [ ] I can successfully logout as journalist
- [ ] I can send a document and message from the Source Interface and see it in the client
- [ ] I can send a reply to a source from the client and see it show up in the reply box
- [ ] I can refresh and see new source messages appear in the client
- [ ] I can delete a source and their docs
- [ ] I can star and unstar a source and see the same star-state when I log back into the client
- [ ] I cannot send replies, delete sources, star sources, or refresh the client when in offline mode
- [ ] I can see an error message when I try to delete or star sources in the client when in offline mode
- [ ] I can read conversations when in offline mode

### Network Testing

**Given** that I have performed some operations on the client
**And** I have temporarily lost (Tor) network connectivity
**When** the client has performed a set number of automatic retries that have failed
**Then** it should alert me to the error ("The server cannot be reached" or similar)

**Given** that I have performed some operations on the client
**And** some of those operations fail for reasons unrelated to Tor network connectivity (e.g., attempting to star a source that has since been deleted)
**When** the client recognizes the failure
**Then** it should **not** report this as a network error

**Given** that some operations have repeatedly failed due to network issues
**When** I click "Retry"
**Then** the error message should disappear, and the client should attempt to resume processing the queue

**Given** that some operations have repeatedly failed due to network issues
**When** I do nothing
**Then** the client should periodically test connectivity
**And** the error message should disappear when connectivity is restored
**And** the queue should be resumed when connectivity is restored

**Given** that I have retried an operation that has previously failed
**And** the network is still down
**When** the operation fails again after a limited number of retries
**Then** it the client should again alert me to the network error

**Given** that the client is in the network error state
**When** I perform an operation that requires connectivity (e.g., reply)
**Then** that operation should be processed normally (e.g., added to queue)
**And** the queue should continue to be paused until network connectivity is restored

**Given** that the client is in the network error state
**When** I add a reply
**Then** the reply should be displayed in "sending" state

**Given** that the client is in the error state specified here
**When** I star a source
**Then** the source should be displayed in "starred" state

TBD, pending https://github.com/freedomofpress/securedrop-client/issues/534 :
**Given** that the client is in the error state specified here
**When** I delete a source
**Then** the source should be displayed in "deletion pending" state 
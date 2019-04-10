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
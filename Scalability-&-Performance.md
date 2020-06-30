## Scalability requirements
* The client needs to be responsive with up to **300** sources.
* The client needs to be responsive with up to **100** submissions and replies per source.

## Performance test results
* Loading the source list (breakdown): https://github.com/freedomofpress/securedrop-client/issues/1009#issuecomment-606167102
* Loading a conversation: https://github.com/freedomofpress/securedrop-client/pull/1049#issuecomment-651402561

## Server setup

To create many sources:
TK

To create many messages and replies:
TK

## Tips for improving performance
* In Qt you can use QTimer to schedule slices of work 
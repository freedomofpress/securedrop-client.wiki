Each Monday, the Client team meets for half an hour to discuss allthings to do with crafting this new application from scratch: Queue design, UX design, resourcing needs—anything! 

_Nominations_ for what to discuss in the next such meeting, may be listed below... however priority will always be given to what needs resolution the soonest, to unblock contributors.

## 20 May 2019

- Queue update
- UX discussion of pending PRs
- Reply failure UX redux
- SecureDrop User Survey

## 13 May 2019

- Post-PyCon catch-up
- Next steps on queue implementation
- "Empty screen" designs for when no source is selected - https://github.com/freedomofpress/securedrop-ux/issues/54
- Moving timeouts from the client using `QTimer`s to the SDK using `requests` and `subprocess` based mechanisms

## 29 Apr 2019
- **Default selection-state upon launch**, between the Source List and the Messaging Pane
  - Nina nominates caching each user's states when they quit or close the app, and re-opening with those same choices
  - Ok, so then how to do for Offline Mode?
    - ^ ...is why early mockups had user-ed content in the Convo pane, but users found that confusing.
- **Login from Offline mode**
  - Nina has [mockups](https://scene.zeplin.io/project/5c807ea562f734bd2756b243/screen/5cbe56af0d68b84bd6c92416)
  - Network Activity, small part of this
- **How do we want to display dates, times, and timestamps?**
  - https://github.com/freedomofpress/securedrop-client/issues/331
- **Strange repainting behavior - do we need to start with a conversation selected?**
  - https://github.com/freedomofpress/securedrop-client/issues/332
- **Timeouts are too short for API calls**
  - https://github.com/freedomofpress/securedrop-client/issues/326
- **Should we center all popups**
  - https://github.com/freedomofpress/securedrop-client/issues/322


## Archives
- Most of April, work on the Queue Design Doc
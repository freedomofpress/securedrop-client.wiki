Each Tuesday, the Client team meets for half an hour to discuss allthings to do with crafting this new application from scratch: Queue design, UX design, resourcing needs—anything! 

_Nominations_ for what to discuss in the next such meeting, may be listed below... however priority will always be given to what needs resolution the soonest, to unblock contributors.

## 3 Mar 2020

- How draft replies are managed (when they are deleted, updated to failed)
- Which race conditions we handle in the client, and which race conditions we don't
- How ordering of replies work
- #825 (packaged client bug) if there are updates
- Truncation issue
- Login error message

## 10 Dec 2019
- Deletion progress indicator: https://github.com/freedomofpress/securedrop-client/issues/643
- Sync API behavior: https://github.com/freedomofpress/securedrop-client/issues/462
- (If we have time) Reply pending state redux

## 25 Nov 2019
- Review latest export design

## 11 Nov 2019
- Pending replies, follow-up issue: https://github.com/freedomofpress/securedrop-client/issues/604

## 25 Oct 2019
- Export strategies: https://github.com/freedomofpress/securedrop-export/issues/18#issuecomment-546541528

## 21 Oct 2019
- Loading behavior
- Goals for potential co-working day

## 23 Sep 2019
- Export/print dialog UX
- Export device numbering redux

## 9 Sep 2019

- Export challenges
  - USB device identifier number gets reassigned
  - `x not in list` errors
  - handling multiple usb devices
  - export interface providing incorrect status outputs, e.g. USB_CONNECTED instead of ERROR_USB_CONFIGURATION
  - etc.
- polling for plugged in device vs a button
- sensitive luks passphrase in metadata file

## 19 Aug 2019

- How to handle replies that cannot be sent because the queue is paused
   - Option 1: Indicate that replies are pending
   - Option 2: Disable reply controls (and other actions?) if queue is paused
   - Option 3: Use existing failure indicators
   - Option 4: Indicate that replies are queued (not actively pending but waiting for network issues to resolve)
   - Option 5: Show failed reply that ended up pausing the queue and all replies after that as red until network issue is resolved (trickier)
   - ...
- Reference: Previous [reply/network error explorations](https://projects.invisionapp.com/share/KXS6I4C4QA2#/screens/365077768).
- Quick checks: file sizes, text alignment in reply speech bubbles, rich text formatted text allowed in reply box even though we don't store it that way 

## 5 Aug 2019

- how dates should be formatted in the source list
- quick demo of recent UI changes
- pause queue job and the follow-up tickets we need for restarting the client after closing it with jobs in the queue

## 29 Jul 2019

- Client gradient updates
- Empty state in client
- Print/export specs

## 21 Jul 2019

- Should we add another sd-dev VM for client development/testing in qubes? What do we gain from it? (See https://github.com/freedomofpress/securedrop-client/issues/483#issuecomment-513037893 and https://github.com/freedomofpress/securedrop-workstation/issues/288 )

## 8 Jul 2019

- sqlite downgrades
   - sqlite doesn't support `alter table drop column` so creating an sqlalchemy downgrade requires a workaround. It's pretty simple: use `batch_alter_table`. However, maybe it makes more sense to restore a backup, which can be more reliable and/or faster than to do a downgrade, depending on database size. The client's database might not ever be so large that performance is an issue, but we should add notes to our migration policy/ documenation in the client's README.md after discussing this further as a group. (Track notes here: https://github.com/freedomofpress/securedrop-client/issues/457.)
- [0.2.0alpha](https://github.com/freedomofpress/securedrop-client/milestone/4) milestone review 

## 1 Jul 2019

- Localization planning
   - Upcoming events to keep in mind: MozFest 21-27 Oct, IFF 2020
   - Any face-to-face event should include demos of Qubes and the client
   - Qubes localization (100K words) dwarfs anything we're doing
   - For workstation & client, let's identify languages currently used in prod by SecureDrop instances
   - L10nlab team may be able to contract with FPF on outreach effort, will do some cost estimates
   - (Kushal:) Outreach to Fedora may be an option

## 17 Jun 2019

- UX feedback:
  - [Beta design iteration on file presentation in client](https://github.com/freedomofpress/securedrop-ux/issues/55)
  - [Beta export iteration](https://github.com/freedomofpress/securedrop-ux/issues/57)
- What are the preconditions for the first user tests w/ the real client?
- Retry logic / refresh token discussion

## 10 Jun 2019 (omg, mid-year already!)
- State of the queue
  - Outstanding issues: Use queue for source deletion
  - Persistence: a must-have feature? What does an MVP look like? - Erik to file
- State of client release (blocking other critical work)
- Discussion on [Empty state screens](https://app.zeplin.io/project/5c807ea562f734bd2756b243/dashboard?tag=EmptyState) that we didn't get to last week.
- Kushal to be invited to participate more in client development in upcoming sprint

## 03 Jun 2019
- Moment of sad silence for Heartsucker's departure
- Refresh widget active-state messaging
  - This has been assumed by nina to be the primary means of communicating network activity to users—whether they invoke/click the button or not. How does the team feel about [these states](https://zpl.io/25JdBZe)? Allie has one fine animation now as the spinner, on an aside.
  - nina would also like decisions from here to carry-over into the [Empty state screens](https://app.zeplin.io/project/5c807ea562f734bd2756b243/dashboard?tag=EmptyState) 


## 28 May 2019
- [Timeline review](https://docs.google.com/spreadsheets/d/1cCPzwr70p_HZZroP3oNURsjRyzoVYsqU9aqc_mBWfwc/edit#gid=0)
- Network/Reply Fail [iterative implementation](https://invis.io/KXS6I4C4QA2#/365077761_Reply_-_Composing) things
  - Now includes login!
  - Cross-reference [this outline in GDocs](https://docs.google.com/document/d/1fTm8EGV0tE2EppvXrAtCgQ5bAFe7cUAUHrwZzbMF8Vo/edit?usp=sharing) for proposed Must/Should/Could details broken-out in specificity
  - Analogous experiences
    - Facebag [did this](https://drive.google.com/open?id=1mkXy-njFwpUGPt60DRl9UfeuiKU3w606) to me today, when my connection dropped. As always, a real user's experience cannot ever be fully anticipated by the peeps behind an implementation's design—and hooboy, it peeved me off being locked-out from finishing the other tasks I was doing, on the page. As I thought about our users on the Workstation, it seemed like this is exactly when "Offline Mode" will be most useful to them... so planning how to elegantly transition into that after "x" amount of time
     - Slack [Queue wackery](https://drive.google.com/open?id=1ZcDy8az5Hd7O7TiClsrLHAgS6suyR-UV) mid-connection-loss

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
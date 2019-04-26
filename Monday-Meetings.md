Each Monday, the Client team meets for half an hour to discuss allthings to do with crafting this new application from scratch: Queue design, UX design, resourcing needs—anything! 

_Nominations_ for what to discuss in the next such meeting, may be listed below... however priority will always be given to what needs resolution the soonest, to unblock contributors.

## 29 Apr 2019
- **Default selection-state upon launch**, between the Source List and the Messaging Pane
  - Nina nominates caching each user's states when they quit or close the app, and re-opening with those same choices
  - Ok, so then how to do for Offline Mode?
    - ^ ...is why early mockups had user-ed content in the Convo pane, but users found that confusing.
- **Login from Offline mode**
  - Nina has mockups
  - Network Activity, small part of this
- **Issue issues**
  - How we want to display dates, times, and timestamps: https://github.com/freedomofpress/securedrop-client/issues/331
  - Formalizing the aspect ratio of our SVGs: https://github.com/freedomofpress/securedrop-client/issues/333
  - Strange repainting behavior: https://github.com/freedomofpress/securedrop-client/issues/332
  - Timeouts are too short for API calls and how this effects UX and whether or not it needs to be done for Beta:    https://github.com/freedomofpress/securedrop-client/issues/326
  - Centering popups: https://github.com/freedomofpress/securedrop-client/issues/322
- **What to name this friggin' thing**
  - [AppName Lorem Ipsum](https://scene.zeplin.io/project/5c807ea562f734bd2756b243/screen/5ca2a8fcfdfc71a25a1f573c) is currently a placeholder...
  - Motivation: SecureDrop is the name of the broader product ecosystem. For at least the first year of the Client's deployment, will be it—and the web UI. Then there's the Client UI, 2 servers, a Tails stick, the user's Safe USB tranfer stick, possibly 2 Journalist laptops... and things can (or, will) get messy. For documentation & support conversation needs, and to facilitate user-facing UI messages that speak to client-specific issues in the first person, it is the user-centric recommendation to name the Client something specific, memorable, free of techy-jargon (which _Client_ is), intuitive, while also not being a distraction from the SD Brand.
   - Candidates
     - <strike>Reading Room</strike> « vetoed
     - SecureDrop Desktop « A bit of a tongue-twister, in Nina's opinion
       - Should the SecureDrop name be paired with the appname, for the name to hold clear meaning? Nina feels that defeats the purpose.
     - Newsroom
       - Does not need to be paired with the SecureDrop name, to be meaningful as the name of a specific utility.
       - Leaves room for redaction tools and other newsroom privacy utilities, to be added-in
       - Yes, is specific to Journalism—but NGOs use SD as a tool tailored for investigative journalists... so is it a bad thing to be honest with who/what this is?
      - Something like "one" or "hub" that can speak to centrality of function/purpose... ??

## Archives
- Most of April, work on the Queue Design Doc
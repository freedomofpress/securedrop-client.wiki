### Welcome!
We have split communicating about UX for the Qubes Workstation Client into two segments: _Styling_ and _Behavior_. 
_Styling_ references visual design things, whereas _behavior_ references interactivity. Between the two, are _states_. 

We have also split the UI into [various named components and sections](https://scene.zeplin.io/project/5c807ea562f734bd2756b243/screen/5c80949bb8521c624af1ad6c). 

New to working on the Client? Hooray! Read a bit about [how we're working with Zeplin](https://github.com/freedomofpress/securedrop-client/wiki/Styleguide%28ish%29#getting-started-w-zeplin), a collaboration utility for Sketch. CSS specs and mockups can be found, there. I know, they spell it wrong.

---

## Styling
### Placed art
[**»» Content Inventory ««**](https://github.com/freedomofpress/securedrop-ux/issues/17) 

Also: Peter Collingridge's [SVG Optimiser](https://petercollingridge.appspot.com/svg-optimiser) (nina's fav!)

### Color
A broad spectrum of hex values are used to bring color into the Client. Below is the palette of targeted colors. What's up with the tertiary hues? See [Joseph Albers' observed behavior of color in context](https://albersfoundation.org/teaching/josef-albers/interaction-of-color/publications/#slide6). TL;DR, please follow the CSS values shown in Zeplin—and when in doubt, ask. :)
![Client Palette](https://github.com/freedomofpress/securedrop-ux/blob/master/Workstation%20Production%20Assets/CoreColours.png)

### Typography
The two fonts used in the client are [**Montserrat**](https://fonts.google.com/specimen/Montserrat) and [**Source Sans Pro**](https://fonts.google.com/specimen/Source+Sans+Pro)
![Montserrat + SourceSansPro](https://github.com/freedomofpress/securedrop-ux/blob/master/Workstation%20Production%20Assets/Screenshot%202019-04-16%2014.05.22.png)
  - Both are open sourced to the [SIL Open Font License](https://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=OFL_web), via Google Fonts.
  - All text in the client is styled with a unique `color`, `size` `font-family`, `font-weight`, `character-spacing`, `line-spacing`, `margins`, and `padding`. We've been told the UX Kid™ is rather fussy wrt well implemented typography.
    - There are many grays, and many font weights. This is to distinguish subtle UI hierarchies, for usability. Some of these details may not seem that significant, though it is expected that when in use, they will help ease the cognitive burden of things.
  - QT rendering of `strong` and `italic` styling as text decoration are to be avoided.
    - Both font families have unique italic fonts, and a variety of font weights. 
    - In each instance of bolding, a unique weight has been specified; pls to look-up on the mockup's CSS in Zeplin
---

## Behavior 
TL;DR: please carefully follow the click-through instructions listed with each prototype!
> <details><summary>About <em>Behavior</em> section</summary>
> Behavior is spec'd in two ways: through Gherkin blabs pasted into GH issues, and through interactive prototypes. Invision is what is used for most prototypes, but Studio is used for a few. Invision is a utility that enables designers to export our wireframes from Sketch, as clickable/navigable artifacts. Which is great! But, all "states" are fudged as static screens that need to be navigated to... and other limitations. Hence, they look shiney/pretty, but are very limited. 
> </details>

### Export Functionality
Currently there are 2 solutions for Export; our preferred _Briefcase_ flow, and a possible [alternative to make Beta simpler](https://github.com/freedomofpress/securedrop-ux/wiki/Qubes-Journalist-Workstation#production-outputs--feature-prototypes) to get out the door. See its prototype/synopsis at the linked page.

#### Briefcase · [Invision Link](https://invis.io/E7QW28V9HCU#/350508109_Export_Begin_Closed)
- General
  - Mind the tiny pink-arrows at the very top left and right of each screen's desktop
  - The whole prototype may be navigated with these, or with on-screen items (see below clickthru)
  - At any point within this prototype, you may click on the _Briefcase_ files/icon lockup in the Top Bar, or on the Briefcase Pane's "Close" button, to hide/show its pane.
- Begin: Within _Benign Artichoke_...
  - Add grinder.mov
  - Add transcript.doc
- Select: _Cuddly Antelope_
  - Add file
- Select: _Benign Artichoke_
- Remove files
  - Note: Briefcase incorrectly shows count of files at this point to be empty; functionally w/in this prototype, clicking on "Remove" just kicks you back to the first screen.
- Repeat above steps within Benign Artichoke and Cuddly Antelope to re-populate Briefcase to contain 3 files
- Click "Export Files"
- Click pink-arrows to step-through stills that speak to anticipated activities via user feedback in UI
- Concepts demonstrated in this Invision prototype:
  - Toggling of _Briefcase_ pane with button in Top Bar
  - The "Add" button is greyed-out as disabled, upon each file being added
  - _Briefcase_ widget in the Top Bar reflecting the number of items queued for Export
  - Option to remove files from _Briefcase_, contextually, in each Source's File panel
  - Delete functionality implied (but not executable) from the _Briefcase_ pane
  - What the _Briefcase_ pane looks like, when the authenticated user has... 
    - ...not yet used Briefcase in the current session
      - Dummy hyperlinks here assume there might be nifty documentation to link-out to
    - ...already executed one Export in the current session
    - ...populated the _Briefcase_, both before and after the first Export of the session
    - ...hit the Export button, and Things Are Happening!
      - How the widget's styling reflects the Active State, too.
  - Not prototyped
    - What error messaging might look like
    - What exactly the opening of a new disposable-VM might look like
      - Custom/discernible name option?
      - Same VM for all exports, or would it need to be new ones for each export?
---

## Getting Started w/ Zeplin
- Zeplin and Sketch are both relatively new products, young in their product maturity. Therefore, both have a few shortcomings—yet both remain the best to facilitate communicating CSS and pixel-perfect positioning needs, between devs and designers. Hence, a few little process hacks. 
  - Please **only reference a styling attribute as the canonical source of truth on a mockup, if that attribute's category is tagged to the screen**. Example: [This Screen](https://zpl.io/bWNj4ex) carries the tags Text Styles and Color. Therefore, its elements may be referenced as source-of-truth/canonical for those things. Need to work on the Client's grid in QT? That screen will not work. However, [this other one](https://zpl.io/V4OMBzy), will—but you should not use it as a canonical reference for text styles or color. Make sense? If not, ask Allie or Nina. 
  - All **SVG Assets** [are in this issue](https://github.com/freedomofpress/securedrop-ux/issues/17) in the UX repo.
    - Zeplin _does_ technically offer the option to download vector or raster format elements mockups in it. Pls to not use!
- [Public Zeplin link](https://scene.zeplin.io/project/5c807ea562f734bd2756b243) 
  - For a very high-overview quick-reference on global color and text styles.
  - Mockups can be viewed and zoomed-into from this link, but no CSS values are available, here.
- [Private Zeplin link](https://zpl.io/2v7e0Z5) 
  - For detailed CSS values, you'll need access to this. Ping Nina, if you don't have an invite. ninavizz at gmail or on Slack/Gitter.
  - Webpage includes 2 primary nav items: Dashboard and Styleguide
  - _**Dashboard**_ shows full-page mockups for many pages
    - Use the tags at the top of the page, to navigate.
      - Styling a Login page? Great, all screens that show when you click on the _Login_ tag, will be relevant. Styling things to do with _Reply_ functionality? Same. Page components are broken-down by states and in more detail in the _Components_ section, though (sorry, the UX Kid did _not_ design Zeplin's UX!).
    - Click on any object within a mockup, and its CSS displays in a far-right column.
    - If something appears to be in greyscale, it is not yet final. Ping Nina.
  - _**Styleguide**_ has within it 2 nav sections: _Colors & Text_, and _Components_. This nav is to the far left of the screen, at the top.
    - **Components:** [Source List Items](https://app.zeplin.io/project/5c807ea562f734bd2756b243/styleguide/components?cseid=5ca3e412b94a0d6c24d853d4), [Messaging](https://app.zeplin.io/project/5c807ea562f734bd2756b243/styleguide/components?cseid=5ca3e3ff8b71d8495ae0cfe4), [Main Panes](https://app.zeplin.io/project/5c807ea562f734bd2756b243/styleguide/components?cseid=5ca3e427ea78dc066b00825b), and [Conversation Pane items](https://app.zeplin.io/project/5c807ea562f734bd2756b243/styleguide/components?cseid=5ca3f5af7ad7e610e236ba58) are all spec'd out, here.
    - **Colors & Text** remains very crude and is somewhat out of date. _Nina is working on this._
- **Tags!** There are many...
  - `Preliminary` Means, just that—and to code at your own risk of needing to make updates, later, as things may change.
     - Anything could be preliminary: color, typography, layout, specific verbiage, or the concept as a whole. Best to ping nina to check first.
  - `PostBeta` means that if we're not actively in Beta, don't pay attention to this mockup—cuz it's got things in it that are out of scope for Beta.
  - `offline` means that all attributes of a screen reflect state-changes for when the Client is offline. Namely the gradient on the top bar, the Auth Widget, and the Reply Box change, and ideally the timestamp will pull from a different library to be formatted differently. The ability to download files from the server will also change, and static text changes in the files pane will reflect that.
  - `ActiveState` is one of the most under-utilized button states out there. Usually it's done with a dotted-line around a button that colorizes as disabled; most e.commerce and payment sites do it. It's important to tell the user "Hey, we're processing something... don't hit the button again, or freak-out that nothing's happening." More generally for this project however, any screens in Zeplin tagged with it will also reflect where a spinner/dot-dot-dot may go, what guiding text there may be, etc. Global _Network Activity Indication_ has not yet been completed, so that is not currently (10 May) reflected in what's on Zeplin.
  - Still working on this section—got a tagging question? Ask nina. 😸 

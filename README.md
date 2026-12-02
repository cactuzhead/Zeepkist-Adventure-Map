# Zeepkist Adventure Map
<img src="docs/assets/Zeepkist Adventure Map - Hero Banner v2.png" alt="Zeepkist Adventure Map" style="width: 500px; height: auto;">

<a href="zeepkist.cactuzhead.com">zeepkist.cactuzhead.com</a>


This website lets you track your progress in Zeepkist’s Adventure Map, including every level thumbnail and medal time.

Click any map pin to cycle through the different completion states, making it easy to mark your progress and quickly see which maps you’ve already completed.

## Release 1.5.1
Release 1.5.1 has added the Snowflake Youtube Videos and linked them to the cosmetics.

## Release 1.5.0
Release 1.5.0 has added or changed the following features:

* **Sign in with Steam**
    - Your Steam achievements can now be read and displayed on the new `Achievements List` page.
    - Only public Steam IDs and achievements are accessed. No personal data is stored.

* **DLC Button (with badge counter)**
    - Manually set which DLCs you own (not possible to do automatically through Steam).
    - Setting a DLC as owned will change all relevant DLC cosmetics to `Unlocked` in the `Cosmetics Index`.

* **TopBar Menu Revamp**
    - Some features have been moved into a new overflow hamburger menu:
        - Load
        - Save
        - Theme Toggle
        - Read Me
    - Added link button to `Achievements List` page

## Release 1.4.0
Release 1.4.0 expands what importing your `Progression.zeepsave` file will do:
- Now all your collectables will also be automatically found and your Adventure Map will update every time you import.
- If you use the import, you do not need to manually set each collectable (or medal).
- Cosmetics Index now differenciates between locked and unlocked collectables (locked are red)
- You can now filter using `All Cosmetics`, `Unlocked` or `Locked`.
- Note at the moment DLC and Steam Achievements cosmetics are always set to red/locked (I will work on fixing this next).
- Created my YouTube video of the Pumpkin Collectables.
- Added all the Pumpkin collectable YouTube links to levels and cosmetics index (hover over thumbnail for YouTube links).

## Release 1.3.0
Release 1.3.0 introduces automatically loading your `Progression.zeepsave` file which will do the following:
 - All your personal best times will be added to the level popup card (underneath the medal times)
 - Your medal times will automatically reflect your best time - i.e. you improve your best time and you now have a gold medal beating time
 - The Adventure Map pins will also change to reflect which is the best medal you have for that level
 - The original Import and Export buttons still work the same, but are now renamed to `Load` and `Save`
 - There is now an additional `Import Zeepsave` button which will read your current best times for the adventure map.

## Release 1.2.0
Release 1.2.0 includes all the Zeepkist v18 features, including:

 - Added L-01 to L-06 to the Adventure Map (as well as total gear count)
 - `L Author Times` video for L-01 to L-06
 - `L Collectables` video for all gears
 - Updated `I Collectables` video to include 10th Strange Gift
 - Added all 49 new collectables to the Cosmetics Index
 - Coded in the new Gears to the website so that they can be tracked like all other collectables

## Release 1.1.0
Release 1.1.0 introduces gift collection tracking, including:

- Red Gifts
- Paint Blobs
- Blue Feathers
- Wheels
- Strange Gifts
- Gear Gifts
- Medal Gifts
- Seasonal Pumpkins
- Seasonal Snowflakes

You’ll also find direct links to YouTube guides to help you collect gifts and complete author runs.

In addition, the new Cosmetics Index page lets you browse, search, and sort every cosmetic item currently in the game - over 3500 items so far. Where applicable, cosmetics also include links to YouTube videos showing how to unlock them.

<br>
  <div>
      <img src="docs/assets/ko-fi.png" alt="Ko-Fi" width="100" height="auto" style="vertical-align: middle;">
      <span>&nbsp;&nbsp;&nbsp;If you find value in this website and would like to support us, please consider using our <a href="https://ko-fi.com/cactuzhead">ko-fi</a></span>
  </div>
<br>

## Read Me
For full information please visit the websites readme file at https://zeepkist.cactuzhead.com/readme.html


































## Not Included in the Cosmetics Index
Competition and custom cosmetics are not included in the index, as these items are generally not available to all players.

## Note
Due to the way Zeepkist renders cosmetics as 3D objects using the same lighting conditions as the level environment, some items can be difficult to distinguish from one another. This is made even more challenging by the fact that certain cosmetics already look very similar in the first place.

As a result, despite my best efforts, there may occasionally be cases where a cosmetic has been incorrectly identified within the index.

The example below demonstrates this issue by comparing how the same cosmetic appears when collected in a level versus how it is displayed in the garage.

<img src="docs/assets/inGameVsInGarage.png" alt="in game vs in garage">



## Completion States
When you start, all the map pins should be set to a red cross icon, denoting an uncompleted level.

If you click on any map pin you can cycle through all the various completion states Uncompleted -> Bronze -> Silver -> Gold -> Author and back to  Uncompleted.

<img src="docs/assets/cycle.png" alt="completion states" style="width: 350px; height: auto;">

Every time you change the state, the map pin icon will move to the next state, and the popup card will change to reflect the current state (see border section below).


## Popup Card Behavior
Note that the popup card behavior had to be changed for version 1.1.0 due to the inclusion of collectables which need to be interactable on the popup cards.

Now, when you hover over a map pin, the popup card will appear and remain visible even after you move the mouse away, instead of disappearing automatically as it did before.

It will however change if you hover over another map pin.

## Closing the Popup Card
You can either click the `X` button on the top right of the card
--OR--
You can press the `Shift` key.

Holding down the `Shift` key is a simple way to prevent the popup card from appearing, allowing you to move your mouse freely without it getting in the way.


## Border
In the image below , you can see that the border of the popup card has changed to match the current status icon (Gold in this case).

<img src="docs/assets/completion.png" alt="completion states" style="width: 500px; height: auto;">

## Medal Times
The completed medals will have a tick mark next to their times and will also be brighter to indicate that you have completed these medals.

You can see in the image above, because the Gold medal has been completed, bronze and silver are also checked and brighter.  Only the green Author medal is dimmer and without a check mark.

## Automatic Medal Gifts
When you cycle though the state of the level from Uncompleted -> Bronze -> Silver -> Gold -> Author and back to Uncompleted the medals counter will automatically adjust itself to show how many cosmetics items you have unlocked.

<img src="docs/assets/medal-gifts.png" alt="medal gifts" style="width: 500px; height: auto;">

In the example above for level I-03, you can see that the medal counter is set to 2/8 in the first screenshot as you recieve 1 gift for both bronze and silver.

However, in the second screenshot where the player has now completed a gold medal time - the counter is now 7/8.  This is because you unlock 5 cosmetic items if you complete the gold medal time.

And the final medal is of course for beating the Author medal time.

## YouTube Videos
When you hover over the level's thumbnail, you might see one or more YouTube video links appear.

<img src="docs/assets/videoLinks.png" alt="video links" style="width: 250px; height: auto;">
</br></br>

Clicking a video will open it in a popup window, where you can watch either an `Author Run` or a guide showing you how to find and collect `All Collectables` in the level.

During October and December, you may also see videos for `All Pumpkins` or `All Snowflakes`, respectively.

To close the popup window, click the `X` button in the top-right corner or simply click anywhere outside the popup.

<img src="docs/assets/videoPopup.png" alt="video popup" style="width: 500px; height: auto;">

## Level Colors
The level name and the horizontal line beside it (representing the track) always match the color of the track on the main map. For example, all Y (YouTuber) levels are shown in red and all OR (Off-Road) maps are a bright green.

## Colletables
This bottom section of the popup card shows all the collectables, starting with the five permanet ones (red gift, blue feather, wheel, paint blob, strange & gear), then followed by the medals cosmetics for completing medal times (See `Automatic Medal Gifts` section above), and then the two seasonal collectables (pumpkins and snowflakes).

<img src="docs/assets/collectables.png" alt="collectables" style="width: 350px; height: auto;">

If a level has any collectables, they will be highlighted here and have text values for collected/total to their right.

Any collectables types not found in the level at all are dimmed, and have no text next to them.

<img src="docs/assets/collectablesGears.png" alt="collectables gears" style="width: 300px; height: auto;">

As of Zeepkist v18, we now have an additional collectable type - Gears.

They will be displayed on all level pop-up cards, although at this point in time, all will be dimmed except for L-01 to L-06 as no other map has gear gifts.

In zeepkist you have many different collectables hidden around the adventure levels as well as 3 red gifts, 1 blue feather and 1 wheel in the overworld map itself.

I have seperated all of these into two types: `permanent` and `seasonal`.

#### Permanent Collecatables
- Red Gift
- Blue Feathers
- Wheels
- Paint Blobs
- Strange
- Medal Times
- Gears

#### Seasonal Collectables
- Pumpkins
- Snowflakes

## How to Mark Collectables as Collected
<img src="docs/assets/giftCycle.png" alt="completion states" style="width: 350px; height: auto;">

You can click on each highlighted icon to advance their collected value by one.

If a collected value equals the total i.e. 3/3 then both the icon and its text will become dimmed.  If you click it a further time, they will both become highlighted again and the collected value will be reset to zero.

This way, you can easily tell whether you’ve collected all the gifts, as fully completed ones will appear dimmed.

</br></br>


# Top Menu Bar
The top menu bar is where stats and controls are available.

## Medal Counters
<img src="docs/assets/counters.png" alt="medal counters" style="width: 500px; height: auto;">

These counters show the totals for uncompleted levels and each medal - bronze, silver, gold and  author and a grand total which should always be 114 as the game stands right now.

In this example, you can see that the player has authored 53 levels, but still has 11 levels where they have not yet achieved at least a bronze rating.

## Collectible Counters
<img src="docs/assets/collectableCounters.png" alt="collectable counters" style="width: 500px; height: auto;">

Here you can see each collectable icon with a collectred/total value.
Once all of one type are collected their icon and text will be dimmed so you can easily see any remaining collectables.

After these collectable totals is a total count for all gifts.

<img src="docs/assets/totalGifts.png" alt="collectable counters" style="width: 250px; height: auto;">

You can toggle betweeen including seasonal gifts or not, by clicking the text.


## Controls
<img src="docs/assets/controls.png" alt="menu controls" style="width: 800px; height: auto;">

With the updated topbar in v1.5.0 some of the previous controls have been moved, whilst there are also some new controls added.

Some pages have different controls, but all now have the hamburger drop-down menu.

## Cosmetics Index, Adventure Map & Achievments List Buttons
Depending on which page you are on you will either see a `Cosmetics Index`, `Adventure Map` or `Achievements List` buttons.

These buttons will redirect you to the other web pages.

## Sign in with Steam
By using this new feature for v1.5.0, your Steam achievements can now be read and displayed on the new `Achievements List` page.

Additionally, any associated cosmetics in the `Cosmetics Index` will be set to `unlocked` and will change them from highlighted in red (locked) to their normal unlocked style.

🔒 Only public Steam IDs and achievements are accessed. No personal data is stored.

🌐 For this to work properly, in Steam go to **My Profile** > **Privacy Settings** and make sure these are set accordingly:

- **My Profile** must be set to Public.
- **Game Details** must be set to Public.
- In the **Game Details** section `Always keep my total playtime private...` should be unchecked.

## DLC Button
This new button (v1.5.0) has a badge counter to show how many DLC you have in Zeepkist.

<img src="docs/assets/dlcBadge.png" alt="cosmeticsTopBar" style="width: 120px; height: auto;">

If you hover over the button, you can use the checkboxes to indicate which DLC you have.

<img src="docs/assets/dlcCheckboxes.png" alt="cosmeticsTopBar" style="width: 350px; height: auto;">

This will effectively mark all the associated cosmetics in the `Cosmetics Index` to `unlocked` and will change them from highlighted in red (locked) to their normal unlocked style.

## Overflow Hamburger Drop-down
This new menu groups together some of the less frequently used controls, helping to keep the top bar cleaner and less cluttered.


<img src="docs/assets/hamburgerMenu.png" alt="cosmeticsTopBar" style="width: 300px; height: auto;">

## Save / Load (pre v1.3.0 called Export / Import)
I recommend exporting a backup of your data to a locally saved JSON file using the `Save` button in the hamburger drop-down menu.

This allows you to `Load` the data back into the same browser - or into a different browser or device if needed.

Please note that any changes made after saving will not automatically sync between browsers or devices.

You are also free to create and keep multiple save files if you wish - how you manage them is entirely up to you.

## Data Storage
Your data is stored locally in your browser using localStorage, which means it does not sync across different browsers or devices.

Before v1.3.0 - if you cleared your browser data or switched to another device or browser without a save file, your progress may have been unavailable or permanently lost.

Now, it is very quick to re-create your previous state by using these three features:
 - Import zeepsave file
 - Sign in with Steam
 - DLC checkboxes

 It is even quicker if you create a save file as this effectively reloads all three of those things at once - but it is now not a terrible thing if you do not.


## Light/Dark Theme
Toggling this will switch your page between the dark and light themes (dark is default).

## Read Me
If you are reading this manual then you have most likely already found the `Read Me` button in the hamburger drop-down menu.







## Import Zeepsave
As of version 1.3.0, you will now have an additional button called `Import Zeepsave`.

This button will allow you to open your `Progression.zeepsave` file which can normally be found in one of these folders:

### Windows Folder
`c:\Users\YOUR USER NAME\AppData\LocalLow\Steelpan Interactive\Zeepkist\Technical`

### Linux Folder
`~/.local/share/Steam/steamapps/compatdata/1440670/pfx/drive_c/users/steamuser/AppData/LocalLow/Steelpan Interactive/Zeepkist/Technical`

<img src="docs/assets/zeepsavePopup.png" alt="menu controls" style="width: 500px; height: auto;">

For ease of use, you can copy the file path by using the clipboard button to the right of the Windows or Linux sections on the popup that appears when hovering over the `Import zeepsave` button. 
Remember to change `YOUR USER NAME` to be correct for your Windows system. 

It is recommended that before you use this import feature, you always save your current data by pressing the `Save` button - just in case there is a problem.

Once you import the zeepsave file, all your personal best times will be added to the level popup card. As you can see in the image bellow, the personal best time is in purple directly underneath the medal times.
And as the personal best is between silver and gold times - only the bronze and silver times have been completed.

<img src="docs/assets/personalBestTime.png" alt="menu controls" style="width: 250px; height: auto;">

Your medal times will automatically reflect your best time - i.e. you improve your best silver medal time and you now have a gold medal beating time.

The Adventure Map pins will also automatically change to reflect which is the best medal you have for that level.

### Version 1.4.0 Update
Now the `Import Zeepsave` option will also grab all your unlocked cosmetics and update them in your adventure map automatically.

All Locked cosmetics will be highlighted in red in the Cosmetics Index page.

<img src="docs/assets/redLocked.png" alt="menu controls" style="width: 500px; height: auto;">

Note at the moment DLC and Steam Achievements are always set to red locked (I will work on fixing this next).


You can also now filter your results using the `All Cosmetics`, `Unlocked` or `Locked` dropdown.
And remember that you can use multiple filters to narrow down your search.

<img src="docs/assets/filterLocked.png" alt="menu controls" style="width: 400px; height: auto;">




### Update Times
If you want to update all the times, pins and unlocked cosmetics, you just have to re-import the `Progression.zeepsave` file and this will overwrite the old times and cosmetics counts.

Please note that your old save backup will still have the old times and counts - so it would be a good time to save a new backup file.

**`NOTE:`** If you manually change a pin to a higher medal than you have actually earned, that change will persist even after re-importing your `.zeepsave` file. You will need to manually change the pin back to the correct medal.

Alternatively, set the pin to a lower medal than you have earned - or, preferably, remove the medal entirely - and then re-import your `.zeepfile` to restore the correct medal.

**In short: manually edited pin values override imported values.**



## Window Scaling
While the map automatically scales to fit your window width, please note that the map pins may appear slightly misaligned by a few pixels.

For the best experience, I recommend viewing the map at the largest size possible on your PC - ideally at a width of 1300px or greater.



</br></br></br></br>



# Cosmetics Index Page
This page allows you to easily browse, search, and sort nearly all the cosmetics that are in the game.

These cosmetics are unlocked via `Adventure Map` collectables, medal times, achievements, DLC and you also get some free ones when you purchase Zeepkist.

I believe the only items that are *not* in the index are any competition or custom cosmetics.

## Top Menu Bar

<img src="docs/assets/cosmeticTopBar.png" alt="cosmeticsTopBar" style="width: 800px; height: auto;">

The top menu bar displays the number of currently viewable cosmetics alongside the total available. In the example above, all cosmetics are visible as no filters have been used, so the text is therefore shown as 3599/3599.

You can also use one or more of the dropdown menus to filter your results by `color`, `level`, `cosmetic type`, `unlocked status` or use the `text search box` for a broader search based on item criteria.

So for example, you can use the color dropdown and select `Blue` to find all items with some blue in them.  In this example you get a result of 252 `blue` cosmetics.
</br></br>

<img src="docs/assets/cosmeticBlue.png" alt="cosmeticsBlue" style="width: 400px; height: auto;">
</br></br>


You could then filter this large result further by choosing to also only show `hats` from the cosmetic types dropdown.  This reduces the result to 48 `blue hats`.

<img src="docs/assets/cosmeticBlueHat.png" alt="cosmeticsBlueHat">
</br></br>


Next you could filter it even more by adding a search box filter for `plaid`.
The result would be a list of 5 `blue plaid hats` as shown below.

<img src="docs/assets/cosmeticBluePlaidHat.png" alt="cosmetics" style="width: 800px; height: auto;">

</br></br>
By using various combinations you can easily filter your results to find a specific cosmetic.

For example you could search for `green` in the text box as well as using the color dropdown to select `red`, and then also only search for `paragliders`.
In this example your result would show 3 paragliders which feature green and red in them (example below).

<img src="docs/assets/cosmeticGreenRedParaglider.png" alt="cosmeticsBlueHat">

## Read Me
If you are reading this manual then you have most likely already found the `Read Me` button on the top menu bar.

## Cosmetics Index, Adventure Map & Achievments List Buttons
Depending on which page you are on you will either see a `Cosmetics Index`, `Adventure Map` or `Achievements List` buttons.

These buttons will redirect you to the other web pages.

## Light/Dark Theme
Toggling this will switch your page between the dark and light themes. You can set your preference separately for the Adventure Map and Cosmetics pages if you like.

## Sorting
You can additionally sort the results by name, level or location order in the garage, all in ascending or descending order.
This can be used alone or in combination with the other filters.

## Cosmetic Cards
<img src="docs/assets/cosmeticParagliders.png" alt="cosmeticsBlueHat" style="width: 500px; height: auto;">

Each cosmetic item will be displayed in a card with a lot of usefull information described in greater detail below.

## Card Thumbnail Section
In this top section you will see a thumbnail of the cosmetic item.

For each type of cosmetic, the background color will be different.
For example, all hats will have a green background, whilst every paraglider has a blue background.

## Unlocked Icon
In the top right of every thumbnail is a small icon denoting how this particular cosmetic is unlocked.

So you may see one of the following icons.

<img src="docs/assets/cosmeticIconUnlocked.png" alt="cosmeticsIconUnlocked">

Note that the Yannic smile icon is for included free cosmetic items that are already unlocked for you when you first play the game.

## YouTube Videos
Some cosmetic items will display a YouTube video link when you hover over their thumbnail.

Clicking the link will open a popup window containing a video guide that shows you how to obtain that specific cosmetic item.

This may link directly to the relevant timestamp in the level's `All Collectables` video or, for items unlocked by achieving a specific medal time, to the corresponding `Author Run` video.

<img src="docs/assets/cosmeticVideoLinks.png" alt="cosmetic video links" style="width: 250px; height: auto;">

### Collectable Cosmetic
If it is a collectable gift, then you will be shown where it is located and how to obtain it.

### Medal Cosmetic
In the case of a cosmetic that is unlocked by completing a level in a medal time, you will instead be linked to an `Author Run` video.

Note that the video only shows you my sucessful author run which may include skips or shortcuts.  For some lower medals (bronze, silver, gold) you may prefer to take a slightly easier route to safely get them if you don't think you can get the author medal at this point in time.

### DLC Cosmetic
DLC cosmetics do not have any associated YouTube videos as these are obtained by buying DLC from Steam (Early Access Testing DLC is free).

### Steam Challenge Cosmetic
And finally, achievement cosmetics are obtained by completeing Steam challenges.

Note that some achievements might have a different icon type in the top right of the thumbnail as they are obtained by doing something involving another icon.  For example the `1 Author Medal Achievement` will show a medal icon instead of an achievement icon.

All others will have my standard trophy achievement icon.

<img src="docs/assets/achievementIcon.png" alt="achievement icon">

However, all cosmetics which are Steam achievments will have their level vairable set to `Achievement` regardless of the displayed icon.
Therefore you can use the level dropdown filter to choose `Achievement` to view all cosmetics obtained by completing a Steam challenge.

## Card Information Section
Underneath the thumbnail section you will first find the description of the item.

Next, is the level number - although in some special cases it will show one of the following instead:-
- "Achievement"
- "Bobo Tires DLC"
- "Early Access Testing DLC"
- "Included with Zeepkist"
- "King's Day DLC"
</br></br>

Just below this is the cosmetic type folder in the garage where the cosmetic can be found.
These are either Zeepkists, Hats, Glasses, Wheels, Character, Paragliders or Horns.

The page and item number is at the bottom, so that you can find it more easily in the garage.

## Page & Item Numbers
The `Page` and `Item` numbers are based on having *all* of the readily available cosmetics unlocked.

Sometimes these item numbers may be slightly off as the folders will only show the cosmetics you have unlocked, so the item you want may be further to the left in the list. 

Also, I have not included any competiton or custom cosmetics in the index as these items are not generally available to everyone. Therefore, you may find that if you own one of these, it may also displace the location numbers slightly.

So for example, if you want to find the `green & black plaid shiny character`, look in `character` -> `whole character` -> `shiny plaid colors` -> `page 2` -> `item 2`

<img src="docs/assets/greenBlackPlaidShinyCharacter.png" alt="greenBlackPlaidShinyCharacter" style="width: 220px; height: auto;">

</br>
In the bottom right of each card is up to three colors that are featured in the cosmetic item.

There may be additional colors, but these are the most predominant colors.

Note that to keep the total number of colors to a minimum, and to make it easier to catagorise and find items, I chose these 15 colors to describe all cosmetics.

- Black
- Blue
- Bronze
- Brown
- Gold
- Green
- Grey
- Orange
- Pink
- Purple
- Rainbow
- Red
- Silver
- White
- Yellow

## Seasonal Video Links
Seasonal videos will only be available in either October or December for the Pumpkin and Snowflake collectables.
They should automatically be seen when hovering over the thumbnail when they are actually collectable to help prevent clutter and confusion for the rest of the year.

All YouTube videos are always available at https://www.youtube.com/cactuzhead at any time of the year - if you really want to see them.

**Note, I have not currently created the Snowflakes.**

I only started this project in January 2026 and so missed the chance to record these collectables with my 2nd Steam account (I had already completed them all in my main account), but I will endeavor to collect them all and update this website in October and December 2026 as soon as I can record, edit, publish the videos and update the websites json data.

**[UPDATE]** - The pumpkins video was added 2nd October 2026 - and is available as timestamped links when you hover over each levels thumbnail on the `Adventure Map` page.

I will post in the Zeepkist discord when they have been added.
        


</br></br></br></br>



# Achievements List Page
This page allows you to view your unlocked Steam achievements if you use the `Sign in with Steam` button on the main `Adventure Map` page. 

<img src="docs/assets/achievements.png" alt="cosmeticsTopBar" style="width: 500px; height: auto;">

🔒 Only public Steam IDs and achievements are read. No personal data is stored.

🌐 In Steam go to **My Profile** > **Privacy Settings** and make sure these are set accordingly:

- **My Profile** must be set to Public.
- **Game Details** must be set to Public.
- In the **Game Details** section `Always keep my total playtime private...` should be unchecked.







</br>
</br>
</br>
</br>
</br>
</br>
</br>
</br>
</br>
</br>
</br>








# DO NOT POST THIS

I have updated my interactive Zeepkist Adventure Map & Cosmetics Index website found at

**[zeepkist.cactuzhead.com](https://zeepkist.cactuzhead.com)**

The website helps you track your Adventure Map progress and explore Zeepkist's collectibles and cosmetics, with features including:

- Medal progression tracking (import your progress directly from a .zeepsave file)
- Collectible gift progression tracking (import your progress directly from a .zeepsave file)
- `NEW` Achievements List page (Sign in with Steam to view your achievements)
- `NEW` DLC tracking - Use the new DLC button and badge counter to manually mark your owned DLC as unlocked in the Cosmetics Index.
- `NEW` Updated the topbar and added an overflow hamburger menu to clean up the interface
- Detailed level statistics
    - Level thumbnails
    - Medal times
    - Personal best times
- YouTube guide links
    - Author runs
    - Collectable locations
    - Halloween Pumpkin locations
- Load and save your adventure map data

## Release 1.5.0
Release 1.5.0 has added or changed the following features:

* **Sign in with Steam**
    - Your Steam achievements can now be read and displayed on the new `Achievements List` page.
    - A new `Steam Stats` page to show various info.
    - Only public Steam IDs and achievements are accessed. No personal data is stored.

* **DLC Button (with badge counter)**
    - Manually set which DLCs you own (not possible to do automatically through Steam).
    - Setting a DLC as owned will change all relevant DLC cosmetics to `Unlocked` in the `Cosmetics Index`.

* **New Pages**
    - Achievements List
    - Steam Stats
    - Read Me

* **TopBar Menu Revamp**
    - Some features have been moved into a new overflow hamburger menu:
        - Load
        - Save
        - Theme Toggle
        - Lock Map Clicks
        - Read Me













**[my github](https://github.com/cactuzhead)**
and for full documentation visit my github page here
https://github.com/cactuzhead/Zeepkist-Adventure-Map

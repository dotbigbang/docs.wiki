# Intro to dot big bang Development

This doc should help you get started. Feel free to contact Charles (@meheleventyone), Pennie (@pennie -o-) or any of the other developers on the dotbigbang Discord server with any questions you may have as you go along.

Note! Dot big bang is in alpha, there are lots of rough edges! We’re always very eager to hear your feedback on how we can improve it :)

## What is dot big bang?
dot big bang is a platform that lets you play and make games solo or multiplayer right in your browser. It works everywhere (desktop, mobile, smart fridges).

dot big bang comes with built-in editors to create all the things you need for a game, both graphical (voxel objects) and logical (scripts). Edits can be made in multiplayer live in a running game. We also support massive multiplayer interactions with our Constellation system that enables thousands of people to interact in the same game.

## Setup
1. You will need two sets of  log in details to use the early access environment:
   * First, You should have been sent the access details for the early access environment via Discord, note that these details are separate from your dot big bang account. Enter those details in [this](https://i.imgur.com/qkSPFcw.png) dialog the first time you load the site and save them in your browser for convenience.
   * Second, please create a new email-based (not Facebook) account, please use your Discord username, then ask a dev to enable your account. (This doesn't apply to people with accounts that were already migrated from production.)

2. Use Chrome, or a Chrome-derived browser (e.g. Chromium, Brave, the new version of Edge). We’ve found that Chrome is the fastest browser with the best development tools. We make efforts to support other browsers, but Chrome dev tools are what we use internally so they’re guaranteed to work.

## Getting Started
1. Have a look at the [example game](https://earlyaccess.dotbigbang.com/admin/oldgameeditor/354f578203d746bfa8c484fa934a1205/dbb-quickstart?mp=earlyAccess1) that shows how to do many common things in the engine. Click on the pillars and read their scripts by clicking the pencil icon in the script components.

2. To make a new game, visit earlyaccess.dotbigbang.com/admin/oldgameeditor

3. Save your game by clicking the “save” button.

4. Run your game in multiplayer mode by adding ?mp=<sessionName> to the end of the URL. <sessionName> should be composed of lower and uppercase letters. [Here’s an example](https://earlyaccess.dotbigbang.com/admin/oldgameeditor/3ffb906f7dbd4e808571603ff4882ef0/microroyale?mp=fooBarBaz)
 
5. Open additional browser windows with the same URL to join your game multiple times. This is useful for testing. In Chrome you can right-click a tab and click “duplicate”

**Note on admin tools**
> During this early access period, you’ll be using the same admin game editor that the development team use. That means you’ll see “admin” and some other things in links that might look a little peculiar, and you might have to do some manual things that will be automated in the final release editor.

> You might have seen that we have a new, simpler editor live on the production dot big bang site. Before release, the key features of the admin game editor will be migrated to the new editor.

### [Next: Engine Overview](https://github.com/dotbigbang/docs/wiki/Engine-Overview)

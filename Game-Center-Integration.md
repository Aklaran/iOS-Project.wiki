# Game Center

## 3 main components:

1. Game Center service - store/process data on Apple servers
2. Game Kit framework - add Game Center support 
3. Game Center app - central location for Game Center features

Game Center integration achieved by implementing authentication & at least 1 other Game Center feature

## Creating a Game Center-aware Game

### Development Considerations

**Main takeaway**: _Put off adding Game Center until the rest of the game is built out._

- Will have to register for iTunes Connect as soon as we want to test Game Center features
    - We'll pull iTunes Connect assets from a private Apple test server
    - Develop all of core game features **before** adding Game Center to delay registering for iTunes Connect

- Will have to store some assets on Apple servers to pull at runtime, and will have effects on testing

- Will have to display Game Center ViewControllers and Banners at specific times
    - Authentication
        - Display Game Center Authentication on Title/Loading screen
        - If already authenticated, displays welcome back banner on Title/Loading screen
    - Leaderboard/Achievements
        - Have a button to go to leaderboard on menu
        - Show leaderboard after level completion
        - This segue will allocate, init, and present a Game Kit ViewController
    - Achievement banners
        - Display dynamically as player achieves things in the game

- Can change sounds GameCenter makes
    - Overwrite name (e.g. GKInvite) in a .caf, .aif, or .wav file in the app bundle

- Assets/processes related to Game Center will be hard to change upon release.
    - Must extensively test so we don't have to change + introduce irregularities

### How to Implement

1. Create an iTunes Connect record for your game, using the game’s bundle ID. Enable Game Center in the iTunes Connect record; setting this flag in the iTunes Connect record authorizes the Game Center service to allow your game to connect to it.
2. Create an explicit App ID using your game’s bundle ID.
3. Enable Game Center in this App ID; this authorizes the app on the device to contact Game Center’s servers.
4. Create a new provisioning profile using this new explicit App ID.
5. Test to ensure you can build and sign your game using this profile.
6. Add the Game Kit framework to your project.
7. Import the GameKit/GameKit.h header.
8. Add the Game Center key to the list of capabilities your app requires from the device.
7. Implement Authentication
8. Implement Leaderboards
9. Implement Achievements

## Displaying Game Center User Interface Elements

### Fullscreen UI

Game Center gives us ViewControllers to use. Steps:
1. Create a new instance of [GKGameCenterViewController](https://developer.apple.com/documentation/gamekit/gkgamecenterviewcontroller)
2. Set your current VC as a delegate to the new Game Center VC
3. Segue to the Game Center VC

### Banners

Create a new instance of [GKNotificationBanner](https://developer.apple.com/documentation/gamekit/gknotificationbanner), can display a title and a message.

## Authentication

### The Local Player

Game Center stores all information about players in [GKPlayer](https://developer.apple.com/documentation/gamekit/gkplayer) objects.

GKPlayers store `playerID`, `displayName`, and other game-related information. 

The player authenticated on a device is that device's `Local player`.

`playerID` is the primary key of a `GKPlayer` object, so whenever we save/reference information related to a player locally, we should employ their `playerID`.

### Steps to authenticate a Local Player

1. Create a method that sets the authenticateHandler property.
   1. Retrieve the shared instance of the GKLocalPlayer class
   2. Set the local player's [authenticateHandler](https://developer.apple.com/documentation/gamekit/gklocalplayer/1515399-authenticatehandler) property to a block object that handles authentication.
      - Game center will then handle authentication by itself. 
2. Call this method as early as possible (launch screen)
    - If a player is already authenticated on the device, this method will just return that player and show a banner.
3. Once we confirm that the player is authenticated, active Game Center code including... 
    - Fetching player data using [loadPlayersForIdentifiers:withCompletionHandler:](https://developer.apple.com/documentation/gamekit/gkplayer/1520723-loadplayersforidentifiers) method in `GKPlayer` class.
    - Displaying local player's name
    - Fetching save states
    - Fetching friends & leaderboards
    - Fetching achievements & achievement progress

### Development Considerations

- Always check the [authenticated](https://developer.apple.com/documentation/gamekit/gklocalplayer/1515402-isauthenticated) property of a local player object before doing Game Center actions on it.
- We don't have to display errors for auth failures; Game Center will handle.

## Leaderboards, Achievements, and Challenges

[Read the Apple docs!](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/GameKit_Guide/Achievements/Achievements.html#//apple_ref/doc/uid/TP40008304-CH7-SW7)

### Achievements

#### Achievement Checklist

1. Design achievements
2. [Configure achievements in iTunes Connect](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/GameKit_Guide/Achievements/Achievements.html#//apple_ref/doc/uid/TP40008304-CH7-SW15)
3. [Add code to report progress to Game Center](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/GameKit_Guide/Achievements/Achievements.html#//apple_ref/doc/uid/TP40008304-CH7-SW8)
4. [Add code to load progress from Game Center](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/GameKit_Guide/Achievements/Achievements.html#//apple_ref/doc/uid/TP40008304-CH7-SW11)

#### Achievement Design

Achievements have properties:

- Goal statement: What you need to do to earn the achievement. 2 optional types...
  - Triggering Condition: One event earns the achievement (beating a boss)
  - Quantity: Collecting multiple items earns the achievement.
  - These conditions must be tracked in game logic.
- Value: how many points it's worth
- Visibility: whether or not you can see it at the start of the game
- Repeatibility: whether or not you can get the achievement multiple times

We should design varied achievements that reward different levels of skill & commitment, and we should get creative!

### Leaderboards

#### Leaderboard Checklist

1. Create scoring mechanism for leaderboard
2. Configure leaderboards in iTunes Connect
3. Add code to report scores to Game Center
4. Add code to display leaderboards

#### Scoring Mechanism

Can choose any metric we want, as long as it **returns a 64-bit integer**.

There is much, much more... [read the docs](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/GameKit_Guide/Achievements/Achievements.html#//apple_ref/doc/uid/TP40008304-CH7-SW7) for full implementation details.
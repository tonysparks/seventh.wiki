Scripting
==
The Seventh uses [Leola](https://github.com/tonysparks/leola) as its scripting engine.  Maps may be scripted by creating the following files:

* `[mapname.json].client.props.leola`
  * This is client side scripting to add visual/sound effects.  This is non-authoritative of the server.  This is always applied no matter the game type.
* `[mapname.json].client.[game type].leola`
  * Same thing as the `client.props.leola` only that it is applied per game type.
* `[mapname.json].props.leola`
  * This is server side scripting which allows the scripter to add game timers, triggers, spawn entities and listen for server side events.  This is always applied no matter the game type.
* `[mapname.json].[game type].leola`
  * Same thing as `props.leola` only that it is applied per game type.

Game Types
==
* Team Death Match (`tdm`)
* Objective (`obj`)
* Capture the Flag (`ctf`)
* Survivor (`svr`)

Game Events
==
* BombDisarmedEvent
* BombExplodedEvent
* BombPlantedEvent
* FlagCapturedEvent
* FlagReturnedEvent
* FlagStolenEvent
* GameEndEvent
* KillRollEvent
* KillStreakEvent
* PlayerAwardEvent
* PlayerJoinedEvent
* PlayerKilledEvent
* PlayerLeftEvent
* PlayerSpawnedEvent
* RoundEndedEvent
* RoundStartedEvent
* SoundEmittedEvent
* SurvivorEvent
* TileRemovedEvent


Example Scripts
==

Server side script that always runs for the map `Carentan`

File name: `carentan.json.props.leola`

```javascript

// spawn a tank
var tank = game.newTank(620, 835)

// Add Doors
var door1 = game.newDoor(607,940, -1, 0)
var door2 = game.newDoor(31,716, -1, 0)

// Add a light source
var light = game.newLight(647,960)
light.setLuminacity(1)
light.setColor(1,1,1)
light.setSize(128)


// Flicker a Light, randomly trigger the function between 50msec and 60sec looping
game.addRandomGameTimer(true, 50, 60, def() {
        // change the luminacity of the light source
	var lum = light.getLuminacity()
	if lum < 1 {
		light.setLuminacity(1)				
	}
	else {
		light.setLuminacity(0.25)				
	}
})


// When a door opens, cause an explosion
class DoorBomb(door) {
	var isActive = false
	
        // the game engine checks this trigger condition; if true will call the  execute method
        // after a trigger has been fired, it is removed
	var checkCondition = def(game) {
		return !isActive && door.isOpened()
	}
	
        // executes when the trigger condition is met
	var execute = def(game) {
		isActive = true
                // spawns an explosion, probably killing whoever opened the door
		game.newBigExplosion(door1.getCenterPos(), door1, 20, 15, 5)
		
		// add this trigger back after 5 seconds
		game.addGameTimer(false, 5000, def() {
			isActive = false
			game.addTrigger(this)
		})
	}
}

// add the door bomb trigger 
game.addTrigger(new DoorBomb(door1))


// When a player dies, spawn a health pack
game.addEventListener("PlayerKilledEvent", def(event) {
	console.println(event.getPlayer().getName() + " died by " + event.getMeansOfDeath().name())
	
	game.newHealthPack( event.getPlayer().getKilledAt() )
})
```

Client Side script that only runs if the game type is `Team Death Match`

File name: `carentan.json.client.tdm.leola`
```javascript

// make this night time by adjusting the ambient light intensity, give it a blue hue too
var lightSystem = game.getLightSystem()
lightSystem.setAmbientColor(0.85, 0.85, 1)
lightSystem.setAmbientIntensity(0.7)

// load some ambient sounds (background explosions and crickets)
var ambientSounds = {			  
	bombs -> [game.loadSound("./assets/sfx/ambient/explo_distant01.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant02.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant03.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant04.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant05.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant06.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant07.wav"),
			  game.loadSound("./assets/sfx/ambient/explo_distant08.wav")],
			  
	cricket -> [game.loadSound("./assets/sfx/ambient/cricket.wav")],
}

// play a random sound of a sound type
var playSnd = def(type) {
	return def() {		
		var rand = game.getRandom()
		var index = rand.nextInt(length(ambientSounds[type]))

		var sound = ambientSounds[type][index]		
		if sound {		
			game.playGlobalSound(sound)
		}
	}
}

// when the Round Starts, game in some client side game timers that randomly
// play cricket and bomb sounds
var onRoundStarted = def(game) {
		
	game.addRandomGameTimer(true, 1000, 2500, playSnd("cricket"))		
	game.addRandomGameTimer(true, 5000, 12500, playSnd("bombs"))
}

// free the sound's from memory once the game is finished
var onDestroy = def(game) {
	ambientSounds.bombs.foreach(game.unloadSound)
	ambientSounds.cricket.foreach(game.unloadSound)
}
```
 
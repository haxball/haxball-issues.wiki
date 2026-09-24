## 24/09/2026
* Added `RoomObject.InputFlags`

## 20/09/2026
* Added `RoomObject.onPlayerInput`
* Added `PlayerObject.input`

## 19/10/2023

* Added `RoomObject.onTeamsLockChange`

## 20/03/2019

* Added `RoomObject.setRequireRecaptcha`

## 29/07/2019

* Added `RoomObject.CollisionFlags`
* Added `RoomObject.getDiscCount`
* Added `RoomObject.getPlayerDiscProperties`
* Added `RoomObject.setPlayerDiscProperties`
* Added `RoomObject.getDiscProperties`
* Added `RoomObject.setDiscProperties`
* Added `RoomObject.setPlayerAvatar`
* Added `RoomObject.setKickRateLimit`
* Added `RoomObject.onKickRateLimitSet`
* Added `RoomObject.sendAnnouncement` (replacement for sendChat in rooms with "noPlayer")
* Added `RoomObject.reorderPlayers`
* Added `"noPlayer"` room config option that removes the host player.

## 22/10/2018
* Added `RoomObject.setPassword`

## 12/10/2018
* Added headless room opening token for solving recaptcha in a different machine.
* Added optional `targetId` to `RoomObject.sendChat`
* Added `PlayerObject.auth` and `PlayerObject.conn` on the `onPlayerJoin` event.
* Added `RoomObject.clearBan`
* Added `RoomObject.getPlayer`
* Added `RoomObject.onRoomLink`

## 05/06/2018
* Added `RoomObject.startRecording`
* Added `RoomObject.stopRecording`
* Added `RoomObject.onGamePause`
* Added `RoomObject.onGameUnpause`
* Added `RoomObject.onPositionsReset`
* Added `RoomObject.onPlayerActivity`
* Added `RoomObject.onStadiumChange`
* Fixed bug where changing stadium or changing score/time limit immediately after calling `stopGame` would be ignored.

## 21/05/2018
* `RoomObject.onPlayerChat` now lets you filter messages
* Added `RoomObject.setTeamsLock`
* Added `RoomObject.setTeamColors`
* Added `RoomObject.getBallPosition`
* Added `RoomObject.onPlayerBallKick`
* Added `RoomObject.onTeamGoal`
* Added `RoomObject.onGameStart`
* Added `RoomObject.onGameStop`
* Added `RoomObject.onPlayerAdminChange`
* Added `RoomObject.onPlayerTeamChange`
* Added `RoomObject.onPlayerKicked`
* Added `RoomObject.onGameTick`
* Added `PlayerObject.position`
* Fixed bug that caused the headless host room to not update the number of players in the room list when a player leaves.

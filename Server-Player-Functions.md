## SS.Player.GetPlayerFromId(id)
```lua
 local player = SS.Player.GetPlayerFromId(1)
 local job = player.job
 print(job)
```
Prints the job of the player with perm ID 1

## SS.Player.GetPlayerFromSource(source)
```lua
 local player = SS.Player.GetPlayerFromSource(source)
 local job = player.job
 print(job)
```
Prints the specific player datas job

## SS.Player.Save
```lua
 SS.Player.Save(source)
```
Saves the player information, grabbed from a specific source

## SS.Player.GetAll
```lua
 SS.Player.GetAll()
```
Returns a table value of all players on the server, and also returns a table count of all players

## SS.PLayer.SaveAll
```lua
 SS.Player.SaveAll()
```
Saves all players on the server
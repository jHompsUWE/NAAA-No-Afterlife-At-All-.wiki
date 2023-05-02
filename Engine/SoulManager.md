# Soul Manager
## All Souls Here
###### STUFF
###### OF
###### UNENDING
###### LIFE



## Contents:

* [TDD](SoulManager#tdd)
* [GDD](SoulManager#gdd)







# TTD

## Inherited Functions
* #### `void awake(GameData& _game_data) override;`
     awake function inherited from [Manager](Manager)

  *    Seeds random `Srand(std::time(nullpty))`

* #### `void update(GameData& _game_data) override;`
    update Function inhereted from [Manager](Manager)
  * runs souls checking for zones: `ZoneCheck();`
  * runs souls wandering around: `Wander();`
  * update soul count through the [Event System](Event) to [UI Remote](G_UI) `EventType::SOUL_UPDATE;`
* #### `void lateUpdate(GameData& _game_data) override;`
  * lateupdate inherited from [Manager](Manager)
## Additional Functions:

* #### `AddSoul()`
      adds Souls to the game by randomising stats to make the earth belif
* #### `TotalSoulsAmmount(Plane _plane)`
        
* #### `ZoneCheck()`
      Zone Checking the Souls first that around it then as long as they dont have a connecting road 
      the next 3 radius of buildings. If they are connected move on as they need to be on the 
      closest road to enter that builidng
* #### `Wander()`
      Wander moves the unzoned souls arount the connected roads randomly

# GGD

chose to make each soul come with a religion but unlike the actuall game we keep track of evey single soul all their way back to its casting into a EMBO

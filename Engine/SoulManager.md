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

## Inherited Funtions
* #### `void awake(GameData& _game_data) override;`
     awake function inherited from [Manager](Manager)

  *    Seeds random :: `Srand(std::time(nullpty))`

* #### `void update(GameData& _game_data) override;`
    update Function inhereted from [Manager](Manager)
  * runs souls checking for zones: `ZoneCheck();`
  * runs souls wandering around: `Wander();`
  * update soul count through the [EVENTSystem](Event) to [UIremote](G_UI) `EventType::SOUL_UPDATE;`
* #### `void lateUpdate(GameData& _game_data) override;`

## Additional Functions:

* #### `AddSoul()`
* #### `TotalSoulsAmmount(Plane _plane)`
* #### `ZoneCheck()`
* #### `Wander()`


# GGD
* `playedSince` *time* First time player started Cutie Clicker since this was added.
* `clicks` *number* Number of clicks cutie-clicker has received.
* `cuties` *object* Cutie data
  * `current` *array* Array of current cutie indices
    * number *number* A cutie index 
  * `list` *array* Array of cuties
    * number *object* A cutie
      * `cutie` *string* Cutie type
      * `lv` *SchemeNumber* LV
* `xp` *SchemeNumber* XP
* `mp` *SchemeNumber* MP
* `lastXpDrain` *timestamp* Last time XP was drained
* `burst` Burst object. Only exists during bursting.
  * cutie *string* *SchemeNumber* BP
* `preBurst` *true* setup stage for bursting
* `postBurst` *number* finish up bursting
* `tempClickStreakPassive` `tempClickStreakTime` *boolean* Temporary, will be removed.
* `menu` *object* Menu data
  * `active` *boolean* If menu is active
  * `scrolltop` *number* scroll position from top
  * `script` *string* currently active script
  * `state` *object* menu state (depends on script)
* `totalLv` total LV
* `totalBurstSuccess` total burst successes
* `totalBurstFails` total burst fails
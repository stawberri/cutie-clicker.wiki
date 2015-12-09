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
* `totalCuties` *SchemeNumber* total number of cuties acquired
* `totalLv` *SchemeNumber* total LV
* `totalBurstSuccess` *SchemeNumber* total burst successes
* `totalBurstFail` *SchemeNumber* total burst fails
* `cutieStats` *object* Cutie stats
  * cutie type *object* cutie type stats are for
    * `count` *SchemeNumber* number of cuties of this type acquired
    * `totalLv` *SchemeNumber* total Lv for this cutie
    * `totalBurstSuccess` *SchemeNumber* burst successes for this cutie
    * `totalBurstFail` *SchemeNumber* burst failures for this cutie
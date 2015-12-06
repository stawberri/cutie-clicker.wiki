* `cc` *object* Root cutie clicker object.
  * `v` *string* Version number
  * `f` *boolean* Just a check to see if cc is running locally
  * `getScript` *function* Loads a script. Will be used to help with caching and updates.
  * `cuties` *function* Creates a cutie instance from cutie data
    * string *function* Cutie class for each cutie type
      * `rarity` *number* Rarity of cutie
    * `add` *function* Adds a cutie
    * `list` *function* Fetches cutie data (not instances)
    * `listTime` *timestamp* Time of last list change.
    * `m` `l` `r` *function* Get current cuties
  * `init` *function* Initialization function for first launching cutie clicker.
  * `ls` *object* Rhaboo localStorage object.
    * `v` *number* Data version number.
    * `d` *object* Stores all data cutie clicker needs to save.
  * `stats` *object* Player manipulation
    * `clicks` *function* Get / set click count
      * `add` *function* Add to click count
  * `util` *object* Helper methods
    * `rhanum` *function* Gets / sets numbers in data
  * `loop` *object* Contains loop functions that run functions every interval!
    * `task` *function* Slowest loop
    * `tick` *function* Medium loop
    * `render` *function* Fastest loop
  * `burstReady` *boolean* bursting is ready
  * `burstStart` *boolean* notify loop to start bursting
  * `burstEnd` *number* notify loop to stop bursting (fail is negative, pass is positive)
  * `menu` *function* like `cuties`, but menu.
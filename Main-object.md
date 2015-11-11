* `cc` *object* Root cutie clicker object.
  * `init` *function* Initialization function for first launching cutie clicker.
  * `ls` *object* Rhaboo localStorage object.
    * `v` *number* Data version number.
    * `d` *object* Stores all data cutie clicker needs to save.
  * `ss` *object* Rhaboo sessionStorage object.
    * `v` *number* Data version number.
    * `d` *object* Stores all data cutie clicker needs to save.
  * `stats` *object* Player manipulation
    * `clicks` *function* Get / set click count
      * `add` *function* Adds a value to click count
  * `util` *object* Helper methods
    * `rhanum` *function* Gets / sets numbers in data
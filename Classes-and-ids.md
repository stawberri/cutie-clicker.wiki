# Website
* `html.nojs` JavaScript disabled
* `html.site` Non-game website
  * `#site-content-shield` A shield layer for modal stuff
  * `#site-game-loading` Loading messages
  * `#nojs` Link to enable-javascript.com

# Game (Structure)
* `body` *cutie event*
* `#layers-under-ui` For pushing everything back (parallax wise) once the menu comes up.
  * `#layer-background` Layer behind cuties
  * `#layer-cutie` Layer cuties go on
    * `#cuties` Cuties go inside this container. Contains padding to keep
      stuff from overlapping with other layers.
      * `.cutie-view` `#cutie-l` `#cutie-r` `#cutie-m` *cutie type*, *rarity* Displayers for cuties.
        * `.cutie-embed` jquery load element for cuties. First safe element for cutie css files to manipulate 
  * `#layer-foreground` Layer in front of cuties
* `#layer-ui` Layer UI elements go on
  * `#cutie-clicker` Giant, invisible button that players click on.
  * `#cutie-stats` A container for stats to go in
  * `#cutie-bar` Bottom status bar
    * `.cutie-bar-slot` `#cutie-bar-l` `#cutie-bar-r` `#cutie-bar-m` *cutie type*, *rarity* Cutie card holder.
      * `.cutie-card` Actual cutie cards
        * `#cutie-bar-m #xp-gauge` XP gauge
* `#layer-effects` Layer for fullscreen, over UI effects
* `#layer-burst` For bursting
  * `#burst-content` Content for bursting
  * `#burst-cover` Covers everything
  * `#burst-ui` UI for bursting
    * `#burst-xp-gauge` An extra xp bar
* `#update-available` A message that an update is available! On top of everything else, for obvious reasons.

# Reused
* `.cutie-card`
  * `.background`
  * `.glyph` Text on cutie card
  * `.foreground`
  
# Generic
* *cutie type* `.cutie-|cutie type id|`
* *rarity* `.rarity-|number|`
* *cutie event* `.ce-|event name|`
  * `mousedown` Mouse is currently held down over cutie
  * `recent-click` Mouse was (or is) held down recently (removed with timeout)
  * `burst-ready` Bursting is ready
* *cutie value* `.cv-|value name|`
  * `xp-percentage-height` `xp-percentage-width` Sets element size to a percentage of targetxp.
  * `mp-cost` Sets content of element to mp cost converted version of `data-cost`
* parallax
  * `.parallax-|number|` Moves *with* mouse. Ranges from 0 - 4.
  * `.parallax--|number|` Moves *against* mouse. Ranges from 0 - 4.
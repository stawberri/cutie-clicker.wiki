# Website
* `html.nojs` JavaScript disabled
* `html.site` Non-game website
  * `#site-content-shield` A shield layer for modal stuff
  * `#site-game-loading` Loading messages
  * `#nojs` Link to enable-javascript.com

# Game (Structure)
* `#layer-background` Layer behind cuties
* `#layer-cutie` Layer cuties go on
  * `#cutie-view` *cutie event classes* Cuties go inside this container. Contains padding to keep
    stuff from overlapping with other layers.
    * `.cutie-display` `#cutie-l` `#cutie-r` `#cutie-m` *cutie type classes* Displayers for cuties.
      * `.cutie-embed` jquery load element for cuties. First safe element for cutie css files to manipulate 
* `#layer-foreground` Layer in front of cuties
* `#layer-ui` Layer UI elements go on
  * `#cutie-bar` Bottom status bar
* `#layer-effects` Layer for fullscreen, over UI effects
# Game (global)
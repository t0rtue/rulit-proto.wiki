# 0.1.0 - Beast

## Basic interface

* editable rulebook with main parts
    + Material, Goal, Actions, Turn, Setup, Theme
* playable game preview with main windows
    + Board
    + Turn management (display, next button, phase indicator)
    + Player
    + Allowed actions list
    + Selected token info
    + Hovered token info
    + Helpers
        - highlight allowed board positions for Move action.
        - message box
            * "impossible action for selected token"
            * "select destination" when doing Move action
    + Editor mode
        - tokens list allowing Put action for each token on a tile 


## Board

* board layouts
    + square grid
    + hexa grid
* board sizing

# Token

* token creation
* token edit
* token properties edit

#  Actions

* put
    + config
        - selectable token type
        - dest position : tile|corner|border
* get
    + config
        - quantity :  number
        - of : player property
* move
    + config
        - selectable token type
        - dest position
            * neighbors tile|corner|border
            * distance max (move area) : number | token property 
* interact

# Turn

* add phase
* configure phase
    - actions list allowed in the phase as many time player want

# Theme

* configurable background color

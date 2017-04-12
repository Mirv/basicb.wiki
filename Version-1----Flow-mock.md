Note:  `Nothing of the game DSL should touch the devise user table!`

Sign up

1. User is created
1. User record made
1. above triggers a model filter_action to make dashboard record
---

Make campaign
1.  Set variable with dash_id
1.  Click new campaign & get redirected to that controller
1.  Either raw create of each table 
or
1.  or use scope chain around the collection in M:M dash ... `player = current_user.dash.first.players.create!(screenname: "blah")`
1. create record with player.campplays.new(campaign_id: "x")


---

1. Dash should display 

* Create campaign
* Join campaign
  * Should provision a new default entry to be edited by player at later time
* List of current campaigns to interact with


* Player creation
  * Obvious create a player, if that succeeds ...
    * Making a player should assign it to both userplays 
    * player should have link made to dashes (dashplayers join table)



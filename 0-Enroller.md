#  About

#### Enroller

Logging into a game & playing the game are two separate concerns.  Enroller is a multi-tenant rails engine that handles the user creation / login link (via Devise) & connecting it to the actual game logic.  

This is accomplished via some migration tables & helpers.

The migration tables establish the `has_many: :through` relationships to allow a user entity to play multiple games or run multiple games as they choose.  The helpers provide connection from the dash board to the game, hooks for you to load nested tables for displaying which games the user chooses to view / play.
 

# Requirements

### Interfacing models

#### Tracking table

The table organizing the enrollment & holding all the rows which were created in the process of signing a user up.  Hoping to set this up by initializer file to generate migration. 

#### Player table

The character/player/entity in the game that controls the country/organization.

#### Country table

The country/organization that ultimately controls the elements/entities

#### User table

For devise to hook into - perhaps as some point this becomes internally namespaced & a helper provided to access

#### Devise

The authentication system

#### Messaging system for reporting 

devise style layout call in `app/views/layouts/application.html.haml` ...

```
= render partial: 'layouts/devise_messages' 
```

Which then executes a flash message template ...

```
.devise_messages
 - if notice
  %p.alert.alert-success= notice
 - if alert
  %p.alert.alert-danger= alert
```
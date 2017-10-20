# Requirements

## Interfacing models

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
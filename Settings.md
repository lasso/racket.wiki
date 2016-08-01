# Settings

You can apply settings in Racket in two ways.

a) Globally
```ruby
settings = { setting_1: 'value_1', setting_2: 'value_2' } 

run Racket::Application.using(settings)
```
b) For a specific controller
```ruby
class MyController
  setting :setting_1, 'value_1'
  setting :setting_2, 'value_2'
end
```
All global settings are inherited by the controllers, so if you want to have a set of default settings but want to have other settings on a specific controller you can combine the methods above.

## Available settings

This is the current list of settings that Racket understands.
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

| Name | Description | Default value | Applicable in controller context |
|------|-------------|---------------|----------------------------------|
| controller_dir | Root directory for controller files | `root_dir/controllers` | no |
| default_content_type | Default content type | `text/html` | no |
| default_controller_helpers | What controller helpers to load by default | `[:routing, :view]` | no |
| mode | Runtime mode, either `:dev` or `:live` | `:live` | no |
| warmup_urls | A list of URLs to visit on application start| `[]` | no |
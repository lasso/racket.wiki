# Controllers

Controllers are classes where all your application's business logic resides. To add a new controller to Racket, you need to do two things:

1\. Create a class that inherits from `Racket::Controller`
```ruby
class MyFirstController < Racket::Controller
  # controller code omitted
end
```
The name of the Controller class does not matter, you can name it anything you want as long as it inherits from `Racket::Controller`.

2\. Place the file where you saved your controller class somewhere below the _controller root directory_. The controller root directory can be configured the be anywhere on the file system, but by default it is set to the directory `controllers` in your application directory. Typically, your file hierarchy looks something like this:
```
application_directory/
  config.ru
  controllers/
    my_first_controller.rb
    foo_dir/
      foo_controller.rb
```
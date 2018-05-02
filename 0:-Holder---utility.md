```
  def setup
    purge_table(Pet)
  end
  
  def purge_table(instance_of)
    Array(instance_of).each do |x|
      x.name.constantize.all.delete_all
    end
  end
```

Administrate - [Tutorial](https://medium.com/@andrewmtodd/how-to-set-up-thoughtbot-s-administrate-gem-in-a-new-rails-project-15f09ffd0f5d),  [Official Installation Guide](http://administrate-prototype.herokuapp.com/getting_started)
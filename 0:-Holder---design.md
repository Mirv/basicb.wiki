nullpattern for guest user - http://aspiringwebdev.com/supporting-guest-users-in-a-rails-app/
* https://robots.thoughtbot.com/if-you-gaze-into-nil-nil-gazes-also-into-you

---
rails model enums - https://naturaily.com/blog/ruby-on-rails-enum
---

Jquery management system for models - lightweight & MIT licsense
---

Class variables versus pushing class instance variables into the eigen class

---
Scopes - pundit should only have individual/role type permissions for their scopes.  To further elaborate, areas of responsibility for pundit should not include things like is it published or a draft as that's business logic.

Engines

/lib/cocoon.rb

``` module Cocoon
  class Engine < ::Rails::Engine
    # TODO - remove?
    config.autoload_paths += %W(#{config.root}/lib/)
    puts ActiveSupport::Dependencies.autoload_paths
    # puts "---#{Cocoon::Engine}" #works
    puts "---#{Cocoon::AddLinkToAssociation}"
    ####
```

working lib/cocoon.rb 
```
require 'cocoon/view_helpers'

module Cocoon
  class Engine < ::Rails::Engine
    # # TODO - remove?
    # puts ActiveSupport::Dependencies.autoload_paths
    # puts "self.root - #{self.root}"
    # # puts "---#{Cocoon::Engine}" #works
    # puts "---#{Cocoon::AddLinkToAssociation}"
    # puts "Load -- #{$LOAD_PATH.include?(/lib/)}"
    # ####
    config.autoload_paths += %W(#{config.root}/lib/cocoon/)

    config.before_initialize do
          puts ActiveSupport::Dependencies.autoload_paths
      if config.action_view.javascript_expansions
        config.action_view.javascript_expansions[:cocoon] = %w(cocoon)
      end
    end

    
    # configure our plugin on boot
    initializer "cocoon.initialize" do |app|
      ActiveSupport.on_load :action_view do
        ActionView::Base.send :include, Cocoon::ViewHelpers
        # TODO - #  ActionView::Base.send :include, Cocoon::AddLinkToAssociation
        # ActionView::Base.send :include, Cocoon::AddLinkToAssociation
        ActionView::Base.send :include, AddLinkToAssociation
      end
    end

  end
end

```

Spec helper

> require "cocoon/add_link_to_association.rb"

### Overview

Search engine robots, facebook, twitter, and users rely on tags within the `<head>` tag — they mostly look like this: `<meta x="y">`.

We define these meta tag values on every request by using a generic `ApplicationController#set_meta_tags` method, along with service-specific overrides.

Developers can set controller and/or action-specific defaults by creating a method called `controller_meta_tags` for controller-specific or `<action>_meta_tags` for action-specific in subclasses of `ApplicationController`. These methods should call the service-specific `set_meta_tags` methods defined in `ApplicationController`. If both methods are defined for a particular controller and action combination then the action-specific will override values set in the controller-specific. This design maintains a specificity hierarchy of application -> controller -> action with inheritance of meta tags.

**One important caveat is the following line in `ApplicationController`:**

    before_render -> { send_if_method_exists('controller_meta_tags') and send_if_method_exists("#{action_name}_meta_tags") }

This is where a lot of the magic happens. The method `before_render` is not a default filter (as of Rails 4) but can be found [here](https://github.com/nilesh/before_render). This filter runs after all the `before_filter` methods and the action but before the rendering of the view happens. The benefit of this design is that the meta tags will have access to all variables in the context so even values set in the action may be used in the meta tags.

### Example

In `BillController`

    def controller_meta_tags
      set_meta_tags({
        :title => "Bills"
      })
    end

    def show_meta_tags
      set_meta_tags({
        :description => "#{@bill.title_full_common}",
        :title => "#{@bill.title_common} (#{@bill.typenumber})"
      })
      set_meta_tags_for_twitter({
        :image => "twitter_image_url.png"
      })
    end

In the above snippet, the `controller_meta_tags` method sets the controller-specific defaults. The `show_meta_tags` method sets the action-specific defaults for the **show** action. The methods that they call: `set_meta_tags` and `set_meta_tags_for_twitter` give granular level control of which meta tags to set for which service. These methods are defined, again, in the parent class `ApplicationController`.
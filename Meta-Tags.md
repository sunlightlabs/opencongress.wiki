Search engine robots, facebook, twitter, and users rely on tags within the `<head>` tag — they mostly look like this: `<meta x="y">`.

We define these meta tag values on every request by using a generic `ApplicationController#set_meta_tags` method, along with service-specific overrides.

Developers can set controller and action-specific defaults by running `ApplicationController#set_meta_tags` or any of the service-specific `set_meta_tags` methods (either in a before filter on within an action itself).
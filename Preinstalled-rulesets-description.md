# Default
This ruleset allows absolutely necessary requests going under the hood, Policeman won't dosable it.
It also contains some compatibility fixes, this will probably be put into a separate ruleset soon.

# Persistent rules added by UI
This ruleset holds rules you can add via popup or [preferences page](chrome://policeman/content/preferences.xul#user-rulesets).

# Temporary rules added by UI
This is like a previous one, but rules you add here are removed on Firefox restart.

# Same site
Allows requests to domain same as the origin domain and to it's subdomains.
All of the following are allowed by this ruleset:
+ from _x.y.z_ to _x.y.z_
+ from _x.y.z_ to _w.x.y.z_ and so on
+ from _www.y.z_ to _y.z_
+ from _www.y.z_ to _x.y.z_ and so on

# Same second-level domain
Allows requests to same second-level domain as the origin domain and to it's subdomains.
All of the following are allowed by this ruleset:
+ from _y.z_ to _a.y.z_
+ from _y.z_ to _b.a.y.z_ and so on
+ from _x.y.z_ to _a.y.z_
+ from _x.y.z_ to _b.a.y.z_ and so on

These can be installed on "Manage rulesets" preferences page.
## Simple domains blacklist
Just a file with newline/space-separated domains. Check out an [example](https://github.com/futpib/policeman-rulesets/blob/master/examples/simple_domains_blacklist.txt). This file will block all requests to any of domains in it.
## Hosts file
Something like a [hosts file](http://en.wikipedia.org/wiki/Hosts_%28file%29) supported by almost any OS ([example](https://github.com/futpib/policeman-rulesets/blob/master/examples/hosts_file.txt) ). This will have the same effect as a domains blacklist (ip addresses are simply ignored).
## Policeman ruleset mini-language
[Description](https://github.com/futpib/policeman/wiki/RuleSet-minilanguage-description) is still to be done.
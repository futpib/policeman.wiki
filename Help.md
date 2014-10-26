You can get help by commenting on [#18](https://github.com/futpib/policeman/issues/18). Please ask stuff, questions and answers will form this help page.
# FAQ
### What "Chrome origin" and "Chrome destination" are?
Chrome is a term for the parts of a web browser's user interface other than the web page it is showing [[mdn](https://developer.mozilla.org/en-US/docs/Glossary/Chrome)].

Request is said to have chrome origin when it is sent from uri with one of firefox's internal schemes (chrome:// resource:// about: and others).
For instance, about:addons has a addons.mozilla.org iframe. Request for that frame will be registered by Policeman as "[Chrome origin] -> addons.mozilla.org".

It is not a bad idea to allow "chrome -> anywhere" and "anywhere -> chrome" unless you are really careful about every single request. [Default ruleset](https://github.com/futpib/policeman/wiki/Preinstalled-rulesets-description#default) already allows some requests from chrome (absolutely necessary ones, like page loadings, and some others for compatibility with other addons).
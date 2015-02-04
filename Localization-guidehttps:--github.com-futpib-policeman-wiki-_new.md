### The simple way (for people unfamiliar with git)
1. Download and extract latest [zipped Policeman sources](https://github.com/futpib/policeman/archive/master.zip)
1. Find out your language code ([here is a language codes table](http://www.lingoes.net/en/translator/langcode.htm))
1. Copy `/src/chrome/locale/en-US/` to `/src/chrome/locale/<Your language code>`
1. Edit and Translate `/src/chrome/locale/<Your language code>/policeman.properties` (it's a plain text file)
   * leave left-hand `key =` parts intact
   * note that special `%1$S` (`%2$S` etc.) parts will be replaced depending on context (it may be a number, domain name or something like that), so when original string contains N of these, your translation must have N of them as well
   * take comments into account (comments start with `#`)
   * the file has to be `utf-8`-encoded (any modern text editor will take care of that for you, I believe `notepad.exe` will not)
1. Rulesets are located at `/src/defaults/rulesets/`, they are pretty straightforward to translate too, just copy an existing localization block and change the language code and strings
1. Send your work to [futpib@gmail.com](mailto:futpib@gmail.com) or comment on [this issue](https://github.com/futpib/policeman/issues/101) (github account required)
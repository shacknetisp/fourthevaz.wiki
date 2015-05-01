**Set: core**<br>

|Name & Parameters|Help|
|----|----|
|`aliases.alias [-set] [-delete] [<args...>]`<br>`aliases.alias`|`Convenience function, defaults to aliases.get.`|
|`aliases.delete <alias>`<br>`aliases.delete`|`Delete an alias.`|
|`aliases.get [<alias>]`<br>`aliases.get`|`Get a list of aliases or the content of a specific alias.`|
|`aliases.set <scope> <alias> <content...>`<br>`aliases.set`|`Set aliases.`|
|`channels.join <channel>`|`Join channel.`|
|`channels.part [<channel>]`|`Part channel.`|
|`echo.absorb <return> <text...>`<br>`echo.absorb`|`Absorb text.`|
|`echo.bold <text...>`<br>`echo.bold`|`Echo bold text.`|
|`echo.color <color> <text...>`<br>`echo.color`|`Echo colored text.`|
|`echo.echo <text...>`<br>`echo.echo`|`Echo text.`|
|`echo.italic <text...>`<br>`echo.italic`|`Echo italic text.`|
|`echo.qecho <text...>`<br>`echo.qecho`|`Echo text with quote.`|
|`echo.reset `<br>`echo.reset`|`Echo the reset code.`|
|`echo.strike <text...>`<br>`echo.strike`|`Echo strikthroughed text.`|
|`echo.underline <text...>`<br>`echo.underline`|`Echo underlined text.`|
|`evazlang.and <a> <b>`<br>`evazlang.and`|`Return if <a> and <b>`|
|`evazlang.if <value> <then> <else>`<br>`evazlang.if`|`If <value> then <then> else <else>.`|
|`evazlang.not <a>`<br>`evazlang.not`|`Return not <a>`|
|`evazlang.or <a> <b>`<br>`evazlang.or`|`Return if <a> or <b>`|
|`evazlang.wc <words...>`<br>`evazlang.wordcount`<br>`evazlang.wc`<br>`evazlang.wordcount`|`Get a count of words.`|
|`help.help <command> [<option>]`<br>`help.help`|`Display help for a command.`|
|`help.modhelp <module>`<br>`help.modhelp`|`Display help for a module.`|
|`info.gitver [-nolink]`<br>`info.gitver`|`Git version.`|
|`info.setuserinfo [<text...>]`<br>`info.setuserinfo`|`Set the reply to CTCP USERINFO.`|
|`info.source `<br>`info.source`|`Get link to source.`|
|`info.version `<br>`info.version`|`Get version info.`|
|`ircusers.authme `|`Force a WHOIS on yourself.`|
|`ircusers.lastactive [-chat] <nick>`<br>`ircusers.lastseen`|`Find when the nick was last active.`|
|`ircusers.names [<channel>]`|`Get NAMES information.`|
|`ircusers.whois <user> [<info>]`|`Get WHOIS information.`|
|`list.aliases `<br>`list.aliases`|`Display all aliases.`|
|`list.commands `<br>`list.commands`|`Display all commands.`|
|`list.list [<modules>]`<br>`list.list`|`Display a command/module list..`|
|`modop.add <modules>`<br>`modop.add`|`Add modules.`|
|`modop.remove <modules>`<br>`modop.remove`|`Remove modules.`|
|`more.clearmore `<br>`more.clearmore`|`Clear next messages.`|
|`more.more `<br>`more.more`|`Get next messages.`|
|`nickserv.nickserv <action...>`|`Interact with NickServ, replace %pass% with the password.`|
|`reloader.reinit `<br>`reloader.reinit`|`Reload all possible files.`|
|`reloader.reload <modules>`<br>`reloader.reload`|`Reload a comma seperated list of modules.`|
|`reloader.reloadall `<br>`reloader.reloadall`|`Reload all possible modules.`|
|`rights.addrights <user> <rights...>`<br>`rights.setrights`<br>`rights.addrights`<br>`rights.setrights`|`Add user rights.`|
|`rights.getrights [-base] [<user>] [<rights>]`<br>`rights.getrights`|`Get user rights.`|
|`rights.getusers <search>`<br>`rights.getusers`|`Get a list of users matching a "regex".`|
|`rights.listrights `<br>`rights.listrights`|`Get a list of all rights.`|
|`rights.removerights <user> <rights...>`<br>`rights.delrights`<br>`rights.removerights`<br>`rights.delrights`|`Delete user rights.`|

**Set: default**<br>

|Name & Parameters|Help|
|----|----|
|`bf.bf [-input] <code/input...>`<br>`bf.bf`|`Execute Brainf**k.`|
|`calc.calc [-{truth/int}] <expr...>`<br>`calc.calc`|`Calculate an expression (Python Syntax).`|
|`calc.dice [<form>]`<br>`calc.dice`|`Roll dice.`|
|`calc.eq <a> <b>`<br>`calc.eq`|`Return if <a> == <b>.`|
|`calc.gt <a> <b>`<br>`calc.gt`|`Return if <a> > <b>.`|
|`calc.lt <a> <b>`<br>`calc.lt`|`Return if <a> < <b>.`|
|`chatbot.c <text...>`<br>`chatbot.talk`<br>`chatbot.chatbot`<br>`chatbot.c`<br>`chatbot.talk`<br>`chatbot.chatbot`|`Talk to the bot`|
|`conversions.convert <amount> <from> <to>`<br>`conversions.convert`|`Convert units.`|
|`conversions.money <amount> <from> <to>`<br>`conversions.money`|`Convert currency.`|
|`define.d <words...>`<br>`define.define`<br>`define.d`<br>`define.define`|`Get a dictionary definition from http://www.onelook.com and http://www.ibiblio.org/`|
|`define.ud <words...>`<br>`define.urbandictionary`<br>`define.ud`<br>`define.urbandictionary`|`Get a dictionary definitionfrom http://urbandictionary.com`|
|`faq.add <faq...>`<br>`faq.add`|`Add a faq to the database.`|
|`faq.faq [-add] [-remove] [-force] [<faq...>]`<br>`faq.faq`|`Get a single faq.`|
|`faq.faqtopics `<br>`faq.faqtopics`|`View faq topics.`|
|`faq.remove [-force] [<faq...>]`<br>`faq.remove`|`Remove a faq.`|
|`fortune.fortune `<br>`fortune.fortune`|`Use the fortune program.`|
|`geoip.geoip <ip> [<lookup>]`<br>`geoip.geoip`|`Get IP Information.`|
|`google.g [-{num,n}=<number>] <page...>`<br>`google.google`<br>`google.g`<br>`google.google`|`Get Google results.`|
|`jokes.add <joke...>`<br>`jokes.add`|`Add a joke to the database.`|
|`jokes.joke [-target=<name>] [-target=<name>] [-add] [-remove] [-force] [<joke...>]`<br>`jokes.jokes`<br>`jokes.joke`<br>`jokes.jokes`|`Get a random joke.`|
|`jokes.joketopics `<br>`jokes.joketopics`|`View joke topics.`|
|`jokes.remove [-force] [<joke...>]`<br>`jokes.remove`|`Remove a joke.`|
|`linkparser.title [<url>]`<br>`linkparser.title`|`Get the title of a URL.`|
|`messaging.tell <nick> <message...>`|`Give <nick> <message> when <nick> is online.`|
|`moderator.ban <nick>`|`Ban a nick from the channel.`|
|`moderator.enablemoderator <enable?> [<channel>]`|`Enable moderator in a channel.`|
|`moderator.kick <nick> [<msg>]`|`Kick a nick from the channel.`|
|`quotes.add <quote...>`<br>`quotes.add`|`Add a quote to the database.`|
|`quotes.quote [-add] [-remove] [-force] [<quote...>]`<br>`quotes.quotes`<br>`quotes.quote`<br>`quotes.quotes`|`Get a random quote.`|
|`quotes.quotetopics `<br>`quotes.quotetopics`|`View quote topics.`|
|`quotes.remove [-force] [<quote...>]`<br>`quotes.remove`|`Remove a quote.`|
|`redflare.enableredflare <enable?> [<channel>]`<br>`redflare.enableredflare`|`Enable redflare in a channel.`|
|`redflare.redflare <url> [-stats] [-lastseen] [-noservers] [-servers] [-{playerstats/serverstats}] [<search...>]`<br>`redflare.redflare`|`Search players on a RedFlare.`|
|`redflare.redflares [-add] [-remove] <url...>`<br>`redflare.redflares`|`Manage redflares to get statistics from.`|
|`sayings.add <saying...>`<br>`sayings.add`|`Add a saying to the database.`|
|`sayings.remove [-force] [<saying...>]`<br>`sayings.remove`|`Remove a saying.`|
|`sayings.sayings [-add] [-remove] [-force] [<saying...>]`<br>`sayings.saying`<br>`sayings.sayings`<br>`sayings.saying`|`Get a random saying.`|
|`sayings.sayingtopics `<br>`sayings.sayingtopics`|`View saying topics.`|
|`suggest.setsuggestkey [<key>]`<br>`suggest.setsuggestkey`|`Set the API Key for suggest.`|
|`suggest.suggest [-results=<number>] <things you like...>`<br>`suggest.suggest`|`A command to get recommendations from tastekid.com`|
|`time.findzone [<search>]`<br>`time.findzone`|`Get a list of timezones.`|
|`time.gettime <zone/ip> [<utc>]`<br>`time.time`<br>`time.gettime`<br>`time.time`|`Get time.`|
|`tips.add <tip...>`<br>`tips.add`|`Add a tip to the database.`|
|`tips.remove [-force] [<tip...>]`<br>`tips.remove`|`Remove a tip.`|
|`tips.tip [-add] [-remove] [-force] [<tip...>]`<br>`tips.tips`<br>`tips.tip`<br>`tips.tips`|`Get a random tip.`|
|`tips.tiptopics `<br>`tips.tiptopics`|`View tip topics.`|
|`translate.translate [-from=<language>] [-to=<language>] <words...>`<br>`translate.translate`|`Get translations.`|
|`urlshortener.short <url> [<ending>]`<br>`urlshortener.vgd`<br>`urlshortener.shorten`<br>`urlshortener.urlshorten`<br>`urlshortener.short`<br>`urlshortener.vgd`<br>`urlshortener.shorten`<br>`urlshortener.urlshorten`|`Shorten a URL.`|
|`weather.weather [-imp] <location/IP...>`<br>`weather.weather`|`Get weather results.`|
|`wikipedia.wikipedia <page...>`<br>`wikipedia.w`<br>`wikipedia.wiki`<br>`wikipedia.wikipedia`<br>`wikipedia.w`<br>`wikipedia.wiki`|`Get a definition from http://en.wikipedia.org/`|

**Set: redeclipse**<br>

|Name & Parameters|Help|
|----|----|
|`redeclipse.addreserver <nick> <address>`|`Add a nick to the servers list.`|
|`redeclipse.listreservers `|`Show server list.`|
|`redeclipse.removereserver <nick>`|`Removes a nick from the servers list.`|
|`reusage.reusage [-find] <name...>`|`Read the latest Red Eclipse usage.cfg`|
|`revers.revers `|`Get RE version distribution`|


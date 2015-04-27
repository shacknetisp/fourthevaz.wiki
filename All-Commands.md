**Set: core**<br>

|Name & Parameters|Help|
|----|----|
|`aliases.alias [-set] [-delete] [<args...>]`|`Convenience function, defaults to aliases.get.`|
|`aliases.delete <alias>`|`Delete an alias.`|
|`aliases.get [<alias>]`|`Get a list of aliases or the content of a specific alias.`|
|`aliases.set <scope> <alias> <content...>`|`Set aliases.`|
|`channels.join <channel>`|`Join channel.`|
|`channels.part [<channel>]`|`Part channel.`|
|`echo.absorb <return> <text...>`|`Absorb text.`|
|`echo.bold <text...>`|`Echo bold text.`|
|`echo.color <color> <text...>`|`Echo colored text.`|
|`echo.echo <text...>`|`Echo text.`|
|`echo.italic <text...>`|`Echo italic text.`|
|`echo.qecho <text...>`|`Echo text with quote.`|
|`echo.reset `|`Echo the reset code.`|
|`echo.strike <text...>`|`Echo strikthroughed text.`|
|`echo.underline <text...>`|`Echo underlined text.`|
|`evazlang.and <a> <b>`|`Return if <a> and <b>`|
|`evazlang.if <value> <then> <else>`|`If <value> then <then> else <else>.`|
|`evazlang.not <a>`|`Return not <a>`|
|`evazlang.or <a> <b>`|`Return if <a> or <b>`|
|`evazlang.wordcount <words...>`<br>`evazlang.wordcount`|`Get a count of words.`|
|`help.help <command> [<option>]`|`Display help for a command.`|
|`help.modhelp <module>`|`Display help for a module.`|
|`info.gitver [-nolink]`|`Git version.`|
|`info.setuserinfo [<text...>]`|`Set the reply to CTCP USERINFO.`|
|`info.source `|`Get link to source.`|
|`info.version `|`Get version info.`|
|`ircusers.authme `|`Force a WHOIS on yourself.`|
|`ircusers.lastactive [-chat] <nick>`<br>`ircusers.lastactive`|`Find when the nick was last active.`|
|`ircusers.names [<channel>]`|`Get NAMES information.`|
|`ircusers.whois <user> [<info>]`|`Get WHOIS information.`|
|`list.aliases `|`Display all aliases.`|
|`list.commands `|`Display all commands.`|
|`list.list [<modules>]`|`Display a command/module list..`|
|`modop.add <modules>`|`Add modules.`|
|`modop.remove <modules>`|`Remove modules.`|
|`more.clearmore `|`Clear next messages.`|
|`more.more `|`Get next messages.`|
|`nickserv.nickserv <action...>`|`Interact with NickServ, replace %pass% with the password.`|
|`reloader.reinit `|`Reload all possible files.`|
|`reloader.reload <modules>`|`Reload a comma seperated list of modules.`|
|`reloader.reloadall `|`Reload all possible modules.`|
|`rights.addrights <user> <rights...>`<br>`rights.addrights`|`Add user rights.`|
|`rights.delrights <user> <rights...>`<br>`rights.delrights`|`Delete user rights.`|
|`rights.getrights [-base] [<user>] [<rights>]`|`Get user rights.`|
|`rights.getusers <search>`|`Get a list of users matching a "regex".`|
|`rights.listrights `|`Get a list of all rights.`|

**Set: default**<br>

|Name & Parameters|Help|
|----|----|
|`bf.bf [-input] <code/input...>`|`Execute Brainf**k.`|
|`calc.calc [-{truth/int}] <expr...>`|`Calculate an expression (Python Syntax).`|
|`calc.dice [<form>]`|`Roll dice.`|
|`calc.eq <a> <b>`|`Return if <a> == <b>.`|
|`calc.gt <a> <b>`|`Return if <a> > <b>.`|
|`calc.lt <a> <b>`|`Return if <a> < <b>.`|
|`chatbot.chatbot <text...>`<br>`chatbot.chatbot`<br>`chatbot.chatbot`|`Talk to the bot`|
|`conversions.convert <amount> <from> <to>`|`Convert units.`|
|`conversions.money <amount> <from> <to>`|`Convert currency.`|
|`define.define <words...>`<br>`define.define`|`Get a dictionary definition from http://www.onelook.com and http://www.ibiblio.org/`|
|`define.urbandictionary <words...>`<br>`define.urbandictionary`|`Get a dictionary definitionfrom http://urbandictionary.com`|
|`faq.add <faq...>`|`Add a faq to the database.`|
|`faq.faq [-add] [-remove] [-force] [<faq...>]`|`Get a single faq.`|
|`faq.faqtopics `|`View faq topics.`|
|`faq.remove [-force] [<faq...>]`|`Remove a faq.`|
|`fortune.fortune `|`Use the fortune program.`|
|`geoip.geoip <ip> [<lookup>]`|`Get IP Information.`|
|`google.google [-{num,n}=<number>] <page...>`<br>`google.google`|`Get Google results.`|
|`jokes.add <joke...>`|`Add a joke to the database.`|
|`jokes.joke [-target=<name>] [-target=<name>] [-add] [-remove] [-force] [<joke...>]`<br>`jokes.joke`|`Get a random joke.`|
|`jokes.joketopics `|`View joke topics.`|
|`jokes.remove [-force] [<joke...>]`|`Remove a joke.`|
|`linkparser.title [<url>]`|`Get the title of a URL.`|
|`messaging.tell <nick> <message...>`|`Give <nick> <message> when <nick> is online.`|
|`moderator.ban <nick>`|`Ban a nick from the channel.`|
|`moderator.enablemoderator <enable?> [<channel>]`|`Enable moderator in a channel.`|
|`moderator.kick <nick> [<msg>]`|`Kick a nick from the channel.`|
|`quotes.add <quote...>`|`Add a quote to the database.`|
|`quotes.quote [-add] [-remove] [-force] [<quote...>]`<br>`quotes.quote`|`Get a random quote.`|
|`quotes.quotetopics `|`View quote topics.`|
|`quotes.remove [-force] [<quote...>]`|`Remove a quote.`|
|`redflare.enableredflare <enable?> [<channel>]`|`Enable redflare in a channel.`|
|`redflare.redflare <url> [-stats] [-lastseen] [-noservers] [-servers] [-{playerstats/serverstats}] [<search...>]`|`Search players on a RedFlare.`|
|`redflare.redflares [-add] [-remove] <url...>`|`Manage redflares to get statistics from.`|
|`sayings.add <saying...>`|`Add a saying to the database.`|
|`sayings.remove [-force] [<saying...>]`|`Remove a saying.`|
|`sayings.saying [-add] [-remove] [-force] [<saying...>]`<br>`sayings.saying`|`Get a random saying.`|
|`sayings.sayingtopics `|`View saying topics.`|
|`suggest.setsuggestkey [<key>]`|`Set the API Key for suggest.`|
|`suggest.suggest [-results=<number>] <things you like...>`|`A command to get recommendations from tastekid.com`|
|`time.findzone [<search>]`|`Get a list of timezones.`|
|`time.gettime <zone/ip> [<utc>]`<br>`time.gettime`|`Get time.`|
|`tips.add <tip...>`|`Add a tip to the database.`|
|`tips.remove [-force] [<tip...>]`|`Remove a tip.`|
|`tips.tip [-add] [-remove] [-force] [<tip...>]`<br>`tips.tip`|`Get a random tip.`|
|`tips.tiptopics `|`View tip topics.`|
|`translate.translate [-from=<language>] [-to=<language>] <words...>`|`Get translations.`|
|`urlshortener.urlshorten <url> [<ending>]`<br>`urlshortener.urlshorten`<br>`urlshortener.urlshorten`<br>`urlshortener.urlshorten`|`Shorten a URL.`|
|`weather.weather [-imp] <location/IP...>`|`Get weather results.`|
|`wikipedia.wikipedia <page...>`<br>`wikipedia.wikipedia`<br>`wikipedia.wikipedia`|`Get a definition from http://en.wikipedia.org/`|

**Set: redeclipse**<br>

|Name & Parameters|Help|
|----|----|
|`redeclipse.addreserver <nick> <address>`|`Add a nick to the servers list.`|
|`redeclipse.listreservers `|`Show server list.`|
|`redeclipse.removereserver <nick>`|`Removes a nick from the servers list.`|
|`reusage.reusage [-find] <name...>`|`Read the latest Red Eclipse usage.cfg`|
|`revers.revers `|`Get RE version distribution`|


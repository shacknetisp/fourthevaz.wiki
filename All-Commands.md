**Set: core**<br>

|Name|Help|
|----|----|
|*aliases.*`alias [-set] [-delete] [<args...>]`|`Convenience function, defaults to aliases.get.`|
|*aliases.*`delete <alias>`|`Delete an alias.`|
|*aliases.*`get [<alias>]`|`Get a list of aliases or the content of a specific alias.`|
|*aliases.*`set <scope> <alias> <content...>`|`Set aliases.`|
|*channels.*`join <channel>`|`Join channel.`|
|*channels.*`part [<channel>]`|`Part channel.`|
|*echo.*`absorb <return> <text...>`|`Absorb text.`|
|*echo.*`bold <text...>`|`Echo bold text.`|
|*echo.*`color <color> <text...>`|`Echo colored text.`|
|*echo.*`echo <text...>`|`Echo text.`|
|*echo.*`italic <text...>`|`Echo italic text.`|
|*echo.*`qecho <text...>`|`Echo text with quote.`|
|*echo.*`reset `|`Echo the reset code.`|
|*echo.*`strike <text...>`|`Echo strikthroughed text.`|
|*echo.*`underline <text...>`|`Echo underlined text.`|
|*evazlang.*`and <a> <b>`|`Return if <a> and <b>`|
|*evazlang.*`if <value> <then> <else>`|`If <value> then <then> else <else>.`|
|*evazlang.*`not <a>`|`Return not <a>`|
|*evazlang.*`or <a> <b>`|`Return if <a> or <b>`|
|*evazlang.*`wc <words...>`<br>*evazlang.*`wordcount <words...>`|`Get a count of words.`|
|`give`|`echo $#: <*$*>`|
|*help.*`help <command> [<option>]`|`Display help for a command.`|
|*help.*`modhelp <module>`|`Display help for a module.`|
|*info.*`gitver [-nolink]`|`Git version.`|
|*info.*`setuserinfo [<text...>]`|`Set the reply to CTCP USERINFO.`|
|*info.*`source `|`Get link to source.`|
|*info.*`version `|`Get version info.`|
|*ircusers.*`authme `|`Force a WHOIS on yourself.`|
|*ircusers.*`lastseen [-chat] <nick>`<br>*ircusers.*`lastactive [-chat] <nick>`|`Find when the nick was last active.`|
|*ircusers.*`names [<channel>]`|`Get NAMES information.`|
|*ircusers.*`whois <user> [<info>]`|`Get WHOIS information.`|
|*list.*`aliases `|`Display all aliases.`|
|*list.*`commands `|`Display all commands.`|
|*list.*`list [<modules>]`|`Display a command/module list..`|
|*modop.*`add <modules>`|`Add modules.`|
|*modop.*`remove <modules>`|`Remove modules.`|
|*more.*`clearmore `|`Clear next messages.`|
|*more.*`more `|`Get next messages.`|
|`nand`|`not <and $# $#>`|
|*nickserv.*`nickserv <action...>`|`Interact with NickServ, replace %pass% with the password.`|
|`nor`|`not <or $# $#>`|
|*reloader.*`reinit `|`Reload all possible files.`|
|*reloader.*`reload <modules>`|`Reload a comma seperated list of modules.`|
|*reloader.*`reloadall `|`Reload all possible modules.`|
|*rights.*`getrights [-base] [<user>] [<rights>]`|`Get user rights.`|
|*rights.*`getusers <search>`|`Get a list of users matching a "regex".`|
|*rights.*`listrights `|`Get a list of all rights.`|
|*rights.*`removerights <user> <rights...>`<br>*rights.*`delrights <user> <rights...>`|`Delete user rights.`|
|*rights.*`setrights <user> <rights...>`<br>*rights.*`addrights <user> <rights...>`|`Add user rights.`|
|`whoami`|`if ${caller_external} "echo You are not calling from IRC." "whois ${caller_nick}"`|
|`xor`|`not <eq <not $#> <not $#>>`|
**Set: default**<br>

|Name|Help|
|----|----|
|*bf.*`bf [-input] <code/input...>`|`Execute Brainf**k.`|
|*calc.*`calc [-{truth/int}] <expr...>`|`Calculate an expression (Python Syntax).`|
|*calc.*`dice [<form>]`|`Roll dice.`|
|*calc.*`eq <a> <b>`|`Return if <a> == <b>.`|
|*calc.*`gt <a> <b>`|`Return if <a> > <b>.`|
|*calc.*`lt <a> <b>`|`Return if <a> < <b>.`|
|*chatbot.*`c [-fix] [-count] <args...>`<br>*chatbot.*`talk [-fix] [-count] <args...>`<br>*chatbot.*`chatbot [-fix] [-count] <args...>`|`Talk to the bot.`|
|*conversions.*`convert <amount> <from> <to>`|`Convert units.`|
|*conversions.*`money <amount> <from> <to>`|`Convert currency.`|
|*define.*`d <words...>`<br>*define.*`define <words...>`|`Get a dictionary definition from http://www.onelook.com and http://www.ibiblio.org/`|
|*define.*`ud <words...>`<br>*define.*`urbandictionary <words...>`|`Get a dictionary definitionfrom http://urbandictionary.com`|
|*faq.*`add <faq...>`|`Add a faq to the database.`|
|*faq.*`faq [-add] [-remove] [-force] [<faq...>]`|`Get a single faq.`|
|*faq.*`faqtopics `|`View faq topics.`|
|*faq.*`remove [-force] [<faq...>]`|`Remove a faq.`|
|`flipcoin`|`if <calc -truth randrange(0, 2)> "echo <*if <eq <if <gt <wc $*> 0> 'echo $*' 'echo 0'> 1> 'echo True' 'echo Heads'>" "echo <*if <eq <if <gt <wc $*> 0> 'echo $*' 'echo 0'> 1> 'echo False' 'echo Tails'>"`|
|*fortune.*`fortune `|`Use the fortune program.`|
|*geoip.*`geoip <ip> [<lookup>]`|`Get IP Information.`|
|`geoipnick`|`geoip <whois $# host> $*`|
|*google.*`google [-{num,n}=<number>] <page...>`<br>*google.*`g [-{num,n}=<number>] <page...>`|`Get Google results.`|
|*jokes.*`add <joke...>`|`Add a joke to the database.`|
|*jokes.*`joke [-target=<name>] [-target=<name>] [-add] [-remove] [-force] [<joke...>]`<br>*jokes.*`jokes [-target=<name>] [-target=<name>] [-add] [-remove] [-force] [<joke...>]`|`Get a random joke.`|
|*jokes.*`joketopics `|`View joke topics.`|
|*jokes.*`remove [-force] [<joke...>]`|`Remove a joke.`|
|`kickban`|`absorb "Attempted to kickban $1" <kick $1 $*><ban $1>`|
|*linkparser.*`title [<url>]`|`Get the title of a URL.`|
|*messaging.*`tell <nick> <message...>`|`Give <nick> <message> when <nick> is online.`|
|*moderator.*`ban <nick>`|`Ban a nick from the channel.`|
|*moderator.*`enablemoderator <enable?> [<channel>]`|`Enable moderator in a channel.`|
|*moderator.*`kick <nick> [<msg>]`|`Kick a nick from the channel.`|
|*quotes.*`add <quote...>`|`Add a quote to the database.`|
|*quotes.*`quote [-add] [-remove] [-force] [<quote...>]`<br>*quotes.*`quotes [-add] [-remove] [-force] [<quote...>]`|`Get a random quote.`|
|*quotes.*`quotetopics `|`View quote topics.`|
|*quotes.*`remove [-force] [<quote...>]`|`Remove a quote.`|
|`randint`|`calc randrange($1, $2)~~0~~100`|
|`random`|`calc uniform($1, $2)~~0~~100`|
|*redflare.*`enableredflare <enable?> [<channel>]`|`Enable redflare in a channel.`|
|*redflare.*`redflare <url> [-stats] [-lastseen] [-noservers] [-servers] [-{playerstats/serverstats}] [<search...>]`|`Search players on a RedFlare.`|
|*redflare.*`redflares [-add] [-remove] <url...>`|`Manage redflares to get statistics from.`|
|*sayings.*`add <saying...>`|`Add a saying to the database.`|
|*sayings.*`remove [-force] [<saying...>]`|`Remove a saying.`|
|*sayings.*`sayings [-add] [-remove] [-force] [<saying...>]`<br>*sayings.*`saying [-add] [-remove] [-force] [<saying...>]`|`Get a random saying.`|
|*sayings.*`sayingtopics `|`View saying topics.`|
|*suggest.*`setsuggestkey [<key>]`|`Set the API Key for suggest.`|
|*suggest.*`suggest [-results=<number>] <things you like...>`|`A command to get recommendations from tastekid.com`|
|*time.*`findzone [<search>]`|`Get a list of timezones.`|
|*time.*`gettime <zone/ip> [<utc>]`<br>*time.*`time <zone/ip> [<utc>]`|`Get time.`|
|*tips.*`add <tip...>`|`Add a tip to the database.`|
|*tips.*`remove [-force] [<tip...>]`|`Remove a tip.`|
|*tips.*`tip [-add] [-remove] [-force] [<tip...>]`<br>*tips.*`tips [-add] [-remove] [-force] [<tip...>]`|`Get a random tip.`|
|*tips.*`tiptopics `|`View tip topics.`|
|*translate.*`translate [-from=<language>] [-to=<language>] <words...>`|`Get translations.`|
|*urlshortener.*`urlshorten <url> [<ending>]`<br>*urlshortener.*`short <url> [<ending>]`<br>*urlshortener.*`vgd <url> [<ending>]`<br>*urlshortener.*`shorten <url> [<ending>]`|`Shorten a URL.`|
|*weather.*`weather [-imp] <location/IP...>`|`Get weather results.`|
|*wikipedia.*`wiki <page...>`<br>*wikipedia.*`w <page...>`<br>*wikipedia.*`wikipedia <page...>`|`Get a definition from http://en.wikipedia.org/`|
**Set: redeclipse**<br>

|Name|Help|
|----|----|
|*redeclipse.*`addreserver <nick> <address>`|`Add a nick to the servers list.`|
|*redeclipse.*`listreservers `|`Show server list.`|
|*redeclipse.*`removereserver <nick>`|`Removes a nick from the servers list.`|
|*reusage.*`reusage [-find] <name...>`|`Read the latest Red Eclipse usage.cfg`|
|*revers.*`revers `|`Get RE version distribution`|

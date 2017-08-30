There are at least two methods for identifying TeleIRC to NickServ.

## SASL PLAIN

***RECOMMENDED***

*TODO*

## NICKSERV IDENTIFY

Have `config.ircPerformCmds` be the following:

```
config.ircPerformCmds = ['NICKSERV identify username password'];
```

Alternatively to execute two commands on connect:

```
config.ircPerformCmds = ['NICKSERV identify USERNAME PASSWORD', 'NICKSERV regain BOTNICK'];
```

Notes:

* `NICKSERV` is generally an server side alias configured in IRC server config file and it checks that NickServ is actual IRC service instead of being random user who has managed to take the nick due to server misconfiguration.
* `REGAIN` is Atheme IRC Services command for disconnecting the user using the target nick and changing your nick into it.
Nubot is a Slack bot written in C#

The architecture is very simple and straight forward. The bot is implemented as a Windows Service that hosts all the bot functionality. The bot will be broken up into multiple modules, each running in a separate thread in order to reduce any impact on the rest of the bot from long running tasks.

The core module will connect to Slack and listen for messages that have been sent by the real time messaging API. It will implement the core bot commands like joining and leaving channels and also handle sending messages from other modules to Slack as well as notify other modules when a message is received from Slack.

The integration module will allow third-party services to integrate with Nubot over HTTP. Proposed integrations would include Pivotal Tracker, Bitbucket, and Github. This would be implemented using ASP.NET Web API 2 or Nancy and would be self-hosted by the Windows service using OWIN.

In order to eliminate coupling between the different modules, an in-process message queue will be used for communication. This message queue will not be durable and any messages will go away when the bot restarts. Right now I have either Mediatr or MBus in mind for this role, most likely Mediatr since it handles both pub/sub and request/response. All event, command, and query handlers will be asynchronous and use the TPL in order to keep from blocking the rest of the bot.

An IoC container will be used throughout the bot to handle constructing objects and their dependencies, as well as to manage object life cycles. Each module will create its own StructureMap registry for setting up StructureMap for itself.

A single shared database will be used by all modules. Each module will create its own schema and use that to organize its tables, database changes will be handled through the use of migrations. FluentMigrator will be used for migrations, each module will tag its migrations with its name in order to make it possible to migrate the database for a single module. 

Command line builds will be handled with either PSake or FAKE. 




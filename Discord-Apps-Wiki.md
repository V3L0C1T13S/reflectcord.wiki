This is a list of Discord API wrappers, clients, and other apps being used to test Reflectcord. Overall, this wiki contains larger pieces of code, preferably with test suites available.

Smaller apps such as a ping pong bot probably don't need to be included, unless they don't work, in which case they definitely should. Rule of thumb: If it doesn't work it should be included here.

Apps are rated with 4 ratings:

Works, OK, Runs, and Broken

| App | Status | Notes |
| --- | --- | --- |
| Abaddon | Runs | Maintains connection but fails to decode most dispatch events with a JSON out of range error |
| GTKCord4 | Broken | Crashes on gateway connect |
| Official Discord Client | OK | Account and server management can be "iffy" |
| Discord.js | Works | Most major features work as of commit 31eebdeea8b07da77976e05044fd8cd46d735d33Z |
| esmBot | OK | Sends an error every time you send a message, but you can safely suppress it without consequences. |
| Hummus (Discord 2016) | OK | Using unsupported locales locks up the client, replies show up as blank, and embeds work only half the time. |
| Discord.py | Broken | Crashes when trying to send API requests - See https://github.com/expressjs/express/issues/3490 |
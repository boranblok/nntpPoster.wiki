# Configuration
To configure the application make a copy of the `readme.txt` in the `userconf` folder and name this `10-MyConfiguration.ini`

This file comes preconfigured with most values set to a sensible default, but some settings will have to be changed in order to be able to use the application.

# Settings
## NewsHost Section
This section contains all info about the newshost provider where you want to post to. **be aware not all newhost providers allow uploads, be sure this is possible before buying access**.

### Address
This is the address where you want to upload to, an example is `reader.usenetbucket.com`

### Port
The port of your newshost you want to upload to usually 80 or 119 for non ssl and 443 or 563 for SSL

### Username
Your username of the newshost provider

### Password
Your password of the newshost provider

### UseSSL
Wether or not to use SSL. Only enable this on actual SSL ports. Using SSL over port 80 or 119 will not work.

### MaxConnectionCount
How many simultaneous connections to keep open to usenet. Do not set this too high because then the active connections will run out of things to upload and timeout causing a new connection to be opened on a subsequent request.

If you see warnings like this in your log lower this number:

    WARN  nntpPoster.PostingThread - Posting thread is starved, reduce threads to make more optimal use of resources.
    DEBUG nntpPoster.PostingThread - Disposing client because of empty queue.

## Indexer Section
This section contains all the information required to notify the indexer of a new upload and verify wether or not an upload succeeded.

### ApiKey
A shortcut that allows you to specify your api key in one place, use ${ApiKey} elsewhere in your configuration settings and it will be replaced by the value you configure here.

### ObfuscatedNotificationUrl
API url that is used to notify the indexer of an obfuscated release.

The following tokens will be replaced by specific values:

{0} by the obfuscated name of the file/folder  
{1} by the original name of the file/folder  
${ApiKey} by the value specified in the ApiKey setting (see above)

### SearchUrl
API url that is used to search the indexer.

The following tokens will be replaced by specific values:

{0} by the search query (the original name of the file/folder)  
{1} by the age + 1 of the post in days (to limit to recent results only)  
${ApiKey} by the value specified in the ApiKey setting (see above)
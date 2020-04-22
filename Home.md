Welcome to the swab wiki!

THIS IS ACTUALLY A TODO PAGE (for now)

- When music is queued, alert the user that it has been queued
- When music is being played from the queue, let the user know the song being played
- When the bot informs people of the song playing, delete the old messages saying so


Errors
- when searching for certain songs on youtube, such as: `gorgeous bully happening`, the youtube downloader will not work correctly. You can find the base url in the xml encoded file @ <BaseUrl>. When supplying a link to the actual song, it works. I don't know why.
- when serach for certain songs on youtube through url, such as: `https://www.youtube.com/watch?v=_0dt5fkn8NY`, it will return a completely different video. Something to note: the regex fails on the url for some reason. I don't know why.
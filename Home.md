This is the repository of the wordpress reclaim social media plugin. The plugin architecture is from Remigi Illi, some of the code is based on Felix Schwenzel’s [proxy scripts](https://github.com/diplix/reclaim-proxy-scripts). The plugin is pretty raw, but functional for Facebook, Google+, Twitter and Youtube. New Services can be added by modules (mods).

* A roadmap and raw overview of present and future features will be added here: [Roadmap](wiki/Roadmap).
* Here is some help with the settings: [Get API Keys and Usernames](wiki/Get-API-Keys-and-Usernames)
* Here is a demo site: http://root.wirres.net/reclaim/

***

The main idea of _Reclaim Social Media_ is to grab all data that you enter to social networks or platforms, which is of course your own, and save it decentralized on your own server. If you have — for example — a Flickr account, it’s quite nice to use Flickr. But as soon as you think about leaving that platform and deleting your account, you’re going to loose all your data stored on Flickr. Even [Google Takeout](https://www.google.com/settings/takeout) is not an optimal solution, since you’re only getting your raw data and still have to think about how to get it back online.

Reclaim would help you circumvent this trouble. It’s allways saving your data to your own server. As soon as you put a picture on Flickr, it’s attempting to make a copy of the image and as much of the metadata as possible and save it to a database. As database we chose WordPress. So, in this example, the Flickr upload would live on Flickr, but also on your own WordPress.

The idea is to copy your own data to your own server. It should work with any future service that offers an API. Reclaim classes (that have in part still to be written) use the services’ API to gather the data and save it to Wordpress. As of now that works for Twitter, Google+, Youtube and Facebook. A couple of services and plattforms were used in an earlier version of Reclaim, through the use of proxy-scripts.

***

* [List of helpful projects or articles](wiki/helpful-projects-or-articles)
## status quo
right now (as of december 2013), the only services from which data is reclaimed, are twitter, google+ and youtube. the [youtube class](https://github.com/espresto/reclaim-social-media/blob/master/mods/youtube.class.php) actually only gets a users uploaded youtube clips and creates a post for each upload containing the title, the link to the original and the embed code (currently saved in the excerpt). to display the excerpt in most themes, a plugin is needed that shows the excerpt. [auto excerpt everywhere](http://wordpress.org/plugins/auto-excerpt-everywhere/) does a pretty good job.

the [google+ class](https://github.com/espresto/reclaim-social-media/blob/master/mods/google_plus.class.php) is a little more complex, it also reconstructs the original google+ posting and saves it in the excerpt. here is wht that looks like: http://root.wirres.net/reclaim/?cat=3

the [twitter class](https://github.com/espresto/reclaim-social-media/blob/master/mods/twitter.class.php) also constructs a tweet (in the post content) that is similar to the official twitter embed code. the difference to the official twitter embed code: 
* hash tags are linked
* mentions are linked
* links are stripped of the t.co-shortener and display the link as in a tweet
* tweets will still be prettyfied, if the twitter widget javascript (platform.twitter.com/widgets.js) is present

in addition, the twitter class also grabs attachments if they are present. if an image is embeded the twitter class tries to save it as "featured image". for examples check out http://root.wirres.net/reclaim/?cat=4

## wishlist/todo
* always save attached images in the media library and attach it as featured article image
* supress display of article title (which is often redundant)
* use wordpress post formats to fit the data (i.e. after grabbing a pinterst or flickr post, make it it an image post. make youtube embeds a video post. find out if it makes sense or is possible to define a new post format like status. or maybe it makes sense to abuse the link post format for tweets?)

(tbc)
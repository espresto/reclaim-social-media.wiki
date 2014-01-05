## Status quo
Right now (as of december 2013), the only services from which data is reclaimed, are Twitter, Google+ and Youtube. The [youtube class](https://github.com/espresto/reclaim-social-media/blob/master/mods/youtube.class.php) actually only gets a users uploaded youtube clips and creates a post for each upload containing the title, the link to the original and the embed code (currently saved in the excerpt). To display the excerpt in most themes, a plugin is needed that shows the excerpt. [auto excerpt everywhere](http://wordpress.org/plugins/auto-excerpt-everywhere/) does a pretty good job.

The [Google+ class](https://github.com/espresto/reclaim-social-media/blob/master/mods/google_plus.class.php) is a little more complex, it also reconstructs the original google+ posting and saves it in the excerpt. Here is wht that looks like: http://root.wirres.net/reclaim/?cat=3

The [Twitter class](https://github.com/espresto/reclaim-social-media/blob/master/mods/twitter.class.php) also constructs a tweet (in the post content) that is similar to the official twitter embed code. The difference to the official Twitter embed code: 
* hash tags are linked
* mentions are linked
* links are stripped of the t.co-shortener and display the link as in a tweet
* tweets will still be prettyfied, if the twitter widget javascript (platform.twitter.com/widgets.js) is present

In addition, the twitter class also grabs attachments if they are present. If an image is embeded the twitter class tries to save it as "featured image". For examples check out http://root.wirres.net/reclaim/?cat=4

## Wishlist/todo
* always save attached images in the media library and attach it as featured article image (done)
* supress display of article title (which is often redundant) (can mostly be solved with post formats)
* use wordpress post formats to fit the data (i.e. after grabbing a pinterst or flickr post, make it it an image post. Save Youtube embeds as a video post. Find out if it makes sense or is possible to define a new post format like status. Or maybe it makes sense, to abuse the link post format for tweets?) (done for fb, g+, flickr, twitter)
* prepare content to optionally be shown as native embed. fb, g+ and twitter offer these native embed formats. they work if a javascript from them is present. but also the full content should be saved and formated as content, so that it can be indexed, searched and shown in the RSS feeds. it should also look nice, if javascript is not activated.

(tbc)
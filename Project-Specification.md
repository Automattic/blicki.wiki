# About this project

The idea ([from here](https://updateomattic.wordpress.com/2016/07/01/keeping-up-with-the-field-guide-updates/#comment-83299)) is a moderated wiki, where anyone in the world could submit edits, but only editors could approve. This would be great for quality controlling wikis and keeping trolls from editing wiki entries!

[Blicki](http://blicki.com/) will be a WP plugin. The beta version will be created during the GM.

[Previous codebase can be found here](http://svn.wp-plugins.org/blicki/trunk/blicki.php).

## Current solutions
* https://wordpress.org/plugins/wordpress-wiki-plugin/
* https://wordpress.org/plugins/yada-wiki/
* https://wordpress.org/plugins/encyclopedia-lexicon-glossary-wiki-dictionary/
* http://twiki.org/
* https://www.mediawiki.org/wiki/MediaWiki

## Scope
**MVP/Beta Features (for GM)**
* Show edit and stats box at footer of wiki entry.
* Edit wiki entry.
* Diff viewer with link to approve or reject an edit.
* Choose roles who can edit.
* Choose roles who can approve edits.
* Count how many revisions have been made and by whom.
* Action hooks during wiki-related events to allow notifications to be added in the future.

**Unanswered questions**
* What type of editor do we want to offer for wiki entries? Backend? Text field? What about image uploads?
* Do we have a post type for wiki pages, or allow any post type to become a WIKI?
* Do we force registration, enable guest edits, or make this optional?
* Do we support markdown?
* History viewer on frontend?
* TOC?
* Detect internal links?
* Feeds?

> For reference, MediaWiki offers at least four different kinds of RSS feeds that could be useful here:
>
>* All changes to an individual page
>* All changes to the entire site / collection of pages
>* All changes to pages that you’ve added to a personal page watchlist
>* Recently created pages

**Future**
* Anything else.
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
* https://wordpress.org/plugins/wikiwords/ - scans words and hyperlinks them to internal pages


## Scope
**MVP/Beta Features (for GM)**
* Show edit and stats box at footer of wiki entry.
* Diff viewer with link to approve or reject an edit.
* Anyone can edit or create new entry (the site can be set to private). Do not require login.
* Choose roles who can approve edits.
* Count how many revisions have been made and by whom. Display revision history on front end.
* Action hooks during wiki-related events to allow notifications to be added in the future.
* Front-end Editor.
* Image uploads: No. Use hyperlinks.
* Custom post type for that becomes a WIKI.
* Detect Internal Links
* Table of Contents
* Entries have topics option.

**Unanswered questions**

* Do we support markdown?
* Feeds?

> For reference, MediaWiki offers at least four different kinds of RSS feeds that could be useful here:
>
>* All changes to an individual page
>* All changes to the entire site / collection of pages
>* All changes to pages that you’ve added to a personal page watchlist
>* Recently created pages

**Future**
* Add options to make it so anyone can edit or restrict.
* Add options for new post flow: If new posts published right away and then moderated, or are they sent straight to moderator and shown as pending.
* Manage SPAM entries for public sites.
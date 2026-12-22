=== bbp style pack ===
Contributors: robin-w
Tags: forum, bbpress, bbp, style
Donate link: http://www.rewweb.co.uk/donate
Tested up to: 7.2
Stable tag: 6.5.7
License: GPLv2 or later 
License URI: http://www.gnu.org/licenses/gpl-2.0.html

For bbPress - Lets you style bbPress, and add display features


== Description  ==
This Plugin lets you style bbPress, and add display features.

You can change the forum styling for elements, letting you match (or contrast!) bbPress to your theme

Many features are available at the click of a button, such as creating vertical lists, adding create new topic links, hiding counts and much more.

<ul>
<li>Style font sizes colors etc. in forums and topics</li>
<li>Change forum display layouts</li>
<li>Add or take away forum elements, such as adding descriptions or removing 'this forum contains..'</li>
<li>Change the forum order</li>
<li>Change the freshness display to date and time, or combination date and freshness</li>
<li>Change the breadcrumbs to alter or remove elements, or remove breadcrumbs completely</li>
<li>Add Create new Topic, Subscribe and Profile buttons, making navigation easier</li>
<li>Add login Register and profile to menus</li>
<li>Change forum role names or add role images</li>
<li>Amend subscription email headings and text</li>
<li>Amend the topic list order</li>
<li>Add topic previews to make topic navigation easier</li>
<li>Change how the topic and reply forms display - adding, removing or changing elements</li>
<li>Amend how profiles display and configure who sees them</li>
<li>Amend the search styling</li>
<li>Use additional shortcodes to improve how you display your forums and topics</li>
<li>Add an unread posts section so that users can easily see new topics and replies</li>
<li>Add a quote button to topics and replies</li>
<li>Add moderation tools to allow to to control </li>
<li>Add an unread posts section so that users can easily see new topics and replies</li>
<li>Use additional widgets to better display latest activity, or forum and topic information</li>
<li>Find a list of other useful bbPress related plugins</li>
<li>Let bbpress work with FSE themes
</ul>


== Installation ==
To install this plugin :

1. Go to Dashboard>plugins>add new
2. Search for 'bbp style pack'
3. Click install
4. and then activate
6. go into settings and set up as required.

<strong>Settings</strong>


== Screenshots ==
1. a sample settings page


== Changelog ==


= 6.5.7 =
* fix an issue with legacy widgets
* Add explanatory text to subscription emails following amendments by bbpress in 2.6.25


= 6.5.6 =
* fix a few minor issues


= 6.5.5 =
* Security update

= 6.5.4 =
* Fix a low risk security issue with lastest activity widget.

= 6.5.4 =
* Fix an security issue with quotes.

= 6.5.3 =
* When a user is not logged in, they get a login form under a topic.  I've added the ability to also have a "register" link if registration is allowed, so that users are encoraged to join the site. See the 'topic/reply form' tab item 16.

= 6.5.2 =
* further issue with 'Function _load_textdomain_just_in_time was called incorrectly' when using child themes

= 6.5.1 =
* further fix to prevent errors in quotes where username has changed

= 6.5.0 =
* Fix a display issue with 6.4.9 in quotes, with thanks to @modrobert and @ahillmortons for their help with resolving
* Revise theme support settings page now bbpress supports FSE themes

= 6.4.9 =
* Fix an security issue with quotes.

= 6.4.8 =
* Fix an issue following release of bbpress 2.6.17 if you are also using buddypress.

= 6.4.7 =
* Fix an security issue with topic additional fields - with thanks to “Artus KG” for both finding the issue and helping with the fix.

= 6.4.6 =
* Fix an issue with topic additional fields

= 6.4.5 =
* A minor change to the bsp-display-forum-index shortcode to correctly allow hiding of breadcrumbs if desired.

= 6.4.4 =
*A fix for version 6.4.3 which threw an error if you had not updated to WordPress 6.9'. 
*I've added an iption in the bbpress bug fixes tab to remove the Load Text domain notice if you are uisng a child theme


= 6.4.3 =
*A fix for 'Deprecated: Function seems_utf8 is deprecated since version 6.9.0! Use wp_is_valid_utf8() instead'.  


= 6.4.2 =
*minor fix for deprecated function in includes/buddypress.php

= 6.4.1 =
*If you have bbpress and buddypress AND debug active or are looking at error logs, you may see an error message "Translation loading for the bbpress domain was triggered too early". You can remove this message using dashboard>settings>bbp style pack>bbPress bug fixes tab and applying the relevant fix.


= 6.4.0 =
*I've improved the functionality for how the 'oh bother no topics' message is shown in a forum has no topics yet.

= 6.3.9 =

*minor (but annoying!) bug fix !!

= 6.3.7/6.3.8 =

*a correction to forum lists widget division which was not closed correctly
*bbpress has a bug where the discussion disallowed comment keys set in dashboard>settings> discussion do not work - I've have added a fix for this which is active by default, which can be taken out in the style pack bug fixes tab

= 6.3.6 =

*a minor change to unread posts

= 6.3.5 =

*a fix for an error thrown in some cases if using private sub forums

= 6.3.4 =

*Fix for latest activity block widget not showing author

= 6.3.2/6.3.3 =

*Correction to how blocks are handled in admin to make them work correctly following WP 6.8 release

= 6.3.1 =

*Correction to forum information block to correctly show last activity 


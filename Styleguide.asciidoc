== Fileguide

==== Design: 
____ 
# Always have a Illustrator or Photoshop file saved in native format (or other equivalent designing softwares).
____ 
____ 
# Make sure there are .png, .jpg, .svg files available for all designfiles (for testing purposes).
____ 
==== Text 
____ 
# Text documents should be converted to .pdf (so all memebers can read it).
____ 
==== Optimization:
____
# Images and vector-graphics should be optimized before implementation (minimum loading times).
____ 
Use following: 
Beware of reduced quality with lossy optimization. Go for lossless i most cases if you don't have time for manual tweaking.
____ 
png & jpg => https://tinypng.com/ or https://kraken.io/web-interface
____
____
svg => https://github.com/svg/svgo (Bearberry provides a non command-tool-based version of the software if needed. Otherwise use node.js or their single-file online version: https://jakearchibald.github.io/svgomg/)
____

== Software/Tools
Slack
____
We have most of our online communication on slack. Bearberrys official slack-channel => https://fed16.slack.com/messages/C4SPT7CBT
____
Trello
____
We keep our project-planning on the trello-boards. Bearberrys official board => https://trello.com/b/I7E2BnoD/rhinowash
____
Vector Magic
____
Vector-tracing of bitmaps images (THE best there is). Available both for Mac and PC, so give the Bearberry department a shout and you shall receive it.
____
Photoshop & Lightroom
____
Bitmap creation/manipulation is done in Photoshop or equivalent(CorelDraw). But created/edited bitmaps should always be in native psd-files (smoother transitions between designs and happier customers).
____
Illustrator
____
Vector-creation/editing is done in Illustrator or equivalent (GIMP 2, Inkscape, CorelDraw). But created/edited vector-graphics should always be in native ai-files(eps and other file-formats are a hassle and some beginning to be outdated).
____


== Methodologies/Libraries

Vanilla JS - # Regular JavaScript with no excessive library. We will use it as long as possible and working hours wont suffer extensively.

jQuery - # JavaScript Library. Use jQuery if Vanilla is not sufficient enough.  

BEM - Methodology for creating classes in HTML, CSS & JavaScript. This is a project-guideline, therefore it MUST be used.

Sass - CSS compiler. This is a project-guideline, therefore it MUST be used.

Github - Bearberry16/rhinowash. This is a project-guideline, therefore it MUST be used.
_____ 
* Everyone is responsible for making a push/pull. That does not mean you are put on a deserted island, team members will always help out.
* We use branches for version control.
* Make sure to ALWAYS have at least a copy of the project locally.
* A push must be "thumbed up" by at least one member of the team before a merge can be made.
_____
Babel - JavaScript Compiler. Translates ECMAScript 6 to previous compatible code.
_____
_____

== Coding/Standards
----
HTML
* Indentation: 2 Spaces
* Line-break: 80 Characters
* Commenting: Every function/method. Or code block containing logic
<!-- Code-block comments  -->
----
----
CSS:
* Indentation: 2 Spaces
* Line-break: 80 Characters
* Commenting: Every code-block or deeper logical structure
/*--------------------------------------------------------
         * asterisk for CSS
----------------------------------------------------------*/
----
----
JavaScript:
* Indentation: 2 Spaces
* Line-break: 80 Characters
* Commenting: Elements/code-blocks that stands out
/*---------------------------------------------------------
        # Hash-tag for JS
-----------------------------------------------------------*/
----
== Development
____
Development mainly happens in either Chrome or Firefox. 
____
____
Site/functionality should be tested in Chrome, Firefox, IE 10+, Edge, Safari & Opera. 
More testing is always welcome but these are the main browsers to aim for. 
____
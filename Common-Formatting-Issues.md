# Common Formatting Issues

## Common Issues

- [Headings](#headings)
- [Body Text](#body-text)
- [Lists](#lists) 
- [Videos](#videos)
- [Content Alignment](#content-alignment)
- [Quick Fixes](#quick-fixes)
- [Toolkit](#toolkit)

## Headings

#### Heading seems small or incorrect size

- Heading may not actually be marked up as a heading in HTML. Check to see if it’s using a proper ```H1-H6``` tag.
- Remove inline styles or extra tags (like ```<span>```) which may be causing conflict.

## Body Text

#### Extra spacing and/or incorrect spacing between elements
- Blank tags were used to create space between elements - remove them

#### Text going out of bounds of page
- Check to see if container is has a width set - remove to see if it resolves
- Text is in a ```<pre>``` tag - change to correct markup - ```<p>``` or ```<H1-H6>```

#### Referencing is incorrect and not indented
- Just add the new ```class=“APA”``` to you paragraph tags for each reference 

#### Coloured text is incorrect
- To add colour to a paragraph add ```class=“XXXX-TEXT”``` to the ```<p>``` tag
- To add to just a selection use a ```<span>``` around text and the same class or attach to ```<strong>``` or ```<em>```

## Lists

#### Incorrect spacing and alignment

- The list may not be marked up as a list  with UL or OL tags.

#### Extra Bullet points or symbols

- The list may have included extra bullets - remove
- The list is not a list and has been incorrectly tag


## Videos

#### Video is odd shape/size or doesn’t fill container

- Embed code is outdated so re-insert video code from YouTube 
- Use existing embed but wrap with new ```<figure>``` element

## Content Alignment

#### Content goes outside of container - content looks cut off or requires side scroll

- Check to see if container element has a width set - remove to see if it resolves
- PRE tag can come across when copying and pasting - remove and change to correct markup - Use correct markup P or H1-H6

## Quick Fixes

#### Remove inline styles - use [CSSout](http://uimagine.edu.au/cssout/)  

Removing existing inline styles can fix many formatting issues. Using [CSSout](http://uimagine.edu.au/cssout/) take the hard work out of this process.

1. Open up the HTML view in Interact2
2. Select all the text in the window - or the relevant section
3. Open up [CSSout](http://uimagine.edu.au/cssout/) 
4. Paste in the content from Interact2
5. Press the **CSS Out!** button
6. Copy the text from the **Your new & optimized code** Window
7. Paste back into Blackboards HTML view.  

#### Remove extra tags - use HTML Cleaner or Find and Replace in text editor

Another common problem are extra span and p tags littering the HTML. [HTML Cleaner](https://html-cleaner.com/) does an excellent job of cleaning out these issues. 

1. Open up the HTML view in Interact2
2. Select all the text in the window - or the relevant section
3. Open up [HTML Cleaner](https://html-cleaner.com/)
4. Paste in the content from Interact2 in the right hand code area
5. Choose your clean out options in the left hand side checklist - in particular ```Remove span tags```
6. Press the **Clean HTML** button and copy the cleaned up HTML from the right hand code area
7. Paste back into Blackboards HTML view.  

Another solution would be to use a text editor like Atom and use a find and replace search. 

#### Remove empty tags - use HTML Cleaner

You can use the same steps above in HTML Cleaner and in the checklist make sure you tick ```Remove empty tags``` and ```Remove tags with one &amp;nbsp;```

## Toolkit

The following tools are useful for fixing the issues outlined above. 

- CSSout - http://uimagine.edu.au/cssout/ 
- HTML Cleaner - https://html-cleaner.com/ 
- Atom Editor - https://atom.io

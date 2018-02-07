The new Interact2 theme has been developed to improve the readability and visual design of online learning at CSU. While in many areas the change is merely cosmetic the new theme does focus some attention on the content area and seeks to improve overall the student experience when engaging content within the site. **These changes will affect visual aspects of content and layout** but the changes are aimed at improving the overall experience and to bring Interact2 up to modern web standards for accessibility and readability. 

The changes directly address some of the shortcomings of previous iterations of Interact2 - lack of proper spacing, semantic markup and lack of visual appeal. To address these issues across the board you may find isolated visual inconsistencies and changes. The following list provides information around common formatting issues you may encounter and how they can be resolved.  

## Common Formatting Issues

- [Text Sizes](#text-sizes)
- [Font Choices](#font-choices)
- [Headings](#headings)
- [Body Text](#body-text)
- [Lists](#lists) 
- [Videos](#videos)
- [Content Alignment](#content-alignment)
- [Quick Fixes](#quick-fixes)
- [Toolkit](#toolkit)

## Text Sizes

#### Changing font sizes in the WYSIWYG menu doesn't change text size. 

- Font sizes are now applied to the HTML element, rather than individual lines or blocks of text. This allows a the font size to adapt to the screen size to improve readability across all size screens. So font size is now dictated by HTML elements - ```p, h1, h2, h3, h4, h5, h6``` tags. You can modify elements using one of the [named text modifiers](http://uimagine.edu.au/interact2-theme/guide/components/detail/text.html) included in the theme - but these need to be applied in the HTML rather than in the WYSIWYG editor at the moment 

## Font Choices

#### Selecting different fonts in the WYSIWYG menu doesn't change the visible text.

- The font's used in Interact2's new theme limit the font choice to provide more consistency across devices and platforms. The new default font is Source Sans Pro and will be applied to all text within Interact2 and overwrite existing settings. This needs to occur because the existing system does not cater for multiple platforms, especially mobile.
- In cases where a font is required it can manually be forced to display by applying an ```!important``` to the attribute in the relevant span tag e.g. ```<span style="font-family: "Font Name" !important;">```. **It is important to note that referencing fonts in this manner doesn't necessarily mean they will appear on the users screen. Font's used this way are dependant on the user having them installed on their local machine.**

## Headings

#### Heading seems small or incorrect size

- Heading may not actually be marked up as a heading in HTML. Check to see if it’s using a proper ```H1-H6``` tag.
- Remove inline styles or extra tags (like ```<span>```) which may be causing conflict.
- There maybe a nesting problem (too many tags present in the code) that's preventing the correct size being applied. If this occurs you may need to [log an issue](https://github.com/timklapdor/learning-materials/issues) to have it resolved. 

## Body Text

#### Extra spacing and/or incorrect spacing between elements
- Blank tags (HTML without any content ```<p> </p>```) or line breaks (```</br>```) were used to create space between elements - Remove Them

#### Text going out of bounds of page
- Check to see if container is has a width set (in the HTML check to see if there is a ```width="XXX"``` attribute) - Remove to see if it resolves
- Text is in a ```<pre>``` tag - change to correct markup - ```<p>``` or ```<H1-H6>```

#### Referencing is incorrect and not indented
- Just add the new ```class=“APA”``` to you paragraph tags for each reference 

#### Coloured text is incorrect
- To add colour to a paragraph add ```class=“CSU-XXXX-TEXT”``` to the ```<p>``` tag. [List of colours](http://uimagine.edu.au/interact2-theme/guide/docs/new-colours.html)
- To add to just a selection use a ```<span>``` around text and the same class or attach to ```<strong>``` or ```<em>```

## Lists

#### Incorrect spacing and alignment

- The list may not be marked up as a list. Some lists were just created using ```–``` or ```•``` characters instead of being marked up semantically as lists using ```<ul>, <ol> & <li>``` tags.

#### Extra Bullet points or symbols

- The list may have included extra bullets as characters ```–``` or ```•``` - Remove
- The list is not a list but a set of paragraphs or line breaks. Ensure that the list is marked up correctly using  ```<ul>, <ol> & <li>``` tags. 

## Videos

#### Video is odd shape/size or doesn’t fill container

- Embed code is outdated so re-insert video code from YouTube 
- Use existing embed but wrap with new ```<figure>``` element

## Content Alignment

#### Content goes outside of container - content looks cut off or requires side scroll

- Check to see if container element has a width set (in the HTML check to see if there is a ```width="XXX"``` attribute) - remove to see if it resolves
- PRE tag can come across when copying and pasting - remove and change to correct markup - Use correct markup P or H1-H6
- Check to see if there are additional classes that may be creating a conflict - Remove additional classes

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

Another common problem are extra ```<span>``` and ```<p>``` tags littering the HTML. [HTML Cleaner](https://html-cleaner.com/) does an excellent job of cleaning out these issues. 

1. Open up the HTML view in Interact2
2. Select all the text in the window - or the relevant section
3. Open up [HTML Cleaner](https://html-cleaner.com/)
4. Paste in the content from Interact2 in the right hand code area
5. Choose your clean out options in the left hand side checklist - in particular ```Remove span tags```
6. Press the **Clean HTML** button and copy the cleaned up HTML from the right hand code area
7. Paste back into Blackboards HTML view.  

Another solution would be to use a text editor like Atom and use a find and replace search. 

#### Remove empty tags - use HTML Cleaner

You can use the same steps above in HTML Cleaner and in the checklist make sure you tick ```Remove empty tags``` and ```Remove tags with one &nbsp;```

## Toolkit

The following tools are useful for fixing the issues outlined above. 

- CSSout - http://uimagine.edu.au/cssout/ 
- HTML Cleaner - https://html-cleaner.com/ 
- Atom Editor - https://atom.io
- Browser Developer Tools - Browsers that come with a range of tools that allow you to see and manipulate code in a non-destructive way. They allow you to identify and diagnose problems before getting into the nitty gritty of editing code. To turn on Developer Tools:
    - Firefox: Menu ➤ Toggle Tools, or Tools ➤ Web Developer ➤ Toggle Tools.
    - Chrome: View ➤ Developer ➤ Developer Tools.
    - Safari: Develop ➤ Show Web Inspector.
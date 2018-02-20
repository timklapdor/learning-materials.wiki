### Production v1.1

#### Changes to Text
- Tweak to responsive font sizing - expansion of media queries set for larger screen sizes. 
- Changes to heading level sizes - provide greater difference between font sizes. 
- Added serif font class if serif text is required. 

#### Allow Indenting in WYSIWYG
- Remove ```!important``` from element margins to allow the use of indent tool in WYSIWYG.

#### Description in Discussions was too narrow.
- Add allow Description area in Discussions to be larger: 

```
.inventory>tbody tr th + td{
min-width: 50%;
max-width: 90%;
}
```

#### Remove hover issue with Hidden icon

- Hover over Hidden icon would swap to chevron. Removed background position from here:
```
.courseMenu li:hover, .submenu li:hover, #courseMenuPalette div.navPaletteContent ul li a span:hover {
    color: #1a1a1a !important;
    background-position: -28px -142px !important; 
    background-color: #E0E0E0 !important;
}
```

#### Fixed table border issue

- Table borders were being removed as the default. Deleted:
```
#containerdiv .vtbegenerated td {
  border: 0; 
}
```

### Bugs and Positioning Fixes

- Weird background repetition in Grade Centre fixed
- Current date and time obscured in test centre feedback
- Scaling of images in tables - created a few catches for mobile screens where images were being shrunk.
### Production v1.1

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
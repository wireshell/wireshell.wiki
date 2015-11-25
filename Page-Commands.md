##Page Delete

```
$ wireshell page:delete {selector}
````

Puts a page into the trash. Selector is either page name, page id or selector. 

###Available options:

**--rm** forces deletes the selected page without putting it in the trash first

###Examples

```
$ wireshell page:delete --rm "has_parent=1004"

$ wireshell page:delete 1005

$ wireshell page:delete 1002,1003

$ wireshell page:delete About
````

[[Test]]
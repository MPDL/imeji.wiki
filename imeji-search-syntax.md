This page describes the syntax for the imeji search

# Search for one attribute
To search for one attribute (see list of available attributes), for instance `filename`:
> filename=image.jpg

# Combine search attributes
You can combine 2 or more search attributes with the relation `OR` or `AND`:
> filename=image.jpg OR filename=example.png

or
> filename=image.jpg AND author=Max Mustermann

# Text search
By searching for any `Text`attribute (see list of available attributes), you can
* Search for a list of words

> description=Lorem ipsum dolor sit amet

Any collection with one this word in its description will be found

* Search for an exact phrase:

> description="Lorem ipsum dolor sit amet"

Any collection with the exact complete phrase (i.e. all the words in the same order) in its description will be found

* Search for a part of a word (wildcards)
imeji supports the 2 standard wildcards: `?` matches any character, and `*` matches zero or more characters. For instance:

> description=Lor*m

`Lorem` or `Lorettem` will be found

> description=Lor?m

`Lorem` will be found but not `Lorettem`

# Number search
By searching for any `Number` attribute (see list of available attributes), you can:
* Search for the exact value

> filesize=1024

* Search for any value greater than 

> filesize>1024

* Search for any value lesser than 

> filesize<1024

* Search for any value greater or equals to

> filesize>=1024

* Search for any value lesser or equals to

> filesize<=1024

# Date search
Same rules as for attributes with type `Number` applies for attributes with type `Date`. 

* The Date format:

> yyyy-MM-dd

* Simple date format
You don't have to use the complete date format to make searches. You can simple use a part of the date, for instance:

> created=2000

Search for all objects created in 2000, which is equivalent to 

> created>= 2000-01-01 and created<= 2000-12-31

# Item metadata search
To search for the metadata of an 


# List of search attributes
 
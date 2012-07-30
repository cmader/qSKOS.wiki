# 

This page complements the currently implemented [Quality Issues](https://github.com/cmader/qSKOS/wiki/Quality-Issues) with additional, not yet implemented issues that may be useful to be included in qSKOS.

== Qualifier Misuse ==

According to [Harpring2010](http://www.getty.edu/research/publications/electronic_publications/intro_controlled_vocab/relationships.html), qualifiers should not be used to

1. represent a compound concept
2. define a term
3. establish a term's hierarchical context

A qualified concept is usually labeled in the form `name (qualifier)`.

=== Compound Concept Representation ===

{|
|'''Description'''
| `name` AND `qualifier` must not be prefered labels of other concepts in the vocabulary.
|-
|'''Example'''
|
|-
|'''Implementation'''
|
|}

=== Term Definition ===

{|
|'''Description'''
| No other concept labeled with `name` exists AND the `skos:scopeNote` is empty.
|-
|'''Example'''
|
|-
|'''Implementation'''
|
|}


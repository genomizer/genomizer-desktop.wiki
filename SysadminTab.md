# Overview
The SysadminTab right now is for editing what annotations exists and... something about genome releases.  
I'll get to that.
The tab has sub-tabs inside it, and they're dynamic, like, they have the same listener and adding more shouldn't even be a problem.

## Annotations
The Annotation-tab is eponymously where annotations are added, edited or removed.
It has a simply table-layout, where the rows are name, types and forced, example:  

| Name        | Types           | Forced  |
| ------------- |-------------| -----|
| experiment type      | RNA-seq,ChIP-chip,ChIP-seq | false |
|Species | Homo sapiens, Drosophilia melanogaster, Mus musculus | true|
|comments | freetext | false|

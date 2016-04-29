### Problem

The main problem with changing field names in thrift is that existing documents in the couchdb need adjustments. Unfortunately, the futon interface of the couchdb does not offer bulk edits. As a consequence, looking into every document is tedious, for more than 100 documents, maybe unfeasible.

### Solution

Use costco, an open source project that

* is a couchapp (right, this implies that you install the couchapp environment)
* offers a Web interface as sub path of the couchdb database
* allows to iterate through the documents of a database and then apply modifications on a particular document
* allows to perform modifications on documents using Java script

More information

* Project website: https://github.com/harthur/costco
* Useful examples: http://harthur.github.io/costco/

Note that costco does not allow to perform operations involving several documents at once, for example, setting values in one document that results from querying from several other documents. Costco is perfect for corrections on the couchdb document 'schema' (not in the classic sense as there is no schema in couchdb).

### Troubleshooting

If you try to install costco, you try to install couchapp mst likely. However, it might be that some python packages are missing which results in a 'not-so-obvious' python error during install of couchapp. The following line could be th dependencies that you might need:
```
sudo apt-get install python-dev libxml2-dev libxslt-dev
```

### Examples in sw360

The following examples show some costco code from the use with sw360.

#### Renaming a key

In order to rename a field's key, the following code might be helpful. In the following example, the field's key ```developement``` into ```development``` (correcting a typo in the datamodel).

```
function(doc) {
   if(doc.type == 'todo') {
     doc.development = doc.developement;
     delete doc.developement;
    }
  return doc;
}
```

#### Renaming a key in a subdocument

Similar thing as above, rename a key from ```comment``` to ```createdcomment```, but this time inside a nested list of documents.

```
function(doc) {
  if (doc.type == 'release') {
     for (var f = 0, len = doc.attachments.length; f < len; f +=1 ) {
       doc.attachments[f].createdComment = doc.attachments[f].comment;
       delete  doc.attachments[f].comment;
     }
  }
  return doc;
}
```
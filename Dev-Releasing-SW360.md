# How to make/tag a release⁽¹⁾:
Let us assume, that we want to tag the version **1.2.0** and that the current version in the pom's is **1.2.0-SNAPSHOT**.

### 0. Work in a clean environment
Especially should all poms be without uncommitted changes. The safe way is to start with:
``` 
$ cd /tmp/
$ git clone https://github.com/sw360/sw360portal
$ cd sw360portal
``` 

### 1. Write the version of the release into the poms
<pre>
$ mvn versions:set -DnewVersion=<b>1.2.0</b>
$ git add pom.xml \*\*/pom.xml
$ git commit -m "set version to <b>1.2.0</b>"
</pre>
This will actually edit all pom.xml files and change the versions to **1.2.0**, i.e. remove the SNAPSHOT.

### 2. Test the project
<pre>
$ mvn install
</pre>
or even better: use vagrant.

### 3. Create and push the tag
<pre>
$ mvn scm:tag
</pre>
This creates the tag and **pushes it to github**.

### 4. Write the new incremented SNAPSHOT-version into the poms
<pre>
$ mvn versions:set -DnewVersion=<b>1.3.0-SNAPSHOT</b>
$ git add pom.xml \*\*/pom.xml
$ git commit -m "set version to <b>1.3.0-SNAPSHOT</b>"
$ git push origin master
</pre>


--
⁽¹⁾ based on: https://axelfontaine.com/blog/final-nail.html

# How to deploy/distribute binarys
TODO

# How to communicate the new release
TODO

# How to modify the github release page
TODO
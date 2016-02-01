(This text is written in advance and talks about maven plugins which will be added to the root pom.xml soon)

# How to make/tag a release⁽¹⁾:
Let us assume, that we want to tag the version **1.2.0** and that the current version in the pom's is **1.2.0-SNAPSHOT**.
Just use the following commands in an up-to-date repo of SW360:
### 1. Write the version of the release into the poms
<pre>
$ mvn versions:set -DnewVersion=<b>1.2.0</b>
$ git commit **/pom.xml -m "set version to <b>1.2.0</b>"
</pre>
This will actually edit all pom.xml files and change the versions to **1.2.0**, i.e. remove the SNAPSHOT.

### 1.a Update the lar-files
Might not be necessary any more.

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

### 4. Write the new SNAPSHOT-version into the poms
<pre>
$ mvn versions:set -DnewVersion=<b>1.3.0-SNAPSHOT</b>
$ git commit **/pom.xml -m "set version to <b>1.3.0-SNAPSHOT</b>"
</pre>


--
⁽¹⁾ based on: https://axelfontaine.com/blog/final-nail.html
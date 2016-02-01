(This text is written in advance and talks about maven plugins which will be added to the root pom.xml soon)

# How to make/tag a release⁽¹⁾:
Let us assume, that we want to tag the version **1.2.0** and that the current version in the pom's is **1.2.0-SNAPSHOT**.
Just use the following commands in an up-to-date repo of SW360:
<pre>
$ mvn versions:set -DnewVersion=<b>1.2.0</b>
$ mvn install
$ mvn scm:tag
$ mvn versions:set -DnewVersion=<b>1.3.0-SNAPSHOT</b>
$ git commit **/pom.xml -m "set version to <b>1.3.0-SNAPSHOT</b>"
</pre>
* **The first command** will actually edit all pom.xml files and change the versions to **1.2.0**, i.e. remove the SNAPSHOT.
* **The second command** will compile the project and run all tests.
* **The third command** creates the tag and **pushes it to github**.
* **The fourth command** sets the version to the new SNAPSHOT-version.
* **The last command** commits the poms with the new SNAPSHOT-version.



⁽¹⁾ based on: https://axelfontaine.com/blog/final-nail.html
Note: the htsjdk part of this mostly describes workarounds that are only necessary due to https://github.com/samtools/htsjdk/issues/573. When thats fixed and we can do a local publish for htsjdk, much of this won't be  necessary.

#To build GATK with a locally built htsjdk:

1. Run 'ant htsjdk-jar' on your htsjdk build. This puts the htsjdk jar in '/path_to_htsjdk_repo/htsjdk/dist'.

1. In GATK, modify build.gradle by changing the htsjdk dependency which usually looks like this:
    `compile 'com.github.samtools:htsjdk:' + project.htsjdkVersion` 
to use the locally built jar like this:
    `compile files('path_to_htsjdk_repo/dist/htsjdk.x.x.x.jar')`

1. This is sufficient for building with gradle and running and testing outside of IntelliJ. To run with IntelliJ, you'll need to re-import your gradle dependencies, and move the reference to the local htsjdk up to the top of modules dependencies list in Project Structure.

#To build GATK with a locally built Hadoop-BAM:

* In Hadoop-BAM, bump the Hadoop-BAM artifact version in pom.xml to some unique number, ie, change
`<version>7.4.1-SNAPSHOT</version>` to `<version>7.9.9-SNAPSHOT</version>`.

* Make your HADOOP-BAM changes. Run 'mvn install'. This populates the local maven repo with the locally built Hadoop-BAM under the new version number.

* In GATK, modify build.gradle so the build will look in the local maven repo by adding `mavenLocal()` to the list of GATK repositories (not the buildscript repositories), and bump the Hadoop-BAM dependency to the new version you used above.

* Build clean and run GATK as required. Using IntelliJ will require a gradle reimport and Project Structure update as noted in the htsjdk notes above.

#To build GATK with a locally built Hadoop-BAM compiled with a locally built htsjdk:

* This is a bit sketchy so use care

* First force Hadoop-BAM to build with the same version of htsjdk as you're building locally. Hadoop-BAM is usually one or two point releases of htsjdk behind, so if your local htsjdk repo is on the head of master, it is likely ahead of what Hadoop-BAM is using. Building first will not only populate and prime your local maven cache with the downloaded public artifact for the version of htsjdk you have locally, but it will also surface any incompatibilities that arise as part of the upgrade (which happens more than you might think). To do this, change the Hadoop-BAM pom.xml to reference the current version of htsjdk that you have locally; run 'mvn verify'; and resolve any issues.

* You should now have a local maven repo located at `${user.home}/.m2/repository/com/github/samtools/htsjdk/2.x.x` that is populated with a Hadoop-BAM build that was compiled with the *published* htsjdk artifact. Now build your local htsjdk jar (see above) and then (this is the sketchy part) COPY the local htsjdk.x.x.jar over the htsjdk jar in the maven repo. Hadoop-BAM will now use this htsjdk jar when it builds.

* Build Hadoop-BAM. Note that if you iterate and make more changes that affect compile time, you'll need to re-copy the htsjdk jar to maven as you iterate.

* I highly recommend that when you're done, you delete the folder containing your htsjdk jar file from the maven cache, and let it re-resolve from the public artifact next time you build.

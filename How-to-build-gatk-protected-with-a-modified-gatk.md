1. Make changes in gatk, install to local maven using ./gradlew install (it will go in `~/.m2/repository/org/broadinstitute/gatk/<last-tag>-<snapshotID>-g<commit-hash>-SNAPSHOT` )
2. Add `mavenLocal()` to the `repositories` block in gatk-protected (we might want to add it permanently, possibly with some environment flag to enable it)
3. then change the gatk-version for protected to refer to the new install

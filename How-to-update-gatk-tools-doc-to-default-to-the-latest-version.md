# Steps to run on gsaweb server

1. Login to gsaweb server. If you do not have access this server you can have BITS provide it to you. 

`ssh gsaweb`

The various versions of GATK are in the folder "/local/htdocs/gatk/documentation/tooldocs/". In case you want to revert the tool docs to an earlier version

`cd /local/htdocs/gatk/documentation/tooldocs/`

`mkdir 4.0.12.0`

2. Steps to run locally

`git tag` #gives you a list of all point releases, ensure they are all uptodate with the versions in tool docs

`git pull`

`git checkout 4.0.12.0`

`./gradlew -PphpDoc gatkDoc`

`cd build/docs/gatkdoc`

`sed -i -- 's/-SNAPSHOT//g' *`

`rm *--`

`rm *css`

`scp * bgandham@gsaweb:/local/htdocs/gatk/documentation/tooldocs/4.0.12.0/`

3. # Steps to run on gsaweb server

`unlink current`

`ln -s 4.0.12.0 current`

ssh gsaweb
cd /local/htdocs/gatk/documentation/tooldocs/
mkdir 4.0.12.0

git pull
git checkout 4.0.12.0
./gradlew -PphpDoc gatkDoc
cd build/docs/gatkdoc
sed -i -- 's/-SNAPSHOT//g' *
rm *css
scp * bgandham@gsaweb:/local/htdocs/gatk/documentation/tooldocs/4.0.12.0/

unlink current
ln -s 4.0.12.0 current




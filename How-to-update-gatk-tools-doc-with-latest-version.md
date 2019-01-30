<h1>Steps to run on gsaweb server</h1>
<p>ssh gsaweb</p>
<p>cd /local/htdocs/gatk/documentation/tooldocs/</p>
<p>mkdir 4.0.12.0</p>

<h1>Steps to run locally<h1/>
<p>git tag #gives you a list of all point releases, ensure they are all uptodate with the versions in tool docs</p>
<p>git pull</p>
<p>git checkout 4.0.12.0</p>
<p>./gradlew -PphpDoc gatkDoc</p>
<p>cd build/docs/gatkdoc</p>
<p>sed -i -- 's/-SNAPSHOT//g' *</p>
rm *--
<p>rm *css</p>
<p>scp * bgandham@gsaweb:/local/htdocs/gatk/documentation/tooldocs/4.0.12.0/</p>

<h1>Steps to run on gsaweb server<h1/>
<p>unlink current</p>
<p>ln -s 4.0.12.0 current</p>




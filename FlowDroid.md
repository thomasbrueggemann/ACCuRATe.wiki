```
java -Xmx12g -cp soot-trunk.jar:soot-infoflow.jar:soot-infoflow-android.jar:slf4j-api-1.7.5.jar:slf4j-simple-1.7.5.jar:axml-2.0.jar soot.jimple.infoflow.android.TestApps.Test /var/www/aiprat/AIPRAT/analyze/tests/com.goodrx.apk /var/www/aiprat/sdk/android*/platforms --nostatic --aliasflowins --nopaths --layoutmode none --aplength 1 --saveresults /var/www/aiprat/AIPRAT/analyze/tests/
```
set BROKER_INSTALL="c:\ibm\mqsi\9.0.0.2\"

mvn install:install-file -Dfile=%BROKER_INSTALL%\classes\javacompute.jar -DgroupId=com.ibm.etools.mft.jcn \
    -DartifactId=javacompute -Dversion=9.0.200 -Dpackaging=jar

mvn install:install-file -Dfile=%BROKER_INSTALL%\classes\jplugin2.jar -DgroupId=com.ibm.etools.mft.jcn \
    -DartifactId=jplugin2 -Dversion=9.0.200 -Dpackaging=jar
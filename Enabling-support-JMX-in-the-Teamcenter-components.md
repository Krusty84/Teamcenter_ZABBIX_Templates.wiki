# **For FSC:**

bin\TcFSCService.exe -install "%SERVICE_NAME%" %FSC_JVM% -Xms%FSC_MEM% -Xmx%FSC_MEM% -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=**9010**
-Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false

-Dcom.sun.management.jmxremote.ssl=false -Djava.class.path=%FSC_CP% -Djava.library.path=%FMS_HOME%/lib -Dfms.home=%FMS_HOME% -Dfms.config=fmsmaster_%FSCID%.xml -Dfsc.config=%FSCID%.xml -Dsun.net.client.defaultConnectTimeout=90000 -Dsun.net.client.defaultReadTimeout=90000 -Dcom.teamcenter.mld.logging.prefix=%FSCID% -start com.teamcenter.fms.servercache.FMSServerCache -stop com.teamcenter.fms.servercache.FMSServerCache -method stop -out %FSCID%stdout.log -err %FSCID%stderr.log -current %FMS_HOME% -path lib;%JAVA_HOME%\bin

**# For Pool Manager:**

in mgrenv.bat or in Installmgr.bat (for installing Pool Manager as daemon):

set JVM_OPTS=%SERVER% %JAVA_MEM_ARGS% %JacORB_ARGS% -Djava.net.preferIPv4Stack=true -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=**9040 **-Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.teamcenter.jeti.util.log.category=ServerManager -Djava.class.path="%CLASSPATH%" -Djava.library.path="%REL_LOC%"

**# For Web-Tier:**

Open the webtierMonitorConfig.xml from ....tc.ear\lib*mldcfg.jar* in the <ApplicationConfig set mode as Normal
Save this file and redeploy tc.war after first login in the TC you can get various metrics about WebTier and partial about Pool Manager

for Web Logic

setDomainEnv.cmd

set SERVER_CLASS=weblogic.Server

set JAVA_PROPERTIES=%JAVA_PROPERTIES% %WLP_JAVA_PROPERTIES%

set JAVA_OPTIONS=%JAVA_OPTIONS% -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=**9020 **-Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false %JAVA_PROPERTIES%
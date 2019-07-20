All Repository-tier tools can be accessed from the Repository Admin Console which has a base URL dependent on the Alfresco edition in use:

* Community Edition: http://localhost:8080/alfresco/s/admin
* Enterprise Edition: http://localhost:8080/alfresco/s/enterprise/admin

Of course the specific protocol, host and port depend on the system you want to access. It is also possible to use a different endpoint instead of _/s/_, i.e. its long form _/service/_ alias or the SSO-enabled _/wcs/_ or _/wcservice/_.

All tools provided by the OOTBee Support Tools addon will be grouped inside a group of the same name inside that Admin Console.

![OOTBee Support Tools group in Admin Console](https://raw.githubusercontent.com/OrderOfTheBee/ootbee-support-tools/master/images/admin-console-group.png)

* [Active Sessions](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Active%20Sessions) - view active DB connections and user authentication tickets
* [Applied Patches](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Applied%20Patches) - view patches applied to the system
* [Caches](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Caches) - view state of internal caches
* [Command Console](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Command%20Console) - extensible console tool for minimalistic utilities / admin operations
* [Hot Threads](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Hot%20Threads%20(Repo)) - view subset of thread dump limited to active threads
* [Log4J Settings](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Log4J%20Settings%20(Repo)) - view / manage settings for Log4J loggers
* [System Performance](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/System%20Performance) - view basic performance / resource usage graphs
* [Scheduled Jobs](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Scheduled%20Jobs) - view and trigger Quartz jobs
* [System Information](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/System%20Information) - view system, environment and Alfresco global properties
* [Test Transform](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Test%20Transform) - view, manage and test transformation configuration
* [Thread Dump](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Thread%20Dump%20(Repo)) - view dump of all threads
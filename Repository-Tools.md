All Repository-tier tools can be accessed from the Repository Admin Console which has a base URL dependent on the Alfresco edition in use:

* Community Edition: http://localhost:8080/alfresco/s/admin
* Enterprise Edition: http://localhost:8080/alfresco/s/enterprise/admin

Of course the specific protocol, host and port depend on the system you want to access. It is also possible to use a different endpoint instead of _/s/_, i.e. its long form _/service/_ alias or the SSO-enabled _/wcs/_ or _/wcservice/_.

All tools provided by the OOTBee Support Tools addon will be grouped inside a group of the same name inside that Admin Console.

![OOTBee Support Tools group in Admin Console](https://raw.githubusercontent.com/OrderOfTheBee/ootbee-support-tools/master/images/admin-console-group.png)

* [Active Sessions](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Active Sessions) - view active DB connections and user authentication tickets
* [Applied Patches](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Applied Patches) - view patches applied to the system
* [Caches](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Caches) - view state of internal caches
* [Hot Threads](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Hot Threads (Repo)) - view subset of thread dump limited to active threads
* [Log4J Settings](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Log4J Settings (Repo)) - view / manage settings for Log4J loggers
* [System Performance](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/System Performance) - view basic performance / resource usage graphs
* [Scheduled Jobs](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Scheduled Jobs) - view and trigger Quartz jobs
* [System Information](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/System Information) - view system, environment and Alfresco global properties
* [Test Transform](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Test Transform) - view, manage and test transformation configuration
* [Thread Dump](https://github.com/OrderOfTheBee/ootbee-support-tools/wiki/Thread Dump (Repo)) - view dump of all threads
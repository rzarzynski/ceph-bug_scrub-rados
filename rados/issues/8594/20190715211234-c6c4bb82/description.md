-First noticed by a support customer in firefly while starting OSDs, creating this as a tracking issue initially until more information can be gathered.-

Revised to a feature request per the information provided in Greg's update.

Especially with future growth of Ceph, monitors may be able to make good use of multiple cores in some scenarios. Currently, a user is observing mon processes utilizing 100% CPU on one core during intensive deep scrub operations.

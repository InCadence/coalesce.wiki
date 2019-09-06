In some cases, when a Coalesce Karaf Docker container is started, the blueprints don't load correctly.  A quick way to find out if troubleshooting is necessary is to attempt loading the Coalesce homepage at [http://localhost:8181/home](http://localhost:8181/home).

If the homepage doesn't come up (unless you add something to it, you won't see much), the following steps should resolve the issue.

* Shell into karaf:  `ssh -p 8101 karaf@localhost`.  The default password is "karaf".
* If Karaf doesn't accept the default password, restart the container:  `docker restart coalesce-karaf`.  You may occasionally have to do this more than once.
* The previous step may fix the problem in itself.  If not, try shelling in again, then check for blueprints that failed to load with the `list` command.
* If any blueprints have failed to load (other than "synchronizer.xml"--don't worry about this one), use the following commands to update and start the failed blueprints:

    `bundle:update 223`

    `bundle:start 223`

    `bundle:update 224`

    `bundle:start 224`

* Check the blueprints again with `list`, and if any are in a state other than "Active", restart the container again.


Initial setup
-------------

(add basic download/unpack instructions here)

Another important detail for production environments is turning on security. This is disabled by default to help with testing and initial evaluations, but it can be enabled by running the server once, shutting it down and then editing the `shiro.ini` file appropriately (relevant sections include comments on what to do) and switching `artemis.security.enabled` to `true` in the `mondo-server.ini` file. The MONDO server uses an embedded MapDB database, which is managed through the Users [[Thrift API]]. Once security is enabled, all Thrift APIs and all external (not in-VM) Artemis connections become password-protected.

If you enable security, you will want to ensure that `-Dhawk.tcp.port` is not present in the `mondo-server.ini` file, since the Hawk TCP port does not support security for the sake of raw performance.

If you are deploying this across a network, you will need to edit the `mondo-server.ini` file and customize the `hawk.artemis.host` line to the host that you want the Artemis server to listen to. This should be the IP address or hostname of the MONDO server in the network, normally. The Thrift API uses this hostname as well in its replies to the `watchModelChanges` operation in the Hawk API.

Additionally, if the server IP is dynamic but has a consistent DNS name (e.g. an Amazon VM + a dynamic DNS provider), we recommend setting `hawk.artemis.listenAll` to `true` (so the Artemis server will keep listening on all interfaces, even if the IP address changes) and using the DNS name for `hawk.artemis.host` instead of a literal IP address.

Finally, production environments should enable and enforce SSL as well, since plain HTTP is insecure. The Linux products include a shell script that generates simple self-signed key/trust stores and indicates which Java system properties should be set on the server and the client.

Secure storage of VCS credentials
---------------------------------

The server hosts a copy of the Hawk model indexer, which may need to access remote Git and Subversion repositories. To access password-protected repositories, the server will need to store the proper credentials in a secure way that will not expose them to other users in the same machine. To achieve this goal, the MONDO server uses the Eclipse secure storage facilities to save the password in an encrypted form. Users need to prepare the secure storage by following these two steps:

1. The secure store must be placed in a place no other program will try to access concurrently.
   This can be done by editing the `mondo-server.ini` server configuration file and adding this:
   ```
   -eclipse.keyring
   /path/to/keyringfile
   ```
   That path should be only readable by the user running the server, for added security.

2. An encryption password must be set. For Windows and Mac, the available OS integration should
   be enough. For Linux environments, two lines have to be added at the beginning of the
   `mondo-server.ini` file, specifying the path to a password file with:
   ```
   -eclipse.password
   /path/to/passwordfile.
   ```
   On Linux, creating a password file from 100 bytes of random data that is only readable by
   the current user can be done with these commands:
   ```
   $ head -c 100 /dev/random | base64 > /path/to/password
   $ chmod 400 /path/to/password
   ```

The server tests on startup that the secure store has been set properly, warning users if encryption is not available and urging them to revise their setup.


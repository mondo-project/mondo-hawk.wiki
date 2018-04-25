Oomph has a feature that synchronizes preferences across workspaces:

https://bugs.eclipse.org/bugs/show_bug.cgi?id=490549

This can be a problem if you expect different workspaces to have different Hawk indexes. If so, you should reconfigure Oomph so it does not track the `/instance/org.hawk.osgiserver` preferences node, or disable its setup tasks entirely (check "Skip automatic task execution at startup time" in Preferences > Oomph > Setup Tasks).
[Oomph](https://projects.eclipse.org/projects/tools.oomph) has a feature that synchronizes preferences across workspaces:

https://bugs.eclipse.org/bugs/show_bug.cgi?id=490549

This can be a problem if you expect different workspaces to have different Hawk indexes. If so, you should reconfigure Oomph so it does not record the `/instance/org.hawk.osgiserver` preferences node at the "User" and "Installation" levels.

To do this, go to "Window > Preferences", select "Oomph > Setup Tasks > Preference Recorder", check "Record into", select "User" and make sure `/instance/org.hawk.osgiserver/config` either does not appear or is *unchecked*. It should be the same for "Installation" and "Workspace".

![Oomph configuration](https://raw.githubusercontent.com/mondo-project/mondo-hawk/gh-pages/img/oomph.png)
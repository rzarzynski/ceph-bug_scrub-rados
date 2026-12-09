https://bugzilla.redhat.com/show_bug.cgi?id=1780458

It sounds like we've given admin socket access to any cephx user who has mon w permissions, which isn't really sufficient. They can for instance now force monitor elections on-demand!

To test PACS access using any DICOM Toolset, one solution is to setup a simple PACS server on your local computer then query and PULL against this server using. Here is how.

1. Goto OSIRIX.org and download latest version.
2. Import a few Patient Studies from local disks (after manually exporting these from your local pacs)
3. Setup OSIRIX to work as a PACS server by these preferences :

```

Osirix:Preferences->Listener and enter permission to access for Query:

Y-Activate DICOM listener when OsiriX is running
  AETitle: OSIRIX
  PortNumber: 11112
  Address: 10.2.81.151 (your machines IP on local network)
  HostName: yeti.local
```
Then setup query permission from same computer ("YETI"):
```
Osirix:Preferences->Locations AddNode:

Address    AETitle Port     Name      Q&R Retrieve Worklist TLS Send SendSyntax
127.0.0.1  YETI    11112    YETI test  Y  C-MOVE      No     No  Y   ExplicitLittleEndian
```

4. Reset Osirix

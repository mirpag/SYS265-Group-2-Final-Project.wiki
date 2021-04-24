1. Install the file services role on dfs1 & dfs2 via mgmt01 Add Roles & features
2. Using computer management via mgmt01 create 2 shared folders one on dfs1 named `dfs1-usr-folders` and another on dfs2 named `dfs2-usr-folders`, make sure authenticated users can read and write to the share
3. Make sure both of the folder work
4. Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01
5. Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01
6. Add DFS Replication server role to both DFS1 and DFS2 via MGMNT 01
7. Open the dfs management console on MGMNT01 and create a namespace called `dfs-usr-folders` on mgmt 01 and map it to `C:\DFSRoots\dfs-usr-folders`, be sure to make all users have read and write permissions
8. Add a new folder to the namespace called `dfs-usr-folders` and add both of the shares you created on `dfs01` and `dfs02`
9. After that go through thgf replication folder creation wizard being sure to add dfs01 and dfs01 to the replication group. Make dfs01 the primary member and select the full mesh topology.
10. You can now access the share via `\\group2.local\dfs-usr-folders\dfs-usr-folders`
















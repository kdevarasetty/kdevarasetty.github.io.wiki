# About ContainerInfo class

Class name: com.mapr.fs.cldb.proto.CLDBProto.ContainerInfo

ContainerInfo is an inner class of CLDBProto.

alias - cInfo

**How to get the ContainerInfo object?**

ContainerInfo cInfo = containersMap.containerLookup(cid);

**Get cid from cInfo**

int cid = cInfo.getContainerId();

**Servers from ContainerInfo**

com.mapr.fs.proto.Common$Server represents a Server

cInfo.getMServer() - returns Master

cInfo.getAServersList() - returns Active Servers

getIServersList() - Invalid Servers

getUServersList() - Unreachable Servers?
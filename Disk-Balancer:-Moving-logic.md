# Main method of interest:

ContainerReplicationManager.containerMove()

# Signature
public Server[] containerMove(int cid, int sizeMB, String spid,
      long serverId, DiskFullness minLevel, DiskFullness maxLevel,
      String destLocation, StringBuilder errMsg)


DiskFullness is a bin. So, minLevel and maxLevel give the method a way to choose.

Choose what? Choose the sp to move the container to.

## What cannot be moved?
KvStoreContainer cannot be moved

Checked using: ActiveContainersMap.isKvStoreContainer(cid)


Snapshot container cannot be moved

Checked using: Containers.isRWContainer(cid)


## Lookup ContainerInfo in ActiveContainersMap
ContainerInfo cInfo = containersMap.containerLookup(cid);

getContainerInfo() - calls native method: CldbNative.getContainerLocationInfo(cid)

## Prepare list of chosen and excluded servers for move
CLDBProto.Server

cInfo.getAServersList() - Alternate Servers

cInfo.getIServersList()

cInfo.getUServersList()

## for each server in the above 3 lists:
if server.getSpInfo().getSpId().equalsIgnoreCase(spid)

add to excluded servers list

else

add to chosen servers list


-> does server have only one sp?

for each server in AServersList:

if !server.getResync() && server.getEpoch() == cInfo.getLatestEpoch()

increment validReplicas count


-> server and container(info) hold epochs

## cinfo has:
alternate servers(AServers) count

master server -> cinfo.getMServer()

volumeId -> cinfo.getVolumeId()

# get volume properties:
volProp = volumeMap.getVolumeInfoInMemory(volumeId).getVolumeProperties();

int numReplica = volumeMap.getNumReplForContainer(cInfo, volProp);

check if over-replicated(validReplicas > numReplica)

## Container Placement Policy:
int type = conf.cldbContainerAllocSelectorAlgo()

* 0 :: auto, use RR for clusters with <= 100 nodes, use Random otherwise

* 1 :: use RR

* 2 :: use random

## if destLocation is not provided
destLocation = volProp.getTopology().getTopologyRestricted();

## Select destination server, ie., altServer
Server altServer = allocator.selectReplicaForRerepl(
          destLocation, cid, sizeMB, minLevel, maxLevel, true /*forBalancer*/,
          chosenServers, excludeServers, status,
          true /* allowSameRack */, true /* allowSameNode */, excludeServers.get(0));


resyncSrc - Server

choose based on replication chain or star

## Get FileServer from resyncSrc:
FileServer resyncSrcFs = topology.getFileServerFromId(resyncSrc.getServerId());

Validate resyncSrcFs

active?

limit on resyncs

Similarly, get altFs

FileServer altFs = topology.getFileServerFromId(altServer.getServerId());


## Get sps on altFs
List<String> sps = altFs.getStoragePools();

** don't know what this means

fsWorkAllocator.resetFileServerContainerWorkUnits(sps, cid);


ContainerInfo newCInfo = tableStore.createReplicas(cInfo, newServers, 
          volInfo.getFSVolumeProperties(), false /*isKvStore*/);

Op.createStaleContainer()

Op.apply()
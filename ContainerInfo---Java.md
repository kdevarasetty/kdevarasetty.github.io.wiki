javap -cp maprfs-5.2.1-mapr.jar com.mapr.fs.cldb.proto.CLDBProto.ContainerInfo

Compiled from "CLDBProto.java"

public final class com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo extends com.google.protobuf.GeneratedMessageLite 
implements com.mapr.fs.cldb.proto.CLDBProto$ContainerInfoOrBuilder {

  public static com.google.protobuf.Parser<com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo> PARSER;

  public static final int CONTAINERID_FIELD_NUMBER;

  public static final int VOLUMEID_FIELD_NUMBER;

  public static final int SNAPSHOTID_FIELD_NUMBER;

  public static final int LATESTEPOCH_FIELD_NUMBER;

  public static final int RWCONTAINERID_FIELD_NUMBER;

  public static final int RWVOLUMEID_FIELD_NUMBER;

  public static final int NAMECONTAINER_FIELD_NUMBER;

  public static final int MIRRORCONTAINER_FIELD_NUMBER;

  public static final int TYPE_FIELD_NUMBER;

  public static final int MSERVER_FIELD_NUMBER;

  public static final int ASERVERS_FIELD_NUMBER;

  public static final int ISERVERS_FIELD_NUMBER;

  public static final int USERVERS_FIELD_NUMBER;

  public static final int LOGICALSIZEMB_FIELD_NUMBER;

  public static final int CHAINSEQNUMBER_FIELD_NUMBER;

  public static final int OWNEDSIZEMB_FIELD_NUMBER;

  public static final int SHAREDSIZEMB_FIELD_NUMBER;

  public static final int FIXEDBYFSCK_FIELD_NUMBER;

  public static final int MTIME_FIELD_NUMBER;

  public static final int CHAINSIZEMB_FIELD_NUMBER;

  public static final int HASFORCEDMASTER_FIELD_NUMBER;

  public static final int NUMINUMUSED_FIELD_NUMBER;

  public static final int SALT_FIELD_NUMBER;

  public static final int CREATORCONTAINERID_FIELD_NUMBER;

  public static final int CREATORVOLUMEUUID_FIELD_NUMBER;

  public static final int USEACTUALCREATORID_FIELD_NUMBER;

  public static final int UNREACHABLESERVERS_FIELD_NUMBER;

  public static final int SNAPSHOTSOWNEDSIZE_FIELD_NUMBER;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo getDefaultInstance();

  public com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo getDefaultInstanceForType();

  public com.google.protobuf.Parser<com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo> getParserForType();

  public boolean hasContainerId();

  public int getContainerId();

  public boolean hasVolumeId();

  public int getVolumeId();

  public boolean hasSnapshotId();

  public int getSnapshotId();

  public boolean hasLatestEpoch();

  public int getLatestEpoch();

  public boolean hasRwContainerId();

  public int getRwContainerId();

  public boolean hasRwVolumeId();

  public int getRwVolumeId();

  public boolean hasNameContainer();

  public boolean getNameContainer();

  public boolean hasMirrorContainer();

  public int getMirrorContainer();

  public boolean hasType();

  public com.mapr.fs.proto.Common$ContainerReplType getType();

  public boolean hasMServer();

  public com.mapr.fs.proto.Common$Server getMServer();

  public java.util.List<com.mapr.fs.proto.Common$Server> getAServersList();

  public java.util.List<? extends com.mapr.fs.proto.Common$ServerOrBuilder> getAServersOrBuilderList();

  public int getAServersCount();

  public com.mapr.fs.proto.Common$Server getAServers(int);

  public com.mapr.fs.proto.Common$ServerOrBuilder getAServersOrBuilder(int);

  public java.util.List<com.mapr.fs.proto.Common$Server> getIServersList();

  public java.util.List<? extends com.mapr.fs.proto.Common$ServerOrBuilder> getIServersOrBuilderList();

  public int getIServersCount();

  public com.mapr.fs.proto.Common$Server getIServers(int);

  public com.mapr.fs.proto.Common$ServerOrBuilder getIServersOrBuilder(int);

  public java.util.List<com.mapr.fs.proto.Common$Server> getUServersList();

  public java.util.List<? extends com.mapr.fs.proto.Common$ServerOrBuilder> getUServersOrBuilderList();

  public int getUServersCount();

  public com.mapr.fs.proto.Common$Server getUServers(int);

  public com.mapr.fs.proto.Common$ServerOrBuilder getUServersOrBuilder(int);

  public boolean hasLogicalSizeMB();

  public int getLogicalSizeMB();

  public boolean hasChainSeqNumber();

  public long getChainSeqNumber();

  public boolean hasOwnedSizeMB();

  public int getOwnedSizeMB();

  public boolean hasSharedSizeMB();

  public int getSharedSizeMB();

  public boolean hasFixedByFsck();

  public boolean getFixedByFsck();

  public boolean hasMtime();

  public long getMtime();

  public boolean hasChainSizeMB();

  public int getChainSizeMB();

  public boolean hasHasForcedMaster();

  public boolean getHasForcedMaster();

  public boolean hasNumInumUsed();

  public long getNumInumUsed();

  public boolean hasSalt();

  public com.google.protobuf.ByteString getSalt();

  public boolean hasCreatorContainerId();

  public int getCreatorContainerId();

  public boolean hasCreatorVolumeUuid();

  public com.mapr.fs.proto.Common$GuidMsg getCreatorVolumeUuid();

  public boolean hasUseActualCreatorId();

  public boolean getUseActualCreatorId();

  public java.util.List<com.mapr.fs.proto.Common$Server> getUnreachableServersList();

  public java.util.List<? extends com.mapr.fs.proto.Common$ServerOrBuilder> getUnreachableServersOrBuilderList();

  public int getUnreachableServersCount();

  public com.mapr.fs.proto.Common$Server getUnreachableServers(int);

  public com.mapr.fs.proto.Common$ServerOrBuilder getUnreachableServersOrBuilder(int);

  public boolean hasSnapshotsOwnedSize();

  public int getSnapshotsOwnedSize();

  public final boolean isInitialized();

  public void writeTo(com.google.protobuf.CodedOutputStream) throws java.io.IOException;

  public int getSerializedSize();

  protected java.lang.Object writeReplace() throws java.io.ObjectStreamException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(com.google.protobuf.ByteString) throws 
com.google.protobuf.InvalidProtocolBufferException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(com.google.protobuf.ByteString, 
com.google.protobuf.ExtensionRegistryLite) throws com.google.protobuf.InvalidProtocolBufferException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(byte[]) throws 
com.google.protobuf.InvalidProtocolBufferException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(byte[], 
com.google.protobuf.ExtensionRegistryLite) throws com.google.protobuf.InvalidProtocolBufferException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(java.io.InputStream) throws 
java.io.IOException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(java.io.InputStream, 
com.google.protobuf.ExtensionRegistryLite) throws java.io.IOException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseDelimitedFrom(java.io.InputStream) throws 
java.io.IOException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseDelimitedFrom(java.io.InputStream, 
com.google.protobuf.ExtensionRegistryLite) throws java.io.IOException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(com.google.protobuf.CodedInputStream) 
throws java.io.IOException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo parseFrom(com.google.protobuf.CodedInputStream, 
com.google.protobuf.ExtensionRegistryLite) throws java.io.IOException;

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo$Builder newBuilder();

  public com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo$Builder newBuilderForType();

  public static com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo$Builder newBuilder(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo);

  public com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo$Builder toBuilder();

  public com.google.protobuf.MessageLite$Builder toBuilder();

  public com.google.protobuf.MessageLite$Builder newBuilderForType();

  public com.google.protobuf.MessageLite getDefaultInstanceForType();

  com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo(com.google.protobuf.CodedInputStream, com.google.protobuf.ExtensionRegistryLite, com.mapr.fs.cldb.proto.CLDBProto$1) throws com.google.protobuf.InvalidProtocolBufferException;

  com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo(com.google.protobuf.GeneratedMessageLite$Builder, 
com.mapr.fs.cldb.proto.CLDBProto$1);

  static int access$3902(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$4002(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$4102(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$4202(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$4302(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$4402(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static boolean access$4502(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, boolean);

  static int access$4602(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static com.mapr.fs.proto.Common$ContainerReplType access$4702(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, com.mapr.fs.proto.Common$ContainerReplType);

  static com.mapr.fs.proto.Common$Server access$4802(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, com.mapr.fs.proto.Common$Server);

  static java.util.List access$4902(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, java.util.List);

  static java.util.List access$5002(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, java.util.List);

  static java.util.List access$5102(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, java.util.List);

  static int access$5202(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static long access$5302(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, long);

  static int access$5402(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$5502(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static boolean access$5602(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, boolean);

  static long access$5702(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, long);

  static int access$5802(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static boolean access$5902(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, boolean);

  static long access$6002(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, long);

  static com.google.protobuf.ByteString access$6102(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, com.google.protobuf.ByteString);

  static int access$6202(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static com.mapr.fs.proto.Common$GuidMsg access$6302(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, com.mapr.fs.proto.Common$GuidMsg);

  static boolean access$6402(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, boolean);

  static java.util.List access$6502(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, java.util.List);

  static int access$6602(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static int access$6702(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo, int);

  static java.util.List access$4900(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo);

  static java.util.List access$5000(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo);

  static java.util.List access$5100(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo);

  static java.util.List access$6500(com.mapr.fs.cldb.proto.CLDBProto$ContainerInfo);

  static {};

}
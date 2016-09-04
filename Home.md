Welcome to the ignite wiki!

Logged in as: dr.who
Logs for container_1455892346017_5695_01_000036
About Apache Hadoop
ResourceManager

    RM Home 

NodeManager
Tools
	

SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/u01/hbase/tmp/nm-local-dir/usercache/hbase/filecache/929/spark-assembly-1.6.0-hadoop2.5.0-cdh5.3.0.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/u01/hbase/hadoop-2.5.0-cdh5.3.0/share/hadoop/common/lib/slf4j-log4j12-1.7.5.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.slf4j.impl.Log4jLoggerFactory]
16/09/05 05:27:20 INFO executor.CoarseGrainedExecutorBackend: Registered signal handlers for [TERM, HUP, INT]
16/09/05 05:27:22 INFO spark.SecurityManager: Changing view acls to: hbase
16/09/05 05:27:22 INFO spark.SecurityManager: Changing modify acls to: hbase
16/09/05 05:27:22 INFO spark.SecurityManager: SecurityManager: authentication disabled; ui acls disabled; users with view permissions: Set(hbase); users with modify permissions: Set(hbase)
16/09/05 05:27:22 INFO spark.SecurityManager: Changing view acls to: hbase
16/09/05 05:27:22 INFO spark.SecurityManager: Changing modify acls to: hbase
16/09/05 05:27:22 INFO spark.SecurityManager: SecurityManager: authentication disabled; ui acls disabled; users with view permissions: Set(hbase); users with modify permissions: Set(hbase)
16/09/05 05:27:23 INFO slf4j.Slf4jLogger: Slf4jLogger started
16/09/05 05:27:23 INFO Remoting: Starting remoting
16/09/05 05:27:23 INFO Remoting: Remoting started; listening on addresses :[akka.tcp://sparkExecutorActorSystem@yyyyy:49159]
16/09/05 05:27:23 INFO util.Utils: Successfully started service 'sparkExecutorActorSystem' on port 49159.
16/09/05 05:27:23 INFO storage.DiskBlockManager: Created local directory at /u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/blockmgr-abe32c33-5fc3-4b61-a21d-9ae0956dbf64
16/09/05 05:27:23 INFO storage.MemoryStore: MemoryStore started with capacity 6.8 GB
16/09/05 05:27:24 INFO executor.CoarseGrainedExecutorBackend: Connecting to driver: spark://CoarseGrainedScheduler@yyyyy:12957
16/09/05 05:27:24 INFO executor.CoarseGrainedExecutorBackend: Successfully registered with driver
16/09/05 05:27:24 INFO executor.Executor: Starting executor ID 9 on host xxxx
16/09/05 05:27:24 INFO util.Utils: Successfully started service 'org.apache.spark.network.netty.NettyBlockTransferService' on port 63742.
16/09/05 05:27:24 INFO netty.NettyBlockTransferService: Server created on 63742
16/09/05 05:27:24 INFO storage.BlockManagerMaster: Trying to register BlockManager
16/09/05 05:27:24 INFO storage.BlockManagerMaster: Registered BlockManager
16/09/05 05:27:28 INFO executor.CoarseGrainedExecutorBackend: Got assigned task 2407
16/09/05 05:27:28 INFO executor.CoarseGrainedExecutorBackend: Got assigned task 2415
16/09/05 05:27:28 INFO executor.CoarseGrainedExecutorBackend: Got assigned task 2423
16/09/05 05:27:28 INFO executor.CoarseGrainedExecutorBackend: Got assigned task 2427
16/09/05 05:27:28 INFO executor.Executor: Running task 12.0 in stage 18.0 (TID 2415)
16/09/05 05:27:28 INFO executor.Executor: Running task 29.0 in stage 18.0 (TID 2427)
16/09/05 05:27:28 INFO executor.Executor: Running task 23.0 in stage 18.0 (TID 2423)
16/09/05 05:27:28 INFO executor.Executor: Running task 2.0 in stage 18.0 (TID 2407)
16/09/05 05:27:28 INFO executor.Executor: Fetching http://yyyyy/jars/spark_zmqpull_engine867.jar with timestamp 1473024266488
16/09/05 05:27:29 INFO util.Utils: Fetching http://yyyyy/jars/spark_zmqpull_engine867.jar to /u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/spark-b08d84ea-c700-48ab-a06d-efd307717987/fetchFileTemp610032850664452327.tmp
16/09/05 05:27:31 INFO util.Utils: Copying /u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/spark-b08d84ea-c700-48ab-a06d-efd307717987/-4504382011473024266488_cache to /u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/container_1455892346017_5695_01_000036/./spark_zmqpull_engine867.jar
16/09/05 05:27:32 INFO executor.Executor: Adding file:/u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/container_1455892346017_5695_01_000036/./spark_zmqpull_engine867.jar to class loader
16/09/05 05:27:32 INFO spark.MapOutputTrackerWorker: Updating epoch to 1 and clearing cache
16/09/05 05:27:32 INFO broadcast.TorrentBroadcast: Started reading broadcast variable 18
16/09/05 05:27:32 INFO storage.MemoryStore: Block broadcast_18_piece0 stored as bytes in memory (estimated size 1784.0 B, free 1784.0 B)
16/09/05 05:27:32 INFO broadcast.TorrentBroadcast: Reading broadcast variable 18 took 116 ms
16/09/05 05:27:32 INFO storage.MemoryStore: Block broadcast_18 stored as values in memory (estimated size 1824.0 B, free 3.5 KB)
16/09/05 05:27:33 INFO xml.XmlBeanDefinitionReader: Loading XML bean definitions from URL [file:/u01/apache-ignite-fabric-1.6.0-bin/config/default-config.xml]
16/09/05 05:27:33 INFO xml.XmlBeanDefinitionReader: Loading XML bean definitions from URL [file:/u01/apache-ignite-fabric-1.6.0-bin/config/default-config.xml]
16/09/05 05:27:33 INFO xml.XmlBeanDefinitionReader: Loading XML bean definitions from URL [file:/u01/apache-ignite-fabric-1.6.0-bin/config/default-config.xml]
16/09/05 05:27:33 INFO xml.XmlBeanDefinitionReader: Loading XML bean definitions from URL [file:/u01/apache-ignite-fabric-1.6.0-bin/config/default-config.xml]
16/09/05 05:27:33 INFO support.GenericApplicationContext: Refreshing org.springframework.context.support.GenericApplicationContext@303c0028: startup date [Mon Sep 05 05:27:33 CST 2016]; root of context hierarchy
16/09/05 05:27:33 INFO support.GenericApplicationContext: Refreshing org.springframework.context.support.GenericApplicationContext@332e5ad5: startup date [Mon Sep 05 05:27:33 CST 2016]; root of context hierarchy
16/09/05 05:27:33 INFO support.GenericApplicationContext: Refreshing org.springframework.context.support.GenericApplicationContext@284d7033: startup date [Mon Sep 05 05:27:33 CST 2016]; root of context hierarchy
16/09/05 05:27:33 INFO support.GenericApplicationContext: Refreshing org.springframework.context.support.GenericApplicationContext@740138f0: startup date [Mon Sep 05 05:27:33 CST 2016]; root of context hierarchy
16/09/05 05:27:34 INFO internal.IgniteKernal: 

>>>    __________  ________________  
>>>   /  _/ ___/ |/ /  _/_  __/ __/  
>>>  _/ // (7 7    // /  / / / _/    
>>> /___/\___/_/|_/___/ /_/ /___/   
>>> 
>>> ver. 1.6.0#20160518-sha1:0b22c45b
>>> 2016 Copyright(C) Apache Software Foundation
>>> 
>>> Ignite documentation: http://ignite.apache.org

16/09/05 05:27:34 INFO internal.IgniteKernal: Config URL: n/a
16/09/05 05:27:34 INFO internal.IgniteKernal: Daemon mode: off
16/09/05 05:27:34 INFO internal.IgniteKernal: OS: Linux 2.6.32-220.23.2.ali878.el6.x86_64 amd64
16/09/05 05:27:34 INFO internal.IgniteKernal: OS user: hbase
16/09/05 05:27:34 INFO internal.IgniteKernal: Language runtime: Java Platform API Specification ver. 1.7
16/09/05 05:27:34 INFO internal.IgniteKernal: VM information: Java(TM) SE Runtime Environment 1.7.0_79-b15 Oracle Corporation OpenJDK (Alibaba) 64-Bit Server VM 24.79-b02-internal
16/09/05 05:27:34 INFO internal.IgniteKernal: VM total memory: 9.4GB
16/09/05 05:27:34 INFO internal.IgniteKernal: Remote Management [restart: off, REST: on, JMX (remote: off)]
16/09/05 05:27:34 INFO internal.IgniteKernal: IGNITE_HOME=null
16/09/05 05:27:34 INFO internal.IgniteKernal: VM arguments: [-XX:OnOutOfMemoryError=kill %p, -Xms10000m, -Xmx10000m, -XX:MaxPermSize=256M, -Djava.io.tmpdir=/u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/container_1455892346017_5695_01_000036/tmp, -Dspark.driver.port=12957, -Dspark.yarn.app.container.log.dir=/u01/hbase/hadoop-2.5.0-cdh5.3.0/logs/userlogs/application_1455892346017_5695/container_1455892346017_5695_01_000036, -XX:MaxPermSize=256m]
16/09/05 05:27:34 INFO internal.IgniteKernal: Configured caches ['ignite-marshaller-sys-cache', 'ignite-sys-cache', 'ignite-atomics-sys-cache', 'cacheName']
16/09/05 05:27:34 INFO internal.IgniteKernal: Non-loopback local IPs: yyyyy
16/09/05 05:27:34 INFO internal.IgniteKernal: Enabled local MACs: 283152A822B3
16/09/05 05:27:34 INFO plugin.IgnitePluginProcessor: Configured plugins:
16/09/05 05:27:34 INFO plugin.IgnitePluginProcessor:   ^-- None
16/09/05 05:27:34 INFO plugin.IgnitePluginProcessor: 
16/09/05 05:27:34 INFO tcp.TcpCommunicationSpi: IPC shared memory server endpoint started [port=48100, tokDir=/u01/hbase/tmp/nm-local-dir/usercache/hbase/appcache/application_1455892346017_5695/container_1455892346017_5695_01_000036/tmp/ignite/work/ipc/shmem/afb11543-e4f2-4c10-8611-2ffd45b64588-49415]
16/09/05 05:27:34 INFO tcp.TcpCommunicationSpi: Successfully bound shared memory communication to TCP port [port=48100, locHost=0.0.0.0/0.0.0.0]
16/09/05 05:27:34 INFO tcp.TcpCommunicationSpi: Successfully bound to TCP port [port=47100, locHost=0.0.0.0/0.0.0.0]
16/09/05 05:27:34 WARN noop.NoopCheckpointSpi: Checkpoints are disabled (to enable configure any GridCheckpointSpi implementation)
16/09/05 05:27:34 WARN collision.GridCollisionManager: Collision resolution is disabled (all jobs will be activated upon arrival).
16/09/05 05:27:34 WARN noop.NoopSwapSpaceSpi: Swap space is disabled. To enable use FileSwapSpaceSpi.
16/09/05 05:27:34 INFO internal.IgniteKernal: Security status [authentication=off, tls/ssl=off]
16/09/05 05:27:34 INFO tcp.GridTcpRestProtocol: Command protocol successfully started [name=TCP binary, host=0.0.0.0/0.0.0.0, port=11211]
16/09/05 05:27:35 INFO tcp.TcpDiscoverySpi: Successfully bound to TCP port [port=47500, localHost=0.0.0.0/0.0.0.0]
16/09/05 05:27:40 WARN tcp.TcpDiscoverySpi: Node has not been connected to topology and will repeat join process. Check remote nodes logs for possible error messages. Note that large topology may require significant time to start. Increase 'TcpDiscoverySpi.networkTimeout' configuration property if getting this message on the starting nodes [networkTimeout=5000]
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=ignite-marshaller-sys-cache, mode=REPLICATED]
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=embedCache, mode=PARTITIONED]
16/09/05 05:27:47 WARN cache.GridCacheEvictionManager: <globalBaselineCache> Evictions are not synchronized with other nodes in topology which provides 2x-3x better performance but may cause data inconsistency if cache store is not configured (consider changing 'evictSynchronized' configuration property).
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=globalBaselineCache, mode=PARTITIONED]
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=ignite-atomics-sys-cache, mode=PARTITIONED]
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=partitioned, mode=PARTITIONED]
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=ignite-sys-cache, mode=REPLICATED]
16/09/05 05:27:47 INFO cache.GridCacheProcessor: Started cache [name=cacheName, mode=PARTITIONED]
16/09/05 05:28:06 INFO discovery.GridDiscoveryManager: Added new node to topology: TcpDiscoveryNode [id=815a4928-614c-4fe4-a021-a0027ba87093, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy/yyyyy, /yyyyy, /127.0.0.1:47500], discPort=47500, order=330, intOrder=196, lastExchangeTime=1473024485170, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false]
16/09/05 05:28:06 INFO discovery.GridDiscoveryManager: Topology snapshot [ver=330, servers=61, clients=1, CPUs=1152, heap=610.0GB]
16/09/05 05:28:07 INFO discovery.GridDiscoveryManager: Added new node to topology: TcpDiscoveryNode [id=c5b13573-10e0-4dcb-bb41-931ba0523115, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy/yyyyy:47501, /yyyyy:47501, /127.0.0.1:47501], discPort=47501, order=331, intOrder=197, lastExchangeTime=1473024485190, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false]
16/09/05 05:28:07 INFO discovery.GridDiscoveryManager: Topology snapshot [ver=331, servers=62, clients=1, CPUs=1152, heap=620.0GB]
16/09/05 05:28:24 INFO storage.MemoryStore: Block input-5-1473024500000 stored as bytes in memory (estimated size 488.0 KB, free 491.6 KB)
16/09/05 05:28:27 WARN cache.GridCachePartitionExchangeManager: Failed to wait for initial partition map exchange. Possible reasons are: 
  ^-- Transactions in deadlock.
  ^-- Long running transactions (ignore if this is the case).
  ^-- Unreleased explicit locks.
16/09/05 05:28:36 INFO storage.MemoryStore: Block input-7-1473024512000 stored as bytes in memory (estimated size 454.6 KB, free 946.2 KB)
16/09/05 05:28:40 INFO storage.MemoryStore: Block input-8-1473024516000 stored as bytes in memory (estimated size 528.2 KB, free 1474.3 KB)
16/09/05 05:28:44 INFO storage.MemoryStore: Block input-4-1473024520000 stored as bytes in memory (estimated size 521.5 KB, free 1995.8 KB)
16/09/05 05:28:48 INFO storage.MemoryStore: Block input-4-1473024524000 stored as bytes in memory (estimated size 481.4 KB, free 2.4 MB)
16/09/05 05:28:52 INFO storage.MemoryStore: Block input-5-1473024528000 stored as bytes in memory (estimated size 554.9 KB, free 3.0 MB)
16/09/05 05:28:56 INFO storage.MemoryStore: Block input-1-1473024532000 stored as bytes in memory (estimated size 334.3 KB, free 3.3 MB)
16/09/05 05:28:56 INFO storage.MemoryStore: Block input-9-1473024532000 stored as bytes in memory (estimated size 528.2 KB, free 3.8 MB)
16/09/05 05:28:56 INFO cluster.GridUpdateNotifier: Update status is not available.
16/09/05 05:29:04 INFO storage.MemoryStore: Block input-5-1473024540000 stored as bytes in memory (estimated size 454.6 KB, free 4.2 MB)
16/09/05 05:29:04 INFO storage.MemoryStore: Block input-3-1473024540000 stored as bytes in memory (estimated size 514.8 KB, free 4.7 MB)
16/09/05 05:29:04 INFO storage.MemoryStore: Block input-6-1473024540000 stored as bytes in memory (estimated size 561.6 KB, free 5.3 MB)
16/09/05 05:29:07 WARN cache.GridCachePartitionExchangeManager: Still waiting for initial partition map exchange [fut=GridDhtPartitionsExchangeFuture [dummy=false, forcePreload=false, reassign=false, discoEvt=DiscoveryEvent [evtNode=TcpDiscoveryNode [id=afb11543-e4f2-4c10-8611-2ffd45b64588, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy/yyyyy:47500, /yyyyy:47500, /127.0.0.1:47500], discPort=47500, order=329, intOrder=195, lastExchangeTime=1473024547143, loc=true, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], topVer=329, nodeId8=afb11543, msg=null, type=NODE_JOINED, tstamp=1473024466843], crd=TcpDiscoveryNode [id=07a5fad8-e6b5-4450-b3c1-6a1da8c8f5fc, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy/yyyyy:47500, /yyyyy:47500, /127.0.0.1:47500], discPort=47500, order=1, intOrder=1, lastExchangeTime=1473024465947, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], exchId=GridDhtPartitionExchangeId [topVer=AffinityTopologyVersion [topVer=329, minorTopVer=0], nodeId=afb11543, evt=NODE_JOINED], added=false, initFut=GridFutureAdapter [resFlag=0, res=null, startTime=1473024467487, endTime=0, ignoreInterrupts=false, state=INIT], init=false, topSnapshot=null, lastVer=null, partReleaseFut=null, affChangeMsg=null, skipPreload=false, clientOnlyExchange=false, initTs=1473024467487, centralizedAff=false, evtLatch=0, remaining=[da684060-9ebe-4f02-9161-1d5fa983cf1a, 72d747b6-0d85-4a45-a16b-21789d99ffbe, 759d85fd-2588-41da-bcc0-78fd53b7dc6a, 4f877657-917f-4178-9703-2dca2c17747c, c073b93c-662e-4fb2-889d-cb3ef4642fe4, c6511436-ce56-47d2-b963-4e1b746cddda, eb29cfed-4438-4fa2-bbf1-452b11efe2d6, e1d67049-b37c-4709-aeed-ce88ee5609db, 69f168cb-d622-4572-8d6f-512179c6c074, 0833efc0-a8d5-43ce-8dfe-47516a88e1a5, ada0c7b5-6420-40c5-add0-c3eb1a898be9, 357f436e-45b3-4d64-b53f-6e4e0566bd3f, a78fcecc-9084-4115-8300-9150320d977d, 8d2b08df-1462-445b-9921-62bd4dce6776, e7fe1d66-8437-4c9b-83a3-b143b05a812e, 32b3fb45-5c93-418f-9037-b86bbfa820ce, 2aff88f2-05b5-44c2-8c8d-f66faba75cbc, 58242195-5719-4d8c-ba09-5d15bde2fc40, 6cf952ba-7c6d-427e-ba0a-d94e9b8df429, 07a5fad8-e6b5-4450-b3c1-6a1da8c8f5fc, 4593d78a-0cda-4a2a-8c92-07f2c7183ddb, e3e4fe28-8fa3-4b0d-9db5-6d5e6faef4e4, f7b88206-b05d-4178-b1bf-619cbec624b7, 06d2696b-4729-4fdb-ad23-174eda4a7535, 3521e98e-4045-46f3-931a-4c1637409cff, 07ff8bde-dfc0-4a3e-a113-5c2f883bb04f, 0765f6a8-16bc-44ef-8d8b-3bd4b208d4bd, 8be26645-c0aa-4d34-baa3-ecccb0e4a6af, d5bb3940-7337-40fc-8318-cc2c6c559d3c, 27992d98-71ed-4610-ab20-40ab32c0e628, eb8fe541-79ed-40fe-90ef-08074c3720db, 2441eb29-cd18-4fce-9050-2b286b3a6b7d, b4312d90-7769-4edc-bca7-3002a86d0877, 56c4b4a6-8f1d-463c-9e8f-bea0c99e9b5d, 010dc8d8-4398-4ced-9202-f79fc95fa884, 2d9db1df-480e-476c-baf0-8c8bbf1c969e, ed5b2eba-dd85-4c4a-b867-510f7d614ed6, 10ce38a3-56e6-45b3-8e36-4adb4b0e2d55, bc573a05-7ef6-4288-86a2-dbb87ba2423b, 6f4b804b-8a54-4136-aa89-42f72d88ccc3, 72431643-7c44-4fcb-b4f8-5d5297cfacb2, 7ad0d316-6448-4b82-a199-7786eda5aa54, 4610096d-dfb7-467a-b6cb-c804815848f5, e109371b-451d-46cc-b989-ec98053fcafb, a3130668-2446-47fc-9f33-9c8e8629a85e, 18488498-259c-4962-80fa-a87585f7769c, 39b8ca06-57e4-480e-8a45-2f192d0ca809, 25054ade-3e06-4b83-aa61-c3c95ff06877, 04e004f3-109f-403e-8ab9-9bb5f48658a0, 141f39ee-ba25-4f31-afa1-362c3e09467d, 98cca5d8-a1da-4440-83ed-895e206b921e, 609f1f22-2047-4319-8d35-b6b3eb13044f, 269ae554-e6f4-48e4-8d95-92bc8aaa367c, 6364cc14-f439-4ea5-a92f-41031fd3a3bb, fcbf4644-b94f-474f-be9b-7802891494ef, ea6863a7-ccc2-4b2a-8453-55eb68220c20, db3dd534-1af0-47f8-a9ea-144225c5078d, 1f944e20-516f-4479-bb84-7353afefcfc7, eab42af9-3481-4955-9ee6-8f2d08bc1aab], srvNodes=[TcpDiscoveryNode [id=07a5fad8-e6b5-4450-b3c1-6a1da8c8f5fc, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy/yyyyy:47500, /yyyyy:47500, /127.0.0.1:47500], discPort=47500, order=1, intOrder=1, lastExchangeTime=1473024465947, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], TcpDiscoveryNode [id=ed5b2eba-dd85-4c4a-b867-510f7d614ed6, addrs=[1yyyyy, 127.0.0.1], sockAddrs=[yyyyy/1yyyyy:47500, /1yyyyy:47500, /127.0.0.1:47500], discPort=47500, order=104, intOrder=53, lastExchangeTime=1473024465947, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], TcpDiscoveryNode [id=8d2b08df-1462-445b-9921-62bd4dce6776, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy:47500, /yyyyy:47500, /127.0.0.1:47500], discPort=47500, order=105, intOrder=54, lastExchangeTime=1473024465947, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], TcpDiscoveryNode [id=25054ade-3e06-4b83-aa61-c3c95ff06877, addrs=[yyyyy, 127.0.0.1], sockAddrs=[yyyyy/yyyyy:47500, /yyyyy:47500, /127.0.0.1:47500], discPort=47500, order=106, intOrder=55, lastExchangeTime=1473024465957, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], TcpDiscoveryNode [id=6cf952ba-7c6d-427e-ba0a-d94e9b8df429, addrs=[10.194.62.36, 127.0.0.1], sockAddrs=[yyyyy:47500, /10.194.62.36:47500, /127.0.0.1:47500], discPort=47500, order=107, intOrder=56, lastExchangeTime=1473024465957, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], TcpDiscoveryNode [id=d5bb3940-7337-40fc-8318-cc2c6c559d3c, addrs=[10.194.70.48, 127.0.0.1], sockAddrs=[yyyyy:47500, /10.194.70.48:47500, /127.0.0.1:47500], discPort=47500, order=108, intOrder=57, lastExchangeTime=1473024465967, loc=false, ver=1.6.0#20160518-sha1:0b22c45b, isClient=false], TcpDiscoveryNode [id=e7fe1d66-8437-4c9b-83a3-b143b05a812e, addrs=[10.194.54.48, 127.0.0.1], 
16/09/05 05:29:08 INFO storage.MemoryStore: Block input-9-1473024544000 stored as bytes in memory (estimated size 508.1 KB, free 5.8 MB)
16/09/05 05:29:12 INFO storage.MemoryStore: Block input-3-1473024548000 stored as bytes in memory (estimated size 434.6 KB, free 6.2 MB)
16/09/05 05:29:12 INFO storage.MemoryStore: Block input-1-1473024548000 stored as bytes in memory (estimated size 481.4 KB, free 6.7 MB)
16/09/05 05:29:12 INFO storage.MemoryStore: Block input-8-1473024548000 stored as bytes in memory (estimated size 561.6 KB, free 7.2 MB)
16/09/05 05:29:16 INFO storage.MemoryStore: Block input-3-1473024552000 stored as bytes in memory (estimated size 387.8 KB, free 7.6 MB)
16/09/05 05:29:20 INFO storage.MemoryStore: Block input-7-1473024556000 stored as bytes in memory (estimated size 481.4 KB, free 8.1 MB)
16/09/05 05:29:24 INFO storage.MemoryStore: Block input-7-1473024560000 stored as bytes in memory (estimated size 528.2 KB, free 8.6 MB)
16/09/05 05:29:24 INFO storage.MemoryStore: Block input-9-1473024560000 stored as bytes in memory (estimated size 461.3 KB, free 9.1 MB)
16/09/05 05:29:28 INFO storage.MemoryStore: Block input-3-1473024564000 stored as bytes in memory (estimated size 461.3 KB, free 9.5 MB)
16/09/05 05:29:44 INFO storage.MemoryStore: Block input-2-1473024580000 stored as bytes in memory (estimated size 474.7 KB, free 10.0 MB)

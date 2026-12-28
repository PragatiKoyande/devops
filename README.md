D:\pragati\HELM_LATEST_26082026>k get cm debezium-server-config -n backend -o yaml
apiVersion: v1
data:
  application.properties: |
    debezium.source.connector.class=io.debezium.connector.oracle.OracleConnector
    debezium.source.tasks.max=1

    debezium.source.database.hostname=10.177.103.192
    debezium.source.database.port=1523
    debezium.source.database.user=c##debezium
    debezium.source.database.password=Debe#123
    debezium.source.database.dbname=fincorepdb1
    debezium.source.database.pdb.name=fincorepdb1
    debezium.source.database.server.name=fincorepdb1

    debezium.source.topic.prefix=fincore
    debezium.source.table.include.list=fincore.NOTIFICATIONS,fincore.USER_ROLES,fincore.PROCESS_STATUS,fincore.PERMISSIONS,fincore.ROLE_PERMISSIONS

    debezium.source.decimal.handling.mode=string
    debezium.source.database.connection.adapter=logminer

    debezium.source.schema.history.internal.kafka.bootstrap.servers=kafka.backend.svc.cluster.local:9092
    debezium.source.schema.history.internal.kafka.topic=schema-changes.oracle

    debezium.source.log.mining.strategy=online_catalog
    debezium.source.log.mining.continuous.mine=false
    debezium.source.log.mining.batch.size.default=50000
    debezium.source.log.mining.batch.size.max=100000
    debezium.source.log.mining.sleep.time.default=50
    debezium.source.log.mining.sleep.time.max=2000

    debezium.source.heartbeat.interval.ms=2000
    debezium.source.heartbeat.topics.prefix=heartbeat

    debezium.sink.type=kafka
    debezium.sink.kafka.producer.bootstrap.servers=kafka.backend.svc.cluster.local:9092
    debezium.sink.kafka.key.serializer=org.apache.kafka.common.serialization.StringSerializer
    debezium.sink.kafka.value.serializer=org.apache.kafka.common.serialization.StringSerializer
    debezium.sink.kafka.producer.key.serializer=org.apache.kafka.common.serialization.StringSerializer
    debezium.sink.kafka.producer.value.serializer=org.apache.kafka.common.serialization.StringSerializer

    debezium.format.key=json
    debezium.format.value=json

    debezium.source.snapshot.mode=initial

    debezium.source.offset.storage.file.filename=/debezium/data/offsets.dat
    debezium.source.offset.flush.interval.ms=60000

    quarkus.log.level=INFO
    quarkus.log.console.json=false
    quarkus.log.console.format=%d{yyyy-MM-dd HH:mm:ss} %-5p [%c] (%t) %s%e%n
kind: ConfigMap
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"application.properties":"debezium.source.connector.class=io.debezium.connector.oracle.OracleConnector\ndebezium.source.tasks.max=1\n\ndebezium.source.database.hostname=10.177.103.192\ndebezium.source.database.port=1523\ndebezium.source.database.user=c##debezium\ndebezium.source.database.password=Debe#123\ndebezium.source.database.dbname=fincorepdb1\ndebezium.source.database.pdb.name=fincorepdb1\ndebezium.source.database.server.name=fincorepdb1\n\ndebezium.source.topic.prefix=fincore\ndebezium.source.table.include.list=fincore.NOTIFICATIONS,fincore.USER_ROLES,fincore.PROCESS_STATUS,fincore.PERMISSIONS,fincore.ROLE_PERMISSIONS\n\ndebezium.source.decimal.handling.mode=string\ndebezium.source.database.connection.adapter=logminer\n\ndebezium.source.schema.history.internal.kafka.bootstrap.servers=kafka.backend.svc.cluster.local:9092\ndebezium.source.schema.history.internal.kafka.topic=schema-changes.oracle\n\ndebezium.source.log.mining.strategy=online_catalog\ndebezium.source.log.mining.continuous.mine=false\ndebezium.source.log.mining.batch.size.default=50000\ndebezium.source.log.mining.batch.size.max=100000\ndebezium.source.log.mining.sleep.time.default=50\ndebezium.source.log.mining.sleep.time.max=2000\n\ndebezium.source.heartbeat.interval.ms=2000\ndebezium.source.heartbeat.topics.prefix=heartbeat\n\ndebezium.sink.type=kafka\ndebezium.sink.kafka.producer.bootstrap.servers=kafka.backend.svc.cluster.local:9092\ndebezium.sink.kafka.key.serializer=org.apache.kafka.common.serialization.StringSerializer\ndebezium.sink.kafka.value.serializer=org.apache.kafka.common.serialization.StringSerializer\ndebezium.sink.kafka.producer.key.serializer=org.apache.kafka.common.serialization.StringSerializer\ndebezium.sink.kafka.producer.value.serializer=org.apache.kafka.common.serialization.StringSerializer\n\ndebezium.format.key=json\ndebezium.format.value=json\n\ndebezium.source.offset.storage.file.filename=/debezium/data/offsets.dat\ndebezium.source.offset.flush.interval.ms=60000\n\nquarkus.log.level=INFO\nquarkus.log.console.json=false\nquarkus.log.console.format=%d{yyyy-MM-dd HH:mm:ss} %-5p [%c] (%t) %s%e%n\n"},"kind":"ConfigMap","metadata":{"annotations":{},"name":"debezium-server-config","namespace":"backend"}}
  creationTimestamp: "2026-07-16T11:26:34Z"
  name: debezium-server-config
  namespace: backend
  resourceVersion: "203364839"
  uid: c5a2f918-08f3-4fe3-96f4-c151b4aa6027

D:\pragati\HELM_LATEST_26082026>k get pvc debezium-pvc -n backend -o wide
NAME           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE    VOLUMEMODE
debezium-pvc   Bound    pvc-b6a2575d-a8d7-4f5f-8f93-a294e56117ec   50Gi       RWO            h06-vks-sp-6   <unset>                 101d   Filesystem

D:\pragati\HELM_LATEST_26082026>kgp
NAME                                          READY   STATUS             RESTARTS          AGE
apache-druid-5f8495d976-4455l                 2/2     Running            0                 2d23h
common-master-deployment-5d4f7fb7d6-ztd4c     1/1     Running            0                 2d23h
common-request-deployment-68fc5b7657-jdl86    1/1     Running            0                 2d23h
communication-deployment-5f8f9d777f-prs8z     1/1     Running            0                 2d23h
dashboard-deployment-856bcb4d6d-rskcv         1/1     Running            0                 2d23h
debezium-server-d997cb988-52mfs               0/1     CrashLoopBackOff   820 (3m24s ago)   2d23h
enquiry-deployment-857d7865cb-g8p42           1/1     Running            0                 2d23h
kafka-0                                       1/1     Running            0                 2d23h
login-deployment-84c7c944b7-hlc2j             1/1     Running            0                 2d23h
process-status-deployment-b79d4f8cc-sk62m     1/1     Running            0                 2d23h
redis-deployment-5679fdc97d-r2bl7             1/1     Running            0                 2d23h
report-builder-deployment-7b5d4fd6c-t6584     1/1     Running            0                 2d23h
report-deployment-748c5d5fc4-zszfw            1/1     Running            1 (2d23h ago)     2d23h
template-config-deployment-7cfd5f6999-dg6wc   1/1     Running            0                 2d23h
transactions-deployment-648bcff98c-sm9mh      1/1     Running            0                 2d23h
user-deployment-5cf9c897b8-nwwr6              1/1     Running            0                 2d23h
voucher-deployment-59dd4f496d-f4khz           1/1     Running            0                 2d23h
voucher-enquiry-deployment-7f9c6ff855-jbg4s   1/1     Running            0                 2d23h

D:\pragati\HELM_LATEST_26082026>k logs debezium-server-d997cb988-52mfs -n backend --previous
       __       __                 _
  ____/ /___   / /_   ___  ____   (_)__  __ ____ ___
 / __  // _ \ / __ \ / _ \/_  /  / // / / // __ `__ \
/ /_/ //  __// /_/ //  __/ / /_ / // /_/ // / / / / /
\__,_/ \___//_.___/ \___/ /___//_/ \__,_//_/ /_/ /_/



                      Powered by Quarkus 3.2.10.Final
2026-12-28 05:33:38 INFO  [io.debezium.server.BaseChangeConsumer] (main) Using 'io.debezium.server.BaseChangeConsumer$$Lambda$232/0x000000084030bc40@716e431d' stream name mapper
2026-12-28 05:33:38 INFO  [org.apache.kafka.clients.producer.ProducerConfig] (main) ProducerConfig values:
        acks = -1
        auto.include.jmx.reporter = true
        batch.size = 16384
        bootstrap.servers = [kafka.backend.svc.cluster.local:9092]
        buffer.memory = 33554432
        client.dns.lookup = use_all_dns_ips
        client.id = producer-1
        compression.type = none
        connections.max.idle.ms = 540000
        delivery.timeout.ms = 120000
        enable.idempotence = true
        interceptor.classes = []
        key.serializer = class org.apache.kafka.common.serialization.StringSerializer
        linger.ms = 0
        max.block.ms = 60000
        max.in.flight.requests.per.connection = 5
        max.request.size = 1048576
        metadata.max.age.ms = 300000
        metadata.max.idle.ms = 300000
        metric.reporters = []
        metrics.num.samples = 2
        metrics.recording.level = INFO
        metrics.sample.window.ms = 30000
        partitioner.adaptive.partitioning.enable = true
        partitioner.availability.timeout.ms = 0
        partitioner.class = null
        partitioner.ignore.keys = false
        receive.buffer.bytes = 32768
        reconnect.backoff.max.ms = 1000
        reconnect.backoff.ms = 50
        request.timeout.ms = 30000
        retries = 2147483647
        retry.backoff.ms = 100
        sasl.client.callback.handler.class = null
        sasl.jaas.config = null
        sasl.kerberos.kinit.cmd = /usr/bin/kinit
        sasl.kerberos.min.time.before.relogin = 60000
        sasl.kerberos.service.name = null
        sasl.kerberos.ticket.renew.jitter = 0.05
        sasl.kerberos.ticket.renew.window.factor = 0.8
        sasl.login.callback.handler.class = null
        sasl.login.class = null
        sasl.login.connect.timeout.ms = null
        sasl.login.read.timeout.ms = null
        sasl.login.refresh.buffer.seconds = 300
        sasl.login.refresh.min.period.seconds = 60
        sasl.login.refresh.window.factor = 0.8
        sasl.login.refresh.window.jitter = 0.05
        sasl.login.retry.backoff.max.ms = 10000
        sasl.login.retry.backoff.ms = 100
        sasl.mechanism = GSSAPI
        sasl.oauthbearer.clock.skew.seconds = 30
        sasl.oauthbearer.expected.audience = null
        sasl.oauthbearer.expected.issuer = null
        sasl.oauthbearer.jwks.endpoint.refresh.ms = 3600000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.max.ms = 10000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.ms = 100
        sasl.oauthbearer.jwks.endpoint.url = null
        sasl.oauthbearer.scope.claim.name = scope
        sasl.oauthbearer.sub.claim.name = sub
        sasl.oauthbearer.token.endpoint.url = null
        security.protocol = PLAINTEXT
        security.providers = null
        send.buffer.bytes = 131072
        socket.connection.setup.timeout.max.ms = 30000
        socket.connection.setup.timeout.ms = 10000
        ssl.cipher.suites = null
        ssl.enabled.protocols = [TLSv1.2, TLSv1.3]
        ssl.endpoint.identification.algorithm = https
        ssl.engine.factory.class = null
        ssl.key.password = null
        ssl.keymanager.algorithm = SunX509
        ssl.keystore.certificate.chain = null
        ssl.keystore.key = null
        ssl.keystore.location = null
        ssl.keystore.password = null
        ssl.keystore.type = JKS
        ssl.protocol = TLSv1.3
        ssl.provider = null
        ssl.secure.random.implementation = null
        ssl.trustmanager.algorithm = PKIX
        ssl.truststore.certificates = null
        ssl.truststore.location = null
        ssl.truststore.password = null
        ssl.truststore.type = JKS
        transaction.timeout.ms = 60000
        transactional.id = null
        value.serializer = class org.apache.kafka.common.serialization.StringSerializer

2026-12-28 05:33:38 INFO  [org.apache.kafka.clients.producer.KafkaProducer] (main) [Producer clientId=producer-1] Instantiated an idempotent producer.
2026-12-28 05:33:38 INFO  [org.apache.kafka.common.utils.AppInfoParser] (main) Kafka version: 3.6.1
2026-12-28 05:33:38 INFO  [org.apache.kafka.common.utils.AppInfoParser] (main) Kafka commitId: 5e3c2b738d253ff5
2026-12-28 05:33:38 INFO  [org.apache.kafka.common.utils.AppInfoParser] (main) Kafka startTimeMs: 1798436018901
2026-12-28 05:33:38 INFO  [io.debezium.server.kafka.KafkaChangeConsumer] (main) consumer started...
2026-12-28 05:33:38 INFO  [io.debezium.server.DebeziumServer] (main) Consumer 'io.debezium.server.kafka.KafkaChangeConsumer' instantiated
2026-12-28 05:33:38 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = key
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = false

2026-12-28 05:33:38 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = value
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = false

2026-12-28 05:33:38 INFO  [io.debezium.embedded.EmbeddedEngine$EmbeddedConfig] (main) EmbeddedConfig values:
        access.control.allow.methods =
        access.control.allow.origin =
        admin.listeners = null
        auto.include.jmx.reporter = true
        bootstrap.servers = [localhost:9092]
        client.dns.lookup = use_all_dns_ips
        config.providers = []
        connector.client.config.override.policy = All
        header.converter = class org.apache.kafka.connect.storage.SimpleHeaderConverter
        key.converter = class org.apache.kafka.connect.json.JsonConverter
        listeners = [http://:8083]
        metric.reporters = []
        metrics.num.samples = 2
        metrics.recording.level = INFO
        metrics.sample.window.ms = 30000
        offset.flush.interval.ms = 60000
        offset.flush.timeout.ms = 5000
        offset.storage.file.filename = /debezium/data/offsets.dat
        offset.storage.partitions = null
        offset.storage.replication.factor = null
        offset.storage.topic =
        plugin.discovery = hybrid_warn
        plugin.path = null
        response.http.headers.config =
        rest.advertised.host.name = null
        rest.advertised.listener = null
        rest.advertised.port = null
        rest.extension.classes = []
        ssl.cipher.suites = null
        ssl.client.auth = none
        ssl.enabled.protocols = [TLSv1.2, TLSv1.3]
        ssl.endpoint.identification.algorithm = https
        ssl.engine.factory.class = null
        ssl.key.password = null
        ssl.keymanager.algorithm = SunX509
        ssl.keystore.certificate.chain = null
        ssl.keystore.key = null
        ssl.keystore.location = null
        ssl.keystore.password = null
        ssl.keystore.type = JKS
        ssl.protocol = TLSv1.3
        ssl.provider = null
        ssl.secure.random.implementation = null
        ssl.trustmanager.algorithm = PKIX
        ssl.truststore.certificates = null
        ssl.truststore.location = null
        ssl.truststore.password = null
        ssl.truststore.type = JKS
        task.shutdown.graceful.timeout.ms = 5000
        topic.creation.enable = true
        topic.tracking.allow.reset = true
        topic.tracking.enable = true
        value.converter = class org.apache.kafka.connect.json.JsonConverter

2026-12-28 05:33:38 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = key
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = true

2026-12-28 05:33:38 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = value
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = true

2026-12-28 05:33:38 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = header
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = true

2026-12-28 05:33:38 INFO  [io.debezium.server.DebeziumServer] (main) Engine executor started
2026-12-28 05:33:39 INFO  [io.debezium.config.CommonConnectorConfig] (pool-7-thread-1) Loading the custom source info struct maker plugin: io.debezium.connector.oracle.OracleSourceInfoStructMaker
2026-12-28 05:33:39 INFO  [io.quarkus] (main) debezium-server-dist 2.5.4.Final on JVM (powered by Quarkus 3.2.10.Final) started in 2.240s. Listening on: http://0.0.0.0:8080
2026-12-28 05:33:39 INFO  [io.quarkus] (main) Profile prod activated.
2026-12-28 05:33:39 INFO  [io.quarkus] (main) Installed features: [cdi, kubernetes-client, resteasy-jackson, smallrye-context-propagation, smallrye-health, vertx]
2026-12-28 05:33:39 INFO  [org.apache.kafka.clients.Metadata] (kafka-producer-network-thread | producer-1) [Producer clientId=producer-1] Cluster ID: jgQjUybBSACbAFjwpKFQiA
2026-12-28 05:33:39 INFO  [org.apache.kafka.clients.producer.internals.TransactionManager] (kafka-producer-network-thread | producer-1) [Producer clientId=producer-1] ProducerId set to 4820 with epoch 0
2026-12-28 05:33:39 INFO  [io.debezium.connector.oracle.OracleConnection] (pool-7-thread-1) Database Version: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0
2026-12-28 05:33:39 INFO  [io.debezium.jdbc.JdbcConnection] (pool-8-thread-1) Connection gracefully closed
2026-12-28 05:33:39 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (pool-7-thread-1) JsonConverterConfig values:
        converter.type = key
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = false

2026-12-28 05:33:39 INFO  [org.apache.kafka.connect.storage.FileOffsetBackingStore] (pool-7-thread-1) Starting FileOffsetBackingStore with file /debezium/data/offsets.dat
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1) Starting OracleConnectorTask with configuration:
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    connector.class = io.debezium.connector.oracle.OracleConnector
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    heartbeat.topics.prefix = heartbeat
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    errors.retry.delay.initial.ms = 300
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    key.converter = org.apache.kafka.connect.json.JsonConverter
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.dbname = fincorepdb1
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.user = c##debezium
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    header.converter.key = json
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage = org.apache.kafka.connect.storage.FileOffsetBackingStore
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.bootstrap.servers = kafka.backend.svc.cluster.local:9092
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    heartbeat.interval.ms = 2000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.producer.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    errors.max.retries = -1
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.password = ********
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    name = kafka
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    snapshot.mode = initial
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    tasks.max = 1
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.strategy = online_catalog
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.producer.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    topic.prefix = fincore
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    decimal.handling.mode = string
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.file.filename = /debezium/data/offsets.dat
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.topic = schema-changes.oracle
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.continuous.mine = false
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.sleep.time.max = 2000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.sleep.time.default = 50
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    value.converter = org.apache.kafka.connect.json.JsonConverter
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.producer.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.producer.bootstrap.servers = kafka.backend.svc.cluster.local:9092
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    header.converter.value = json
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.batch.size.max = 100000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.pdb.name = fincorepdb1
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.connection.adapter = logminer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    key.converter.value = json
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.server.name = fincorepdb1
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.flush.timeout.ms = 5000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    errors.retry.delay.max.ms = 10000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    value.converter.value = json
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.port = 1523
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.flush.interval.ms = 60000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.producer.bootstrap.servers = kafka.backend.svc.cluster.local:9092
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.hostname = 10.177.103.192
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.batch.size.default = 50000
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    table.include.list = fincore.NOTIFICATIONS,fincore.USER_ROLES,fincore.PROCESS_STATUS,fincore.PERMISSIONS,fincore.ROLE_PERMISSIONS
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    value.converter.key = json
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.producer.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    key.converter.key = json
2026-12-28 05:33:39 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-12-28 05:33:39 INFO  [io.debezium.config.CommonConnectorConfig] (pool-7-thread-1) Loading the custom source info struct maker plugin: io.debezium.connector.oracle.OracleSourceInfoStructMaker
2026-12-28 05:33:39 INFO  [io.debezium.config.CommonConnectorConfig] (pool-7-thread-1) Loading the custom topic naming strategy plugin: io.debezium.schema.SchemaTopicNamingStrategy
2026-12-28 05:33:40 INFO  [io.debezium.connector.oracle.OracleConnection] (pool-7-thread-1) Database Version: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0
2026-12-28 05:33:40 INFO  [io.debezium.storage.kafka.history.KafkaSchemaHistory] (pool-7-thread-1) KafkaSchemaHistory Consumer config: {key.deserializer=org.apache.kafka.common.serialization.StringDeserializer, value.deserializer=org.apache.kafka.common.serialization.StringDeserializer, enable.auto.commit=false, group.id=fincore-schemahistory, bootstrap.servers=kafka.backend.svc.cluster.local:9092, fetch.min.bytes=1, session.timeout.ms=10000, auto.offset.reset=earliest, client.id=fincore-schemahistory}
2026-12-28 05:33:40 INFO  [io.debezium.storage.kafka.history.KafkaSchemaHistory] (pool-7-thread-1) KafkaSchemaHistory Producer config: {retries=1, value.serializer=org.apache.kafka.common.serialization.StringSerializer, acks=1, batch.size=32768, max.block.ms=10000, bootstrap.servers=kafka.backend.svc.cluster.local:9092, buffer.memory=1048576, key.serializer=org.apache.kafka.common.serialization.StringSerializer, client.id=fincore-schemahistory, linger.ms=0}
2026-12-28 05:33:40 INFO  [io.debezium.util.Threads] (pool-7-thread-1) Requested thread factory for connector OracleConnector, id = fincore named = db-history-config-check
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.producer.ProducerConfig] (pool-7-thread-1) Idempotence will be disabled because acks is set to 1, not set to 'all'.
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.producer.ProducerConfig] (pool-7-thread-1) ProducerConfig values:
        acks = 1
        auto.include.jmx.reporter = true
        batch.size = 32768
        bootstrap.servers = [kafka.backend.svc.cluster.local:9092]
        buffer.memory = 1048576
        client.dns.lookup = use_all_dns_ips
        client.id = fincore-schemahistory
        compression.type = none
        connections.max.idle.ms = 540000
        delivery.timeout.ms = 120000
        enable.idempotence = false
        interceptor.classes = []
        key.serializer = class org.apache.kafka.common.serialization.StringSerializer
        linger.ms = 0
        max.block.ms = 10000
        max.in.flight.requests.per.connection = 5
        max.request.size = 1048576
        metadata.max.age.ms = 300000
        metadata.max.idle.ms = 300000
        metric.reporters = []
        metrics.num.samples = 2
        metrics.recording.level = INFO
        metrics.sample.window.ms = 30000
        partitioner.adaptive.partitioning.enable = true
        partitioner.availability.timeout.ms = 0
        partitioner.class = null
        partitioner.ignore.keys = false
        receive.buffer.bytes = 32768
        reconnect.backoff.max.ms = 1000
        reconnect.backoff.ms = 50
        request.timeout.ms = 30000
        retries = 1
        retry.backoff.ms = 100
        sasl.client.callback.handler.class = null
        sasl.jaas.config = null
        sasl.kerberos.kinit.cmd = /usr/bin/kinit
        sasl.kerberos.min.time.before.relogin = 60000
        sasl.kerberos.service.name = null
        sasl.kerberos.ticket.renew.jitter = 0.05
        sasl.kerberos.ticket.renew.window.factor = 0.8
        sasl.login.callback.handler.class = null
        sasl.login.class = null
        sasl.login.connect.timeout.ms = null
        sasl.login.read.timeout.ms = null
        sasl.login.refresh.buffer.seconds = 300
        sasl.login.refresh.min.period.seconds = 60
        sasl.login.refresh.window.factor = 0.8
        sasl.login.refresh.window.jitter = 0.05
        sasl.login.retry.backoff.max.ms = 10000
        sasl.login.retry.backoff.ms = 100
        sasl.mechanism = GSSAPI
        sasl.oauthbearer.clock.skew.seconds = 30
        sasl.oauthbearer.expected.audience = null
        sasl.oauthbearer.expected.issuer = null
        sasl.oauthbearer.jwks.endpoint.refresh.ms = 3600000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.max.ms = 10000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.ms = 100
        sasl.oauthbearer.jwks.endpoint.url = null
        sasl.oauthbearer.scope.claim.name = scope
        sasl.oauthbearer.sub.claim.name = sub
        sasl.oauthbearer.token.endpoint.url = null
        security.protocol = PLAINTEXT
        security.providers = null
        send.buffer.bytes = 131072
        socket.connection.setup.timeout.max.ms = 30000
        socket.connection.setup.timeout.ms = 10000
        ssl.cipher.suites = null
        ssl.enabled.protocols = [TLSv1.2, TLSv1.3]
        ssl.endpoint.identification.algorithm = https
        ssl.engine.factory.class = null
        ssl.key.password = null
        ssl.keymanager.algorithm = SunX509
        ssl.keystore.certificate.chain = null
        ssl.keystore.key = null
        ssl.keystore.location = null
        ssl.keystore.password = null
        ssl.keystore.type = JKS
        ssl.protocol = TLSv1.3
        ssl.provider = null
        ssl.secure.random.implementation = null
        ssl.trustmanager.algorithm = PKIX
        ssl.truststore.certificates = null
        ssl.truststore.location = null
        ssl.truststore.password = null
        ssl.truststore.type = JKS
        transaction.timeout.ms = 60000
        transactional.id = null
        value.serializer = class org.apache.kafka.common.serialization.StringSerializer

2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka version: 3.6.1
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka commitId: 5e3c2b738d253ff5
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka startTimeMs: 1798436020089
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.Metadata] (kafka-producer-network-thread | fincore-schemahistory) [Producer clientId=fincore-schemahistory] Cluster ID: jgQjUybBSACbAFjwpKFQiA
2026-12-28 05:33:40 INFO  [io.debezium.connector.oracle.OracleConnection] (pool-7-thread-1) Database Version: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0
2026-12-28 05:33:40 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1) Found previous partition offset OraclePartition [sourcePartition={server=fincore}]: {commit_scn=439489716:1:2b000500940b0000, transaction_id=null, snapshot_scn=393050951, scn=419818856}
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.consumer.ConsumerConfig] (pool-7-thread-1) ConsumerConfig values:
        allow.auto.create.topics = true
        auto.commit.interval.ms = 5000
        auto.include.jmx.reporter = true
        auto.offset.reset = earliest
        bootstrap.servers = [kafka.backend.svc.cluster.local:9092]
        check.crcs = true
        client.dns.lookup = use_all_dns_ips
        client.id = fincore-schemahistory
        client.rack =
        connections.max.idle.ms = 540000
        default.api.timeout.ms = 60000
        enable.auto.commit = false
        exclude.internal.topics = true
        fetch.max.bytes = 52428800
        fetch.max.wait.ms = 500
        fetch.min.bytes = 1
        group.id = fincore-schemahistory
        group.instance.id = null
        heartbeat.interval.ms = 3000
        interceptor.classes = []
        internal.leave.group.on.close = true
        internal.throw.on.fetch.stable.offset.unsupported = false
        isolation.level = read_uncommitted
        key.deserializer = class org.apache.kafka.common.serialization.StringDeserializer
        max.partition.fetch.bytes = 1048576
        max.poll.interval.ms = 300000
        max.poll.records = 500
        metadata.max.age.ms = 300000
        metric.reporters = []
        metrics.num.samples = 2
        metrics.recording.level = INFO
        metrics.sample.window.ms = 30000
        partition.assignment.strategy = [class org.apache.kafka.clients.consumer.RangeAssignor, class org.apache.kafka.clients.consumer.CooperativeStickyAssignor]
        receive.buffer.bytes = 65536
        reconnect.backoff.max.ms = 1000
        reconnect.backoff.ms = 50
        request.timeout.ms = 30000
        retry.backoff.ms = 100
        sasl.client.callback.handler.class = null
        sasl.jaas.config = null
        sasl.kerberos.kinit.cmd = /usr/bin/kinit
        sasl.kerberos.min.time.before.relogin = 60000
        sasl.kerberos.service.name = null
        sasl.kerberos.ticket.renew.jitter = 0.05
        sasl.kerberos.ticket.renew.window.factor = 0.8
        sasl.login.callback.handler.class = null
        sasl.login.class = null
        sasl.login.connect.timeout.ms = null
        sasl.login.read.timeout.ms = null
        sasl.login.refresh.buffer.seconds = 300
        sasl.login.refresh.min.period.seconds = 60
        sasl.login.refresh.window.factor = 0.8
        sasl.login.refresh.window.jitter = 0.05
        sasl.login.retry.backoff.max.ms = 10000
        sasl.login.retry.backoff.ms = 100
        sasl.mechanism = GSSAPI
        sasl.oauthbearer.clock.skew.seconds = 30
        sasl.oauthbearer.expected.audience = null
        sasl.oauthbearer.expected.issuer = null
        sasl.oauthbearer.jwks.endpoint.refresh.ms = 3600000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.max.ms = 10000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.ms = 100
        sasl.oauthbearer.jwks.endpoint.url = null
        sasl.oauthbearer.scope.claim.name = scope
        sasl.oauthbearer.sub.claim.name = sub
        sasl.oauthbearer.token.endpoint.url = null
        security.protocol = PLAINTEXT
        security.providers = null
        send.buffer.bytes = 131072
        session.timeout.ms = 10000
        socket.connection.setup.timeout.max.ms = 30000
        socket.connection.setup.timeout.ms = 10000
        ssl.cipher.suites = null
        ssl.enabled.protocols = [TLSv1.2, TLSv1.3]
        ssl.endpoint.identification.algorithm = https
        ssl.engine.factory.class = null
        ssl.key.password = null
        ssl.keymanager.algorithm = SunX509
        ssl.keystore.certificate.chain = null
        ssl.keystore.key = null
        ssl.keystore.location = null
        ssl.keystore.password = null
        ssl.keystore.type = JKS
        ssl.protocol = TLSv1.3
        ssl.provider = null
        ssl.secure.random.implementation = null
        ssl.trustmanager.algorithm = PKIX
        ssl.truststore.certificates = null
        ssl.truststore.location = null
        ssl.truststore.password = null
        ssl.truststore.type = JKS
        value.deserializer = class org.apache.kafka.common.serialization.StringDeserializer

2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka version: 3.6.1
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka commitId: 5e3c2b738d253ff5
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka startTimeMs: 1798436020282
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.Metadata] (pool-7-thread-1) [Consumer clientId=fincore-schemahistory, groupId=fincore-schemahistory] Cluster ID: jgQjUybBSACbAFjwpKFQiA
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.consumer.internals.ConsumerCoordinator] (pool-7-thread-1) [Consumer clientId=fincore-schemahistory, groupId=fincore-schemahistory] Resetting generation and member id due to: consumer pro-actively leaving the group
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.consumer.internals.ConsumerCoordinator] (pool-7-thread-1) [Consumer clientId=fincore-schemahistory, groupId=fincore-schemahistory] Request joining group due to: consumer pro-actively leaving the group
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.metrics.Metrics] (pool-7-thread-1) Metrics scheduler closed
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.metrics.Metrics] (pool-7-thread-1) Closing reporter org.apache.kafka.common.metrics.JmxReporter
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.metrics.Metrics] (pool-7-thread-1) Metrics reporters closed
2026-12-28 05:33:40 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) App info kafka.consumer for fincore-schemahistory unregistered
2026-12-28 05:33:40 INFO  [org.apache.kafka.clients.consumer.ConsumerConfig] (pool-7-thread-1) ConsumerConfig values:
        allow.auto.create.topics = true
        auto.commit.interval.ms = 5000
        auto.include.jmx.reporter = true
        auto.offset.reset = earliest
        bootstrap.servers = [kafka.backend.svc.cluster.local:9092]
        check.crcs = true
        client.dns.lookup = use_all_dns_ips
        client.id = fincore-schemahistory
        client.rack =
        connections.max.idle.ms = 540000
        default.api.timeout.ms = 60000
        enable.auto.commit = false
        exclude.internal.topics = true
        fetch.max.bytes = 52428800
        fetch.max.wait.ms = 500
        fetch.min.bytes = 1
        group.id = fincore-schemahistory
        group.instance.id = null
        heartbeat.interval.ms = 3000
        interceptor.classes = []
        internal.leave.group.on.close = true
        internal.throw.on.fetch.stable.offset.unsupported = false
        isolation.level = read_uncommitted
        key.deserializer = class org.apache.kafka.common.serialization.StringDeserializer
        max.partition.fetch.bytes = 1048576
        max.poll.interval.ms = 300000
        max.poll.records = 500
        metadata.max.age.ms = 300000
        metric.reporters = []
        metrics.num.samples = 2
        metrics.recording.level = INFO
        metrics.sample.window.ms = 30000
        partition.assignment.strategy = [class org.apache.kafka.clients.consumer.RangeAssignor, class org.apache.kafka.clients.consumer.CooperativeStickyAssignor]
        receive.buffer.bytes = 65536
        reconnect.backoff.max.ms = 1000
        reconnect.backoff.ms = 50
        request.timeout.ms = 30000
        retry.backoff.ms = 100
        sasl.client.callback.handler.class = null
        sasl.jaas.config = null
        sasl.kerberos.kinit.cmd = /usr/bin/kinit
        sasl.kerberos.min.time.before.relogin = 60000
        sasl.kerberos.service.name = null
        sasl.kerberos.ticket.renew.jitter = 0.05
        sasl.kerberos.ticket.renew.window.factor = 0.8
        sasl.login.callback.handler.class = null
        sasl.login.class = null
        sasl.login.connect.timeout.ms = null
        sasl.login.read.timeout.ms = null
        sasl.login.refresh.buffer.seconds = 300
        sasl.login.refresh.min.period.seconds = 60
        sasl.login.refresh.window.factor = 0.8
        sasl.login.refresh.window.jitter = 0.05
        sasl.login.retry.backoff.max.ms = 10000
        sasl.login.retry.backoff.ms = 100
        sasl.mechanism = GSSAPI
        sasl.oauthbearer.clock.skew.seconds = 30
        sasl.oauthbearer.expected.audience = null
        sasl.oauthbearer.expected.issuer = null
        sasl.oauthbearer.jwks.endpoint.refresh.ms = 3600000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.max.ms = 10000
        sasl.oauthbearer.jwks.endpoint.retry.backoff.ms = 100
        sasl.oauthbearer.jwks.endpoint.url = null
        sasl.oauthbearer.scope.claim.name = scope
        sasl.oauthbearer.sub.claim.name = sub
        sasl.oauthbearer.token.endpoint.url = null
        security.protocol = PLAINTEXT
        security.providers = null
        send.buffer.bytes = 131072
        session.timeout.ms = 10000
        socket.connection.setup.timeout.max.ms = 30000
        socket.connection.setup.timeout.ms = 10000
        ssl.cipher.suites = null
        ssl.enabled.protocols = [TLSv1.2, TLSv1.3]
        ssl.endpoint.identification.algorithm = https
        ssl.engine.factory.class = null
        ssl.key.password = null
        ssl.keymanager.algorithm = SunX509
        ssl.keystore.certificate.chain = null
        ssl.keystore.key = null
        ssl.keystore.location = null
        ssl.keystore.password = null
        ssl.keystore.type = JKS
        ssl.protocol = TLSv1.3
        ssl.provider = null
        ssl.secure.random.implementation = null
        ssl.trustmanager.algorithm = PKIX
        ssl.truststore.certificates = null
        ssl.truststore.location = null
        ssl.truststore.password = null
        ssl.truststore.type = JKS
        value.deserializer = class org.apache.kafka.common.serialization.StringDeserializer

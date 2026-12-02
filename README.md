[root@fcuatgateway ~]# k logs debezium-server-86c8fbbbcb-98bwg -f
       __       __                 _
  ____/ /___   / /_   ___  ____   (_)__  __ ____ ___
 / __  // _ \ / __ \ / _ \/_  /  / // / / // __ `__ \
/ /_/ //  __// /_/ //  __/ / /_ / // /_/ // / / / / /
\__,_/ \___//_.___/ \___/ /___//_/ \__,_//_/ /_/ /_/



                      Powered by Quarkus 3.2.10.Final
2026-11-26 12:42:23 INFO  [io.debezium.server.BaseChangeConsumer] (main) Using 'io.debezium.server.BaseChangeConsumer$$Lambda$232/0x000000084030bc40@716e431d' stream name mapper
2026-11-26 12:42:23 INFO  [org.apache.kafka.clients.producer.ProducerConfig] (main) ProducerConfig values:
        acks = -1
        auto.include.jmx.reporter = true
        batch.size = 16384
        bootstrap.servers = [kafka.uat-cbops1.svc.cluster.local:9092]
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

2026-11-26 12:42:23 INFO  [org.apache.kafka.clients.producer.KafkaProducer] (main) [Producer clientId=producer-1] Instantiated an idempotent producer.
2026-11-26 12:42:23 INFO  [org.apache.kafka.common.utils.AppInfoParser] (main) Kafka version: 3.6.1
2026-11-26 12:42:23 INFO  [org.apache.kafka.common.utils.AppInfoParser] (main) Kafka commitId: 5e3c2b738d253ff5
2026-11-26 12:42:23 INFO  [org.apache.kafka.common.utils.AppInfoParser] (main) Kafka startTimeMs: 1795696943713
2026-11-26 12:42:23 INFO  [io.debezium.server.kafka.KafkaChangeConsumer] (main) consumer started...
2026-11-26 12:42:23 INFO  [io.debezium.server.DebeziumServer] (main) Consumer 'io.debezium.server.kafka.KafkaChangeConsumer' instantiated
2026-11-26 12:42:23 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = key
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = false

2026-11-26 12:42:23 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = value
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = false

2026-11-26 12:42:23 INFO  [io.debezium.embedded.EmbeddedEngine$EmbeddedConfig] (main) EmbeddedConfig values:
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
        offset.storage.file.filename = /debezium/data/offsets_fresh_one.dat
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

2026-11-26 12:42:23 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = key
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = true

2026-11-26 12:42:23 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = value
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = true

2026-11-26 12:42:23 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (main) JsonConverterConfig values:
        converter.type = header
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = true

2026-11-26 12:42:23 INFO  [io.debezium.server.DebeziumServer] (main) Engine executor started
2026-11-26 12:42:24 INFO  [io.debezium.config.CommonConnectorConfig] (pool-7-thread-1) Loading the custom source info struct maker plugin: io.debezium.connector.oracle.OracleSourceInfoStructMaker
2026-11-26 12:42:24 INFO  [io.quarkus] (main) debezium-server-dist 2.5.4.Final on JVM (powered by Quarkus 3.2.10.Final) started in 2.132s. Listening on: http://0.0.0.0:8080
2026-11-26 12:42:24 INFO  [io.quarkus] (main) Profile prod activated.
2026-11-26 12:42:24 INFO  [io.quarkus] (main) Installed features: [cdi, kubernetes-client, resteasy-jackson, smallrye-context-propagation, smallrye-health, vertx]
2026-11-26 12:42:24 INFO  [org.apache.kafka.clients.Metadata] (kafka-producer-network-thread | producer-1) [Producer clientId=producer-1] Cluster ID: jgQjUybBSACbAFjwpKFQiA
2026-11-26 12:42:24 INFO  [org.apache.kafka.clients.producer.internals.TransactionManager] (kafka-producer-network-thread | producer-1) [Producer clientId=producer-1] ProducerId set to 20012 with epoch 0
2026-11-26 12:42:24 INFO  [io.debezium.connector.oracle.OracleConnection] (pool-7-thread-1) Database Version: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0
2026-11-26 12:42:24 INFO  [io.debezium.jdbc.JdbcConnection] (pool-8-thread-1) Connection gracefully closed
2026-11-26 12:42:24 INFO  [org.apache.kafka.connect.json.JsonConverterConfig] (pool-7-thread-1) JsonConverterConfig values:
        converter.type = key
        decimal.format = BASE64
        replace.null.with.default = true
        schemas.cache.size = 1000
        schemas.enable = false

2026-11-26 12:42:24 INFO  [org.apache.kafka.connect.storage.FileOffsetBackingStore] (pool-7-thread-1) Starting FileOffsetBackingStore with file /debezium/data/offsets_fresh_one.dat
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1) Starting OracleConnectorTask with configuration:
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    connector.class = io.debezium.connector.oracle.OracleConnector
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    heartbeat.topics.prefix = heartbeat
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    errors.retry.delay.initial.ms = 300
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    key.converter = org.apache.kafka.connect.json.JsonConverter
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.dbname = fincorepdb1
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.user = c##debezium
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    header.converter.key = json
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage = org.apache.kafka.connect.storage.FileOffsetBackingStore
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.bootstrap.servers = kafka.uat-cbops1.svc.cluster.local:9092
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    heartbeat.interval.ms = 2000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.skip.unparseable.ddl = true
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.producer.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    errors.max.retries = -1
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.password = ********
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    name = kafka
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    snapshot.mode = initial
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    tasks.max = 1
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.strategy = online_catalog
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.producer.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.store.only.captured.tables.ddl = true
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.sid = fincorepdb1
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    topic.prefix = fincore
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    decimal.handling.mode = string
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.file.filename = /debezium/data/offsets_fresh_one.dat
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.topic = schema-changes.oracle.fresh_one
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.continuous.mine = false
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.sleep.time.max = 2000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.sleep.time.default = 50
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    value.converter = org.apache.kafka.connect.json.JsonConverter
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.producer.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.producer.bootstrap.servers = kafka.uat-cbops1.svc.cluster.local:9092
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    header.converter.value = json
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.batch.size.max = 100000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.pdb.name = fincorepdb1
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.connection.adapter = logminer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    key.converter.value = json
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.server.name = fincorepdb1
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.flush.timeout.ms = 5000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    errors.retry.delay.max.ms = 10000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    value.converter.value = json
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.port = 1523
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.flush.interval.ms = 60000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.producer.bootstrap.servers = kafka.uat-cbops1.svc.cluster.local:9092
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    database.hostname = 10.177.179.85
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    log.mining.batch.size.default = 50000
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    table.include.list = fincore.NOTIFICATIONS,fincore.USER_ROLES,fincore.PROCESS_STATUS,fincore.PERMISSIONS,fincore.ROLE_PERMISSIONS
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    value.converter.key = json
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    offset.storage.kafka.producer.key.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    key.converter.key = json
2026-11-26 12:42:24 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1)    schema.history.internal.kafka.value.serializer = org.apache.kafka.common.serialization.StringSerializer
2026-11-26 12:42:24 INFO  [io.debezium.config.CommonConnectorConfig] (pool-7-thread-1) Loading the custom source info struct maker plugin: io.debezium.connector.oracle.OracleSourceInfoStructMaker
2026-11-26 12:42:24 INFO  [io.debezium.config.CommonConnectorConfig] (pool-7-thread-1) Loading the custom topic naming strategy plugin: io.debezium.schema.SchemaTopicNamingStrategy
2026-11-26 12:42:25 INFO  [io.debezium.connector.oracle.OracleConnection] (pool-7-thread-1) Database Version: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0
2026-11-26 12:42:25 INFO  [io.debezium.storage.kafka.history.KafkaSchemaHistory] (pool-7-thread-1) KafkaSchemaHistory Consumer config: {key.deserializer=org.apache.kafka.common.serialization.StringDeserializer, value.deserializer=org.apache.kafka.common.serialization.StringDeserializer, enable.auto.commit=false, group.id=fincore-schemahistory, bootstrap.servers=kafka.uat-cbops1.svc.cluster.local:9092, fetch.min.bytes=1, session.timeout.ms=10000, auto.offset.reset=earliest, client.id=fincore-schemahistory}
2026-11-26 12:42:25 INFO  [io.debezium.storage.kafka.history.KafkaSchemaHistory] (pool-7-thread-1) KafkaSchemaHistory Producer config: {retries=1, value.serializer=org.apache.kafka.common.serialization.StringSerializer, acks=1, batch.size=32768, max.block.ms=10000, bootstrap.servers=kafka.uat-cbops1.svc.cluster.local:9092, buffer.memory=1048576, key.serializer=org.apache.kafka.common.serialization.StringSerializer, client.id=fincore-schemahistory, linger.ms=0}
2026-11-26 12:42:25 INFO  [io.debezium.util.Threads] (pool-7-thread-1) Requested thread factory for connector OracleConnector, id = fincore named = db-history-config-check
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.producer.ProducerConfig] (pool-7-thread-1) Idempotence will be disabled because acks is set to 1, not set to 'all'.
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.producer.ProducerConfig] (pool-7-thread-1) ProducerConfig values:
        acks = 1
        auto.include.jmx.reporter = true
        batch.size = 32768
        bootstrap.servers = [kafka.uat-cbops1.svc.cluster.local:9092]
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

2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka version: 3.6.1
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka commitId: 5e3c2b738d253ff5
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka startTimeMs: 1795696945162
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.Metadata] (kafka-producer-network-thread | fincore-schemahistory) [Producer clientId=fincore-schemahistory] Cluster ID: jgQjUybBSACbAFjwpKFQiA
2026-11-26 12:42:25 INFO  [io.debezium.connector.oracle.OracleConnection] (pool-7-thread-1) Database Version: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0
2026-11-26 12:42:25 INFO  [io.debezium.connector.common.BaseSourceTask] (pool-7-thread-1) Found previous partition offset OraclePartition [sourcePartition={server=fincore}]: {commit_scn=242377323:1:020018009f810000, transaction_id=null, snapshot_scn=204717099, scn=242377311}
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.consumer.ConsumerConfig] (pool-7-thread-1) ConsumerConfig values:
        allow.auto.create.topics = true
        auto.commit.interval.ms = 5000
        auto.include.jmx.reporter = true
        auto.offset.reset = earliest
        bootstrap.servers = [kafka.uat-cbops1.svc.cluster.local:9092]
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

2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka version: 3.6.1
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka commitId: 5e3c2b738d253ff5
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka startTimeMs: 1795696945412
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.Metadata] (pool-7-thread-1) [Consumer clientId=fincore-schemahistory, groupId=fincore-schemahistory] Cluster ID: jgQjUybBSACbAFjwpKFQiA
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.consumer.internals.ConsumerCoordinator] (pool-7-thread-1) [Consumer clientId=fincore-schemahistory, groupId=fincore-schemahistory] Resetting generation and member id due to: consumer pro-actively leaving the group
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.consumer.internals.ConsumerCoordinator] (pool-7-thread-1) [Consumer clientId=fincore-schemahistory, groupId=fincore-schemahistory] Request joining group due to: consumer pro-actively leaving the group
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.metrics.Metrics] (pool-7-thread-1) Metrics scheduler closed
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.metrics.Metrics] (pool-7-thread-1) Closing reporter org.apache.kafka.common.metrics.JmxReporter
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.metrics.Metrics] (pool-7-thread-1) Metrics reporters closed
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) App info kafka.consumer for fincore-schemahistory unregistered
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.consumer.ConsumerConfig] (pool-7-thread-1) ConsumerConfig values:
        allow.auto.create.topics = true
        auto.commit.interval.ms = 5000
        auto.include.jmx.reporter = true
        auto.offset.reset = earliest
        bootstrap.servers = [kafka.uat-cbops1.svc.cluster.local:9092]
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

2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka version: 3.6.1
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka commitId: 5e3c2b738d253ff5
2026-11-26 12:42:25 INFO  [org.apache.kafka.common.utils.AppInfoParser] (pool-7-thread-1) Kafka startTimeMs: 1795696945432
2026-11-26 12:42:25 INFO  [io.debezium.util.Threads] (pool-7-thread-1) Creating thread debezium-oracleconnector-fincore-db-history-config-check
2026-11-26 12:42:25 INFO  [org.apache.kafka.clients.admin.AdminClientConfig] (debezium-oracleconnector-fincore-db-history-config-check) AdminClientConfig values:
        auto.include.jmx.reporter = true
        bootstrap.servers = [kafka.uat-cbops1.svc.cluster.local:9092]
        client.dns.lookup = use_all_dns_ips
        client.id = fincore-schemahistory-topic-check
        connections.max.idle.ms = 300000
        default.api.timeout.ms = 60000
        metadata.max.age.ms = 300000
        metric.reporters = []
        metrics.num.samples = 2
        metrics.recording.level = INFO
        metrics.sample.window.ms = 30000
        receive.buffer.bytes = 65536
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

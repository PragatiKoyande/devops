
F:\Project\Gitlab\Fincore\Backend\fincore_login_service>type src\main\resources\application-preprod.yaml
security:
  jwt:
    mode: hmac
    hmac-base64-secret: ${JWT_SECRET}
    ttl-seconds: 900
  internal:
    kafka-aes-key: ${KAFKA_AES_SECRET}

spring:
  ldap:
    domain: ${LDAP_DOMAIN}
    urls: ${LDAP_URL}
    base: ${LDAP_BASE}
    username: ${LDAP_USERNAME}
    password: ${LDAP_PASSWORD}
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT}
      database: 0
  kafka:
    bootstrap-servers: ${KAFKA_PRODUCER_BOOTSTRAP_SERVERS}
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      acks: all
      retries: 2147483647
      properties:
        enable.idempotence: true
        linger.ms: 0
        request.timeout.ms: 5000
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
    driver-class-name: ${SPRING_DATASOURCE_DRIVER_CLASS_NAME}
  jpa:
    database-platform : org.hibernate.dialect.OracleDialect
F:\Project\Gitlab\Fincore\Backend\fincore_login_service>type src\main\resources\application.yaml
spring:
  application:
    name: LoginService
  ldap:
    domain: ${LDAP_DOMAIN}
    urls: ${LDAP_URL}
    base: ${LDAP_BASE}
    username: ${LDAP_USERNAME}
    password: ${LDAP_PASSWORD}

  profiles:
    active: dev
  main:
    web-application-type: reactive
  jackson:
    deserialization:
      fail-on-null-for-primitives: false
  config:
    import: "optional:file:.env[.properties]"

# ========== DB Details ==========
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
    driver-class-name: ${SPRING_DATASOURCE_DRIVER_CLASS_NAME}

  # ========== kafka Details ==========
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS}
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      acks: all
      retries: 2147483647
      properties:
        enable.idempotence: true
        linger.ms: 0
        request.timeout.ms: 5000

server:
  port: 8085

# ========== JWT MODE ==========
security:
  jwt:
    mode: hmac
    hmac-base64-secret: ${JWT_SECRET}
    #    Timeout in 15 Min (900 Sec)
    ttl-seconds: 900
#    ttl-seconds: 60
    refresh-ttl-seconds: 43200
  ldap:
    # LOCAL WINDOWS PATH EXAMPLE (Note the forward slashes /)
    truststore-path: ${LDAP_TRUSTSTORE_PATH}
    truststore-password: ${LDAP_TRUSTSTORE_PASSWORD}
  payload:
    rsa-private: ${RSA_PRIVATE}
    rsa-public: ${RSA_PUBLIC}
  rate-limit:
    auth:
      max-per-minute: 20

# ========== Redis ==========
redis:
  enabled: true
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT}
      database: 0
      # password: ""  # if needed

# ========== Logging ==========
logging:
  pattern:
    console: "%d{yyyy-MM-dd :: HH:mm:ss.SSS ||} %highlight(%-5level:: %file: | %line |){ERROR=bold red, WARN=yellow, INFO=white, DEBUG=green, TRACE=green} :: %msg%n"


# ========= Actuator ==========
management:
  endpoints:
    web:
      base-path: /actuator
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
      show-details: always
  metrics:
    tags:
      application: ${spring.application.name}
  info:
    env:
      enabled: true

info:
  app:
    name: LoginService
    description: Service to handle Login Related Active User check, Login, Logout, Refresh token, Update Password
    version: 1.0.0



F:\Project\Gitlab\Fincore\Backend\fincore_login_service>more +5 pom.xml

    <!-- 1. UPGRADED TO 4.1.0 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.1.0</version>
        <relativePath/>
    </parent>

    <groupId>com.fincore</groupId>
    <artifactId>LoginService</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>login-service</name>

    <properties>
        <java.version>21</java.version>
        <spring-cloud.version>2025.0.0</spring-cloud.version>
        <jjwt.version>0.12.6</jjwt.version>

        <!-- 2. EXPLICIT OVERRIDES FOR SCA COMPLIANCE -->
        <tomcat.version>11.0.27</tomcat.version>
        <netty.version>4.2.19.Final</netty.version>
        <kafka.version>4.1.2</kafka.version>
        <lz4.version>1.14.1</lz4.version>
        <log4j2.version>2.26.1</log4j2.version>

        <!-- Added to resolve Spring Web/Security CVEs -->
        <spring-framework.version>7.0.9</spring-framework.version>
        <spring-security.version>7.1.1</spring-security.version>

        <!-- Ensure Jackson and Micrometer meet the required patched versions -->
        <jackson.version>2.22.4</jackson.version>
        <tools.jackson.version>3.2.4</tools.jackson.version>
        <micrometer.version>1.16.7</micrometer.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- Netty BOM -->
            <dependency>
                <groupId>io.netty</groupId>
                <artifactId>netty-bom</artifactId>
-- More (20%) --

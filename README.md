application.yaml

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

--------------------------------------------
deployment environment configuration 


envFrom:
    - configMapRef:
        name: config-oracle
    - configMapRef:
        name: config-ldap
    - configMapRef:
        name: config-redis


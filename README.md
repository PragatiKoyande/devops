[root@fcsitgateway ~]# k logs voucher-enquiry-service-deployment-597b6cd94b-n5fhh -n backend | head -100

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.1.0)

2026-12-15T06:36:56.054Z  INFO 1 --- [VoucherEnquiryService] [           main] c.f.V.VoucherEnquiryServiceApplication   : Starting VoucherEnquiryServiceApplication v0.0.1 using Java 22.0.2 with PID 1 (/app.jar started by root in /)
2026-12-15T06:36:56.060Z  INFO 1 --- [VoucherEnquiryService] [           main] c.f.V.VoucherEnquiryServiceApplication   : The following 1 profile is active: "st"
2026-12-15T06:36:57.389Z  INFO 1 --- [VoucherEnquiryService] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Multiple Spring Data modules found, entering strict repository configuration mode
2026-12-15T06:36:57.392Z  INFO 1 --- [VoucherEnquiryService] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2026-12-15T06:36:57.584Z  INFO 1 --- [VoucherEnquiryService] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 179 ms. Found 6 JPA repository interfaces.
2026-12-15T06:36:57.619Z  INFO 1 --- [VoucherEnquiryService] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Multiple Spring Data modules found, entering strict repository configuration mode
2026-12-15T06:36:57.621Z  INFO 1 --- [VoucherEnquiryService] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data Redis repositories in DEFAULT mode.
2026-12-15T06:36:57.644Z  INFO 1 --- [VoucherEnquiryService] [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.fincore.VoucherEnquiryService.repository.IssueCategoryRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
2026-12-15T06:36:57.644Z  INFO 1 --- [VoucherEnquiryService] [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.fincore.VoucherEnquiryService.repository.NotificationRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
2026-12-15T06:36:57.644Z  INFO 1 --- [VoucherEnquiryService] [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.fincore.VoucherEnquiryService.repository.RequestVidRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
2026-12-15T06:36:57.645Z  INFO 1 --- [VoucherEnquiryService] [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.fincore.VoucherEnquiryService.repository.RequestVoucherIssueCategoryRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
2026-12-15T06:36:57.645Z  INFO 1 --- [VoucherEnquiryService] [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.fincore.VoucherEnquiryService.repository.VoucherCategoryRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
2026-12-15T06:36:57.645Z  INFO 1 --- [VoucherEnquiryService] [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.fincore.VoucherEnquiryService.repository.VoucherTransactionRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
2026-12-15T06:36:57.645Z  INFO 1 --- [VoucherEnquiryService] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 7 ms. Found 0 Redis repository interfaces.
2026-12-15T06:36:59.137Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat initialized with port 9025 (http)
2026-12-15T06:36:59.153Z  INFO 1 --- [VoucherEnquiryService] [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-12-15T06:36:59.153Z  INFO 1 --- [VoucherEnquiryService] [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/11.0.26]
2026-12-15T06:36:59.180Z  INFO 1 --- [VoucherEnquiryService] [           main] b.w.c.s.WebApplicationContextInitializer : Root WebApplicationContext: initialization completed in 3038 ms
2026-12-15T06:37:00.163Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.boot.web.servlet.RegistrationBean    : Filter mdcFilterRegistration was not registered (disabled)
2026-12-15T06:37:00.163Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.boot.web.servlet.RegistrationBean    : Filter rbacFilterRegistration was not registered (disabled)
2026-12-15T06:37:00.574Z  INFO 1 --- [VoucherEnquiryService] [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2026-12-15T06:37:01.072Z  INFO 1 --- [VoucherEnquiryService] [           main] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Added connection oracle.jdbc.driver.T4CConnection@237c8718
2026-12-15T06:37:01.074Z  INFO 1 --- [VoucherEnquiryService] [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2026-12-15T06:37:01.118Z  INFO 1 --- [VoucherEnquiryService] [           main] org.hibernate.orm.jpa                    : HHH008540: Processing PersistenceUnitInfo [name: default]
2026-12-15T06:37:01.192Z  INFO 1 --- [VoucherEnquiryService] [           main] org.hibernate.orm.core                   : HHH000001: Hibernate ORM core version 7.4.1.Final
2026-12-15T06:37:01.713Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.o.j.p.SpringPersistenceUnitInfo      : No LoadTimeWeaver setup: ignoring JPA class transformer
2026-12-15T06:37:01.985Z  WARN 1 --- [VoucherEnquiryService] [           main] org.hibernate.orm.deprecation            : HHH90000025: OracleDialect does not need to be specified explicitly using 'hibernate.dialect' (remove the property setting and it will be selected by default)
2026-12-15T06:37:02.019Z  WARN 1 --- [VoucherEnquiryService] [           main] org.hibernate.orm.jdbc                   : HHH100123: Low default JDBC fetch size: 10 (consider setting 'hibernate.jdbc.fetch_size')
2026-12-15T06:37:02.024Z  INFO 1 --- [VoucherEnquiryService] [           main] org.hibernate.orm.connections.pooling    : HHH10001005: Database info:
        Database JDBC URL [jdbc:oracle:thin:@10.177.179.46:1523/fincorepdb1]
        Database driver: Oracle JDBC driver
        Database dialect: OracleDialect
        Database version: 19.33
        Default catalog/schema: undefined/FINCORE
        Autocommit mode: undefined/unknown
        Isolation level: READ_COMMITTED [default READ_COMMITTED]
        JDBC fetch size: 10
        Pool: DataSourceConnectionProvider
        Minimum pool size: undefined/unknown
        Maximum pool size: undefined/unknown
2026-12-15T06:37:03.279Z  INFO 1 --- [VoucherEnquiryService] [           main] org.hibernate.orm.core                   : HHH000489: No JTA platform available (set 'hibernate.transaction.jta.platform' to enable JTA platform integration)
2026-12-15T06:37:03.288Z  INFO 1 --- [VoucherEnquiryService] [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2026-12-15T06:37:03.438Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.d.j.r.query.QueryEnhancerFactories   : Hibernate is in classpath; If applicable, HQL parser will be used.
2026-12-15T06:37:05.754Z  WARN 1 --- [VoucherEnquiryService] [           main] .s.a.UserDetailsServiceAutoConfiguration :

Using generated security password: 6d1c9e9e-24fd-47d5-b056-01823cf19b4d

This generated password is for development use only. Your security configuration must be updated before running your application in production.

2026-12-15T06:37:05.768Z  INFO 1 --- [VoucherEnquiryService] [           main] r$InitializeUserDetailsManagerConfigurer : Global AuthenticationManager configured with UserDetailsService bean with name inMemoryUserDetailsManager
2026-12-15T06:37:06.252Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.v.b.OptionalValidatorFactoryBean     : Failed to set up a Bean Validation provider: jakarta.validation.NoProviderFoundException: Unable to create a Configuration, because no Jakarta Validation provider could be found. Add a provider like Hibernate Validator (RI) to your classpath.
2026-12-15T06:37:07.352Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.b.a.e.web.EndpointLinksResolver      : Exposing 3 endpoints beneath base path '/actuator'
2026-12-15T06:37:07.472Z  INFO 1 --- [VoucherEnquiryService] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 9025 (http) with context path '/'
2026-12-15T06:37:07.486Z  INFO 1 --- [VoucherEnquiryService] [           main] c.f.V.VoucherEnquiryServiceApplication   : Started VoucherEnquiryServiceApplication in 12.032 seconds (process running for 12.675)
2026-12-15T06:37:27.330Z  INFO 1 --- [VoucherEnquiryService] [nio-9025-exec-5] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2026-12-15T06:37:27.330Z  INFO 1 --- [VoucherEnquiryService] [nio-9025-exec-5] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2026-12-15T06:37:27.332Z  INFO 1 --- [VoucherEnquiryService] [nio-9025-exec-5] o.s.web.servlet.DispatcherServlet        : Completed initialization in 2 ms
2026-12-15T06:37:27.852Z ERROR 1 --- [VoucherEnquiryService] [nio-9025-exec-5] c.f.c.security.ContextRbacFilter         : Redis connection failed during security validation

org.springframework.data.redis.RedisConnectionFailureException: Unable to connect to Redis
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory$ExceptionTranslatingConnectionProvider.translateException(LettuceConnectionFactory.java:1873) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory$ExceptionTranslatingConnectionProvider.getConnection(LettuceConnectionFactory.java:1804) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory$SharedConnection.getNativeConnection(LettuceConnectionFactory.java:1601) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory$SharedConnection.lambda$getConnection$0(LettuceConnectionFactory.java:1581) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory.doInLock(LettuceConnectionFactory.java:1542) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory$SharedConnection.getConnection(LettuceConnectionFactory.java:1578) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory.getSharedConnection(LettuceConnectionFactory.java:1260) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory.getConnection(LettuceConnectionFactory.java:1056) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.RedisConnectionUtils.fetchConnection(RedisConnectionUtils.java:195) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.RedisConnectionUtils.doGetConnection(RedisConnectionUtils.java:144) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.RedisConnectionUtils.getConnection(RedisConnectionUtils.java:105) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.RedisTemplate.execute(RedisTemplate.java:404) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.RedisTemplate.execute(RedisTemplate.java:384) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.AbstractOperations.execute(AbstractOperations.java:166) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at org.springframework.data.redis.core.DefaultValueOperations.get(DefaultValueOperations.java:55) ~[spring-data-redis-4.1.0.jar!/:4.1.0]
        at com.fincore.commonutilities.security.ContextRbacFilter.handleJweFlow(ContextRbacFilter.java:144) ~[common-utilities-2.0.0.jar!/:2.0.0]
        at com.fincore.commonutilities.security.ContextRbacFilter.doFilterInternal(ContextRbacFilter.java:95) ~[common-utilities-2.0.0.jar!/:2.0.0]
        at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:116) ~[spring-web-7.0.9.jar!/:7.0.9]
        at org.springframework.security.web.ObservationFilterChainDecorator$ObservationFilter.wrapFilter(ObservationFilterChainDecorator.java:243) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.ObservationFilterChainDecorator$ObservationFilter.doFilter(ObservationFilterChainDecorator.java:230) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.ObservationFilterChainDecorator$VirtualFilterChain.doFilter(ObservationFilterChainDecorator.java:140) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at com.fincore.commonutilities.logging.MdcLoggingFilter.doFilterInternal(MdcLoggingFilter.java:83) ~[common-utilities-2.0.0.jar!/:2.0.0]
        at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:116) ~[spring-web-7.0.9.jar!/:7.0.9]
        at org.springframework.security.web.ObservationFilterChainDecorator$ObservationFilter.wrapFilter(ObservationFilterChainDecorator.java:243) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.ObservationFilterChainDecorator$ObservationFilter.doFilter(ObservationFilterChainDecorator.java:230) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.ObservationFilterChainDecorator$VirtualFilterChain.doFilter(ObservationFilterChainDecorator.java:140) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:110) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:96) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.ObservationFilterChainDecorator$ObservationFilter.wrapFilter(ObservationFilterChainDecorator.java:243) ~[spring-security-web-7.1.0.jar!/:7.1.0]
        at org.springframework.security.web.ObservationFilterChainDecorator$ObservationFilter.doFilter(ObservationFilterChainDecorator.java:230) ~[spring-security-web-7.1.0.jar!/:7.1.0]

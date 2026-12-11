findstr /S /N /I /P /C:"redis:" /C:"RedisProperties" /C:"@Bean" /C:"ReactiveRedisTemplate" /C:"ReactiveRedisConnectionFactory" /C:"spring.data.redis" src\main\java\*.java





findstr /N /I /C:"spring-boot-starter-data-redis-reactive" /C:"spring-boot-starter-data-redis" /C:"lettuce-core" pom.xml
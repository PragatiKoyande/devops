findstr /S /N /I /P /C:"redis.data.redis" /C:"REDIS_HOST" /C:"spring.data.redis" /C:"ReactiveStringRedisTemplate" *.yml *.yaml *.properties *.java



findstr /N /I /C:"spring-boot-starter-parent" /C:"spring-boot-starter-data-redis-reactive" /C:"spring-boot.version" /C:"lettuce-core" pom.xml

F:\Project\Gitlab\Fincore\Backend\fincore_login_service>findstr /S /N /I /P /C:"redis.data.redis" /C:"REDIS_HOST" /C:"spring.data.redis" /C:"ReactiveStringRedisTemplate" *.yml *.yaml *.properties *.java
src\main\java\com\fincore\gateway\Config\JweReactiveJwtDecoder.java:9:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Config\JweReactiveJwtDecoder.java:32:    private final ReactiveStringRedisTemplate redisTemplate;
src\main\java\com\fincore\gateway\Controller\AuthController.java:17:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Controller\AuthController.java:74:    private final ReactiveStringRedisTemplate redisTemplate;
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:7:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:27:    private final ReactiveStringRedisTemplate redisTemplate;
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:32:            ReactiveStringRedisTemplate redisTemplate,
src\main\java\com\fincore\gateway\Service\OtpSessionService.java:7:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Service\OtpSessionService.java:55:    private final ReactiveStringRedisTemplate redis;
src\main\java\com\fincore\gateway\Service\TokenSessionValidator.java:8:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Service\TokenSessionValidator.java:47:    private final ReactiveStringRedisTemplate redis;
src\main\java\com\fincore\gateway\Service\TokenSessionValidator.java:60:            ReactiveStringRedisTemplate redis,
src\main\resources\application-dev.yaml:14:      host: ${REDIS_HOST}
src\main\resources\application-preprod.yaml:18:      host: ${REDIS_HOST}
src\main\resources\application-prod.yaml:18:      host: ${REDIS_HOST}
src\main\resources\application-st.yaml:18:      host: ${REDIS_HOST}
src\main\resources\application-uat.yaml:18:      host: ${REDIS_HOST}
src\main\resources\application.yaml:69:      host: ${REDIS_HOST}
target\classes\application-dev.yaml:14:      host: ${REDIS_HOST}
target\classes\application-preprod.yaml:18:      host: ${REDIS_HOST}
target\classes\application-prod.yaml:18:      host: ${REDIS_HOST}
target\classes\application-st.yaml:18:      host: ${REDIS_HOST}
target\classes\application-uat.yaml:18:      host: ${REDIS_HOST}
target\classes\application.yaml:69:      host: ${REDIS_HOST}

F:\Project\Gitlab\Fincore\Backend\fincore_login_service>findstr /N /I /C:"spring-boot-starter-parent" /C:"spring-boot-starter-data-redis-reactive" /C:"spring-boot.version" /C:"lettuce-core" pom.xml
10:        <artifactId>spring-boot-starter-parent</artifactId>
162:            <artifactId>spring-boot-starter-data-redis-reactive</artifactId>

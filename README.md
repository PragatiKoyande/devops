F:\Project\Gitlab\Fincore\Backend\fincore_login_service>findstr /S /N /I /P /C:"LettuceConnectionFactory" /C:"RedisConnectionFactory" /C:"RedisTemplate" /C:"ConfigurationProperties" /C:"redis.data.redis" src\main\java\*.java
src\main\java\com\fincore\gateway\Config\JweReactiveJwtDecoder.java:9:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Config\JweReactiveJwtDecoder.java:32:    private final ReactiveStringRedisTemplate redisTemplate;
src\main\java\com\fincore\gateway\Config\JweReactiveJwtDecoder.java:57:                    return redisTemplate.opsForValue().get(AES_KEY_PREFIX + userId)
src\main\java\com\fincore\gateway\Controller\AuthController.java:17:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Controller\AuthController.java:74:    private final ReactiveStringRedisTemplate redisTemplate;
src\main\java\com\fincore\gateway\Controller\AuthController.java:228:                    return redisTemplate.opsForValue().get(userKey)
src\main\java\com\fincore\gateway\Controller\AuthController.java:356:                            .then(redisTemplate.opsForValue().get(USER_PREFIX + userId))
src\main\java\com\fincore\gateway\Controller\AuthController.java:363:                                            .then(redisTemplate.delete(AES_KEY_PREFIX + userId))
src\main\java\com\fincore\gateway\Controller\AuthController.java:568:                    return redisTemplate.opsForValue()
src\main\java\com\fincore\gateway\Controller\AuthController.java:591:        return redisTemplate.opsForValue().get(redisKey)
src\main\java\com\fincore\gateway\Controller\AuthController.java:597:                        redisTemplate.opsForValue()
src\main\java\com\fincore\gateway\Controller\AuthController.java:620:            return redisTemplate.opsForValue().get(AES_KEY_PREFIX + userId)
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:7:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:27:    private final ReactiveStringRedisTemplate redisTemplate;
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:32:            ReactiveStringRedisTemplate redisTemplate,
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:34:        this.redisTemplate = redisTemplate;
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:61:        return redisTemplate.opsForValue().increment(redisKey)
src\main\java\com\fincore\gateway\filter\AuthRateLimitingFilter.java:65:                        return redisTemplate.expire(redisKey, Duration.ofMinutes(1)).thenReturn(count);
src\main\java\com\fincore\gateway\Service\OtpSessionService.java:7:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Service\OtpSessionService.java:55:    private final ReactiveStringRedisTemplate redis;
src\main\java\com\fincore\gateway\Service\TokenSessionValidator.java:8:import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
src\main\java\com\fincore\gateway\Service\TokenSessionValidator.java:47:    private final ReactiveStringRedisTemplate redis;
src\main\java\com\fincore\gateway\Service\TokenSessionValidator.java:60:            ReactiveStringRedisTemplate redis,

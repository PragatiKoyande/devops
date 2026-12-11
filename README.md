grep -RniE \
'LettuceConnectionFactory|RedisConnectionFactory|RedisTemplate|ConfigurationProperties|redis.data.redis' \
src/main/java





Get-ChildItem -Path .\src\main\java -Recurse -File |
Select-String -Pattern 'LettuceConnectionFactory|RedisConnectionFactory|RedisTemplate|ConfigurationProperties|redis.data.redis'
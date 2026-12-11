F:\Project\Gitlab\Fincore\Backend>cd fincore_login_service

F:\Project\Gitlab\Fincore\Backend\fincore_login_service>grep -RniE \
'grep' is not recognized as an internal or external command,
operable program or batch file.

F:\Project\Gitlab\Fincore\Backend\fincore_login_service>'LettuceConnectionFactory|RedisConnectionFactory|RedisTemplate|ConfigurationProperties|redis.data.redis' \
''LettuceConnectionFactory' is not recognized as an internal or external command,
operable program or batch file.

--------------------------------------------------------



F:\Project\Gitlab\Fincore\Backend>cd fincore_login_service

F:\Project\Gitlab\Fincore\Backend\fincore_login_service>Get-ChildItem -Path .\src\main\java -Recurse -File | Select-String -Pattern 'LettuceConnectionFactory|RedisConnectionFactory|RedisTemplate|ConfigurationProperties|redis.data.redis'
'Get-ChildItem' is not recognized as an internal or external command,
operable program or batch file.

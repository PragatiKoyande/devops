ls -lh *redis*.tgz *redis*.tar.gz 2>/dev/null

tar -tzf redis-*.tgz | head -30


helm show chart ./redis-*.tgz
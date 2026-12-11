drwxr-xr-x 2 root root 4.0K Nov  3  2025 redisinsight
Filesystem      Size  Used Avail Use% Mounted on
overlay          79G  9.0G   66G  13% /
[root@fcppjump media]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli INFO memory
# Memory
used_memory:1754720
used_memory_human:1.67M
used_memory_rss:24317952
used_memory_rss_human:23.19M
used_memory_peak:1775064
used_memory_peak_human:1.69M
used_memory_peak_perc:98.85%
used_memory_overhead:1312248
used_memory_startup:1296152
used_memory_dataset:442472
used_memory_dataset_perc:96.49%
allocator_allocated:3948408
allocator_active:14155776
allocator_resident:17563648
allocator_muzzy:0
total_system_memory:33698451456
total_system_memory_human:31.38G
used_memory_lua:32768
used_memory_vm_eval:32768
used_memory_lua_human:32.00K
used_memory_scripts_eval:0
number_of_cached_scripts:0
number_of_functions:0
number_of_libraries:0
used_memory_vm_functions:33792
used_memory_vm_total:66560
used_memory_vm_total_human:65.00K
used_memory_functions:192
used_memory_scripts:192
used_memory_scripts_human:192B
maxmemory:0
maxmemory_human:0B
maxmemory_policy:noeviction
allocator_frag_ratio:4.69
allocator_frag_bytes:6959496
allocator_rss_ratio:1.24
allocator_rss_bytes:3407872
rss_overhead_ratio:1.38
rss_overhead_bytes:6754304
mem_fragmentation_ratio:14.17
mem_fragmentation_bytes:22601632
mem_not_counted_for_evict:0
mem_replication_backlog:0
mem_total_replication_buffers:0
mem_clients_slaves:0
mem_clients_normal:11648
mem_cluster_links:0
mem_aof_buffer:0
mem_allocator:jemalloc-5.3.0
mem_overhead_db_hashtable_rehashing:0
active_defrag_running:0
lazyfree_pending_objects:0
lazyfreed_objects:0
[root@fcppjump media]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli CONFIG GET maxmemory
1) "maxmemory"
2) "0"
[root@fcppjump media]# k get networkpolicy -n backend
No resources found in backend namespace.

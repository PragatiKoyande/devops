[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-cli INFO commandstats
# Commandstats
cmdstat_config|get:calls=7,usec=47,usec_per_call=6.71,rejected_calls=0,failed_calls=0
cmdstat_subscribe:calls=2,usec=31,usec_per_call=15.50,rejected_calls=0,failed_calls=0
cmdstat_scan:calls=28,usec=129,usec_per_call=4.61,rejected_calls=0,failed_calls=0
cmdstat_ping:calls=1,usec=0,usec_per_call=0.00,rejected_calls=0,failed_calls=0
cmdstat_scard:calls=66,usec=156,usec_per_call=2.36,rejected_calls=0,failed_calls=0
cmdstat_del:calls=26587,usec=514489,usec_per_call=19.35,rejected_calls=0,failed_calls=0
cmdstat_get:calls=772,usec=2702,usec_per_call=3.50,rejected_calls=0,failed_calls=0
cmdstat_keys:calls=253,usec=3346,usec_per_call=13.23,rejected_calls=0,failed_calls=0
cmdstat_hello:calls=11,usec=290,usec_per_call=26.36,rejected_calls=0,failed_calls=0
cmdstat_sadd:calls=1173,usec=16703,usec_per_call=14.24,rejected_calls=0,failed_calls=0
cmdstat_info:calls=14,usec=364,usec_per_call=26.00,rejected_calls=0,failed_calls=0
cmdstat_ttl:calls=68,usec=150,usec_per_call=2.21,rejected_calls=0,failed_calls=0
cmdstat_set:calls=26229,usec=879596,usec_per_call=33.54,rejected_calls=0,failed_calls=0
cmdstat_type:calls=68,usec=137,usec_per_call=2.01,rejected_calls=0,failed_calls=0
cmdstat_unsubscribe:calls=1,usec=25,usec_per_call=25.00,rejected_calls=0,failed_calls=0
cmdstat_dbsize:calls=1,usec=2,usec_per_call=2.00,rejected_calls=0,failed_calls=0
cmdstat_unlink:calls=94,usec=220,usec_per_call=2.34,rejected_calls=0,failed_calls=0
cmdstat_client|setinfo:calls=22,usec=31,usec_per_call=1.41,rejected_calls=0,failed_calls=0
cmdstat_publish:calls=6320,usec=25191,usec_per_call=3.99,rejected_calls=0,failed_calls=0

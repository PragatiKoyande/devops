k exec -n backend debezium-maintenance -- mv /debezium/data/offsets.dat /debezium/data/offsets.dat.stale



k exec -n backend debezium-maintenance -- ls -lah /debezium/data



k delete pod debezium-maintenance -n backend



k get pod debezium-maintenance -n backend



k scale deployment debezium-server -n backend --replicas=1

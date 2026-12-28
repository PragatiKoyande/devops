k exec -n backend debezium-maintenance -- cat /debezium/data/offsets.dat.backup-20261228 > offsets.dat.backup-20261228


dir offsets.dat.backup-20261228



k exec -n backend debezium-maintenance -- ls -l /debezium/data/offsets.dat*
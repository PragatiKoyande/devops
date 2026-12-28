k exec -n backend debezium-maintenance -- cp -p /debezium/data/offsets.dat /debezium/data/offsets.dat.backup-20261228




k exec -n backend debezium-maintenance -- ls -lah /debezium/data




k cp backend/debezium-maintenance:/debezium/data/offsets.dat.backup-20261228 .\offsets.dat.backup-20261228
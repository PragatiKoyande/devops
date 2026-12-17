kubectl exec -it pvc-check -n backend -- sh


mkdir -p /data/offset-backup-20261217

cp -p /data/offsets.dat /data/offset-backup-20261217/
cp -p /data/offsets_fresh.dat /data/offset-backup-20261217/
cp -p /data/offsets_fresh1.dat /data/offset-backup-20261217/

ls -lah /data/offset-backup-20261217/




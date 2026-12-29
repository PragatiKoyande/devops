docker login nonprod-harbor.company.com



docker pull nonprod-harbor.company.com/cbops/voucher-service:SIT01



docker save -o voucher-service.tar nonprod-harbor.company.com/cbops/voucher-service:SIT01



_------_------


docker login prod-harbor.company.com


docker load -i voucher-service.tar



docker tag nonprod-harbor.company.com/cbops/voucher-service:SIT01 prod-harbor.company.com/cbops/voucher-service:PROD01


docker push prod-harbor.company.com/cbops/voucher-service:PROD01
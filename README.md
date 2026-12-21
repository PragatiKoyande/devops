]# kgp -n pp-cbops
NAME                                   READY   STATUS    RESTARTS   AGE
grafana-9d6987dbb-6krg7                1/1     Running   0          11d
react-app-deployment-cfbc66d7f-w5vcl   1/1     Running   0          11d
[root@fcppjump ~]# k logs react-app-deployment-cfbc66d7f-w5vcl -n pp-cbops --since=30m | tail -30
172.16.113.218 - - [21/Dec/2026:05:29:27 +0000] "GET / HTTP/1.1" 200 1328 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:27 +0000] "GET /assets/index-MiplBJlP.css HTTP/1.1" 200 282 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:27 +0000] "GET /assets/index-BPHm56qy.js HTTP/1.1" 200 5144750 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:28 +0000] "GET /loginContent.json HTTP/1.1" 200 2082 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:28 +0000] "GET /api/auth/start-prod HTTP/1.1" 404 193 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:28 +0000] "GET /assets/bg1-Dl4r2ehB.png HTTP/1.1" 200 1748141 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:28 +0000] "GET /assets/Fincore_transperent-zII06Ns7.svg HTTP/1.1" 200 4687 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
172.16.113.218 - - [21/Dec/2026:05:29:28 +0000] "GET /assets/Fincore_title-Hef-qsF5.png HTTP/1.1" 200 17895 "https://fincorepp.sbi/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36" "10.0.19.45"
[root@fcppjump ~]# k get cm -n tanzu-system-logging
NAME                DATA   AGE
fluent-bit-config   7      312d
kube-root-ca.crt    1      312d
[root@fcppjump ~]# k get ds fluent-bit -n tanzu-system-logging -o yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  annotations:
    deprecated.daemonset.template.generation: "7"
    kapp.k14s.io/identity: v1;tanzu-system-logging/apps/DaemonSet/fluent-bit;apps/v1
    kapp.k14s.io/original: '{"apiVersion":"apps/v1","kind":"DaemonSet","metadata":{"annotations":{"kbld.k14s.io/images":"-
      origins:\n  - resolved:\n      tag: v4.0.2_vmware.1\n      url: localhost:5001/fluent-bit:v4.0.2_vmware.1\n  -
      preresolved:\n      url: h06vksharbor.corp.ad.sbi/vks3.3.1/supervisor/packages/2025.6.17/vks-standard-packages@sha256:de80388b7bde19238cfb9405327ebfcf29481e8a827916938ebdc7e23f4d1c6b\n  url:
      h06vksharbor.corp.ad.sbi/vks3.3.1/supervisor/packages/2025.6.17/vks-standard-packages@sha256:de80388b7bde19238cfb9405327ebfcf29481e8a827916938ebdc7e23f4d1c6b\n"},"labels":{"app":"fluent-bit","kapp.k14s.io/app":"1770839910280958551","kapp.k14s.io/association":"v1.cc733da86ceddbf5f540ed885a3686f2"},"name":"fluent-bit","namespace":"tanzu-system-logging"},"spec":{"selector":{"matchLabels":{"app":"fluent-bit","kapp.k14s.io/app":"1770839910280958551"}},"template":{"metadata":{"annotations":{"fluentbit.io/exclude":"true"},"labels":{"app":"fluent-bit","kapp.k14s.io/app":"1770839910280958551","kapp.k14s.io/association":"v1.cc733da86ceddbf5f540ed885a3686f2"}},"spec":{"containers":[{"image":"h06vksharbor.corp.ad.sbi/vks3.3.1/supervisor/packages/2025.6.17/vks-standard-packages@sha256:de80388b7bde19238cfb9405327ebfcf29481e8a827916938ebdc7e23f4d1c6b","imagePullPolicy":"IfNotPresent","livenessProbe":{"httpGet":{"path":"/","port":"http"}},"name":"fluent-bit","ports":[{"containerPort":2020,"name":"http","protocol":"TCP"}],"readinessProbe":{"httpGet":{"path":"/","port":"http"}},"resources":{},"securityContext":{},"volumeMounts":[{"mountPath":"/var/log","name":"var-log"},{"mountPath":"/var/lib/docker/containers","name":"var-lib-docker-containers","readOnly":true},{"mountPath":"/fluent-bit/etc/","name":"fluent-bit-config"},{"mountPath":"/run/log","name":"systemd-log"}]}],"imagePullSecrets":[{"name":"fluent-bit-reg-creds"}],"nodeSelector":{"kubernetes.io/os":"linux"},"serviceAccountName":"fluent-bit-sa","terminationGracePeriodSeconds":10,"tolerations":[{"effect":"NoSchedule","key":"node-role.kubernetes.io/master"},{"effect":"NoSchedule","key":"node-role.kubernetes.io/control-plane"},{"effect":"NoExecute","operator":"Exists"},{"effect":"NoSchedule","operator":"Exists"}],"volumes":[{"hostPath":{"path":"/var/log"},"name":"var-log"},{"hostPath":{"path":"/var/lib/docker/containers"},"name":"var-lib-docker-containers"},{"hostPath":{"path":"/run/log"},"name":"systemd-log"},{"configMap":{"name":"fluent-bit-config"},"name":"fluent-bit-config"}]}},"updateStrategy":{"type":"RollingUpdate"}}}'
    kapp.k14s.io/original-diff-md5: 09759d1d6ad33eaac1a7df2abcb3c8db
    kbld.k14s.io/images: |
      - origins:
        - resolved:
            tag: v4.0.2_vmware.1
            url: localhost:5001/fluent-bit:v4.0.2_vmware.1
        - preresolved:
            url: h06vksharbor.corp.ad.sbi/vks3.3.1/supervisor/packages/2025.6.17/vks-standard-packages@sha256:de80388b7bde19238cfb9405327ebfcf29481e8a827916938ebdc7e23f4d1c6b
        url: h06vksharbor.corp.ad.sbi/vks3.3.1/supervisor/packages/2025.6.17/vks-standard-packages@sha256:de80388b7bde19238cfb9405327ebfcf29481e8a827916938ebdc7e23f4d1c6b
  creationTimestamp: "2026-02-11T19:58:30Z"
  generation: 7
  labels:
    app: fluent-bit
    kapp.k14s.io/app: "1770839910280958551"
    kapp.k14s.io/association: v1.cc733da86ceddbf5f540ed885a3686f2
  name: fluent-bit
  namespace: tanzu-system-logging
  resourceVersion: "128775090"
  uid: cb473945-d0c1-4ac1-96fa-9965cc03410c
spec:
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: fluent-bit
      kapp.k14s.io/app: "1770839910280958551"
  template:
    metadata:
      annotations:
        fluentbit.io/exclude: "true"
      creationTimestamp: null
      labels:
        app: fluent-bit
        kapp.k14s.io/app: "1770839910280958551"
        kapp.k14s.io/association: v1.cc733da86ceddbf5f540ed885a3686f2
    spec:
      containers:
      - image: h06vksharbor.corp.ad.sbi/vks3.3.1/supervisor/packages/2025.6.17/vks-standard-packages@sha256:de80388b7bde19238cfb9405327ebfcf29481e8a827916938ebdc7e23f4d1c6b
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /
            port: http
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        name: fluent-bit
        ports:
        - containerPort: 2020
          name: http
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /
            port: http
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        resources: {}
        securityContext: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /var/log
          name: var-log
        - mountPath: /var/lib/docker/containers
          name: var-lib-docker-containers
          readOnly: true
        - mountPath: /fluent-bit/etc/
          name: fluent-bit-config
        - mountPath: /run/log
          name: systemd-log
      dnsPolicy: ClusterFirst
      imagePullSecrets:
      - name: fluent-bit-reg-creds
      nodeSelector:
        kubernetes.io/os: linux
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: fluent-bit-sa
      serviceAccountName: fluent-bit-sa
      terminationGracePeriodSeconds: 10
      tolerations:
      - effect: NoSchedule
        key: node-role.kubernetes.io/master
      - effect: NoSchedule
        key: node-role.kubernetes.io/control-plane
      - effect: NoExecute
        operator: Exists
      - effect: NoSchedule
        operator: Exists
      volumes:
      - hostPath:
          path: /var/log
          type: ""
        name: var-log
      - hostPath:
          path: /var/lib/docker/containers
          type: ""
        name: var-lib-docker-containers
      - hostPath:
          path: /run/log
          type: ""
        name: systemd-log
      - configMap:
          defaultMode: 420
          name: fluent-bit-config
        name: fluent-bit-config
  updateStrategy:
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1
    type: RollingUpdate
status:
  currentNumberScheduled: 5
  desiredNumberScheduled: 5
  numberAvailable: 5
  numberMisscheduled: 0
  numberReady: 5
  observedGeneration: 7
  updatedNumberScheduled: 5
[root@fcppjump ~]# k logs -n tanzu-system-logging ds/fluent-bit --tail=100
Found 5 pods, using pod/fluent-bit-l9b8c
[4] apiserver_audit: [[1797832802.080564568, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Request","auditID":"33f0ad29-9291-45fc-8447-d3c908bd05b3","stage":"ResponseComplete","requestURI":"/apis/admissionregistration.k8s.io/v1/mutatingwebhookconfigurations?allowWatchBookmarks=true\u0026resourceVersion=129722396\u0026timeout=9m25s\u0026timeoutSeconds=565\u0026watch=true","verb":"watch","user":{"username":"system:serviceaccount:pinniped-concierge:pinniped-concierge","uid":"a3cb7b90-6005-40b3-af2f-54d3cd1e7f89","groups":["system:serviceaccounts","system:serviceaccounts:pinniped-concierge","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["JTI=e04fcedf-921c-4011-bef9-63d68ca40a9e"],"authentication.kubernetes.io/node-name":["h06vkspreprodcbopscls-9jx4s-6d97x"],"authentication.kubernetes.io/node-uid":["85efefe5-da55-46c4-b8cf-700f349218d4"],"authentication.kubernetes.io/pod-name":["pinniped-concierge-659958c685-dpwdl"],"authentication.kubernetes.io/pod-uid":["98d32d33-4ecb-4009-b210-9371b454d4ed"]}},"sourceIPs":["10.244.7.217"],"userAgent":"pinniped-concierge/v0.0.0 (linux/amd64) kubernetes/$Format","objectRef":{"resource":"mutatingwebhookconfigurations","apiGroup":"admissionregistration.k8s.io","apiVersion":"v1"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T05:50:37.078634Z","stageTimestamp":"2026-12-21T06:00:02.080224Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"pinniped-concierge-aggregated-api-server\" of ClusterRole \"pinniped-concierge-aggregated-api-server\" to ServiceAccount \"pinniped-concierge/pinniped-concierge\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[5] apiserver_audit: [[1797832802.082598217, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Request","auditID":"4c16e83d-dcae-4db3-9cc2-6ce7cb69ae56","stage":"ResponseStarted","requestURI":"/apis/admissionregistration.k8s.io/v1/mutatingwebhookconfigurations?allowWatchBookmarks=true\u0026resourceVersion=129724260\u0026timeout=6m0s\u0026timeoutSeconds=360\u0026watch=true","verb":"watch","user":{"username":"system:serviceaccount:pinniped-concierge:pinniped-concierge","uid":"a3cb7b90-6005-40b3-af2f-54d3cd1e7f89","groups":["system:serviceaccounts","system:serviceaccounts:pinniped-concierge","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["JTI=e04fcedf-921c-4011-bef9-63d68ca40a9e"],"authentication.kubernetes.io/node-name":["h06vkspreprodcbopscls-9jx4s-6d97x"],"authentication.kubernetes.io/node-uid":["85efefe5-da55-46c4-b8cf-700f349218d4"],"authentication.kubernetes.io/pod-name":["pinniped-concierge-659958c685-dpwdl"],"authentication.kubernetes.io/pod-uid":["98d32d33-4ecb-4009-b210-9371b454d4ed"]}},"sourceIPs":["10.244.7.217"],"userAgent":"pinniped-concierge/v0.0.0 (linux/amd64) kubernetes/$Format","objectRef":{"resource":"mutatingwebhookconfigurations","apiGroup":"admissionregistration.k8s.io","apiVersion":"v1"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:02.081605Z","stageTimestamp":"2026-12-21T06:00:02.082282Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"pinniped-concierge-aggregated-api-server\" of ClusterRole \"pinniped-concierge-aggregated-api-server\" to ServiceAccount \"pinniped-concierge/pinniped-concierge\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[0] apiserver_audit: [[1797832802.631408478, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"4464cc1f-4328-4b1d-8e87-7f3c259eab62","stage":"ResponseComplete","requestURI":"/readyz","verb":"get","user":{"username":"system:anonymous","groups":["system:unauthenticated"]},"sourceIPs":["10.244.7.214"],"userAgent":"kube-probe/1.33","responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:02.630727Z","stageTimestamp":"2026-12-21T06:00:02.631135Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"system:public-info-viewer\" of ClusterRole \"system:public-info-viewer\" to Group \"system:unauthenticated\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[1] apiserver_audit: [[1797832803.398149210, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"a1e96d7f-08fd-44e9-a327-28c8ca9ab74d","stage":"ResponseComplete","requestURI":"/apis/coordination.k8s.io/v1/namespaces/kube-system/leases/cloud-controller-manager?timeout=5s","verb":"update","user":{"username":"system:serviceaccount:vmware-system-cloud-provider:cloud-provider-svc-account","uid":"282e9f04-d942-487a-8c6f-35787bb992a4","groups":["system:serviceaccounts","system:serviceaccounts:vmware-system-cloud-provider","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["JTI=194f0eda-446b-46c1-bc3d-9f46fadaafc1"],"authentication.kubernetes.io/node-name":["h06vkspreprodcbopscls-9jx4s-6d97x"],"authentication.kubernetes.io/node-uid":["85efefe5-da55-46c4-b8cf-700f349218d4"],"authentication.kubernetes.io/pod-name":["guest-cluster-cloud-provider-6885459c77-sw54z"],"authentication.kubernetes.io/pod-uid":["3fc17113-2f0a-4d66-9371-ab8901278214"]}},"sourceIPs":["10.244.7.217"],"userAgent":"vsphere-cloud-controller-manager/v0.0.0 (linux/amd64) kubernetes/$Format/leader-election","objectRef":{"resource":"leases","namespace":"kube-system","name":"cloud-controller-manager","uid":"67d606cc-5ddb-4488-9652-e71bba6e74d6","apiGroup":"coordination.k8s.io","apiVersion":"v1","resourceVersion":"129724265"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:03.391813Z","stageTimestamp":"2026-12-21T06:00:03.397855Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"cloud-provider-patch-cluster-role-binding\" of ClusterRole \"cloud-provider-patch-cluster-role\" to ServiceAccount \"cloud-provider-svc-account/vmware-system-cloud-provider\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[0] kube.var.log.containers.kapp-controller-658988b597-4757s_tkg-system_kapp-controller-244c91a53167c80fe945407238d2efe2928e4b7876b1ac53fcb6475134919c08.log: [[1797832803.904692725, {}], {"stream"=>"stderr", "logtag"=>"F", "message"=>"{"level":"info","ts":"2026-12-21T06:00:03Z","logger":"kc.controller.app","msg":"Started deploy","request":{"name":"h06vkspreprodcbopscls-antrea","namespace":"vmware-system-tkg"}}", "k8s"=>{"pod_name"=>"kapp-controller-658988b597-4757s", "namespace_name"=>"tkg-system", "pod_id"=>"5e33ed6c-262d-4fc6-9f63-9e362805cdf3", "labels"=>{"app"=>"kapp-controller", "kapp.k14s.io/app"=>"1765378598524935197", "kapp.k14s.io/association"=>"v1.e5a124df9395a8554954064a126ba46d", "pod-template-hash"=>"658988b597"}, "host"=>"h06vkspreprodcbopscls-9jx4s-5cl9p", "pod_ip"=>"10.244.7.214", "container_name"=>"kapp-controller", "docker_id"=>"7becb4b7b47a417dedb62bac5ca95f2c4ae34d556fa45036f06700dd717eb749", "container_hash"=>"localhost:5000/tkg/packages/core/kapp-controller@sha256:d51a12f5003a1d3b409d05152745a0558b7487e88180e5dbd02044a574faf15d", "container_image"=>"sha256:988c9f96b8d2704aa140cdc28c61aa019d4f04bb506ebf7b24f23fc3109a8979"}, "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "pod_name"=>"kapp-controller-658988b597-4757s", "namespace_name"=>"tkg-system", "pod_id"=>"5e33ed6c-262d-4fc6-9f63-9e362805cdf3", "labels"=>{"app"=>"kapp-controller", "kapp.k14s.io/app"=>"1765378598524935197", "kapp.k14s.io/association"=>"v1.e5a124df9395a8554954064a126ba46d", "pod-template-hash"=>"658988b597"}, "host"=>"h06vkspreprodcbopscls-9jx4s-5cl9p", "pod_ip"=>"10.244.7.214", "container_name"=>"kapp-controller", "docker_id"=>"7becb4b7b47a417dedb62bac5ca95f2c4ae34d556fa45036f06700dd717eb749", "container_hash"=>"localhost:5000/tkg/packages/core/kapp-controller@sha256:d51a12f5003a1d3b409d05152745a0558b7487e88180e5dbd02044a574faf15d", "container_image"=>"sha256:988c9f96b8d2704aa140cdc28c61aa019d4f04bb506ebf7b24f23fc3109a8979"}]
[0] apiserver_audit: [[1797832803.635246673, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"b809eb1f-3c0a-4347-ab5d-d6cd694b7aa0","stage":"ResponseComplete","requestURI":"/readyz","verb":"get","user":{"username":"system:anonymous","groups":["system:unauthenticated"]},"sourceIPs":["10.244.7.214"],"userAgent":"kube-probe/1.33","responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:03.631811Z","stageTimestamp":"2026-12-21T06:00:03.634985Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"system:public-info-viewer\" of ClusterRole \"system:public-info-viewer\" to Group \"system:unauthenticated\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[1] apiserver_audit: [[1797832803.903922038, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"e4e85739-827f-49d7-9d5b-43ecee163920","stage":"ResponseComplete","requestURI":"/apis/kappctrl.k14s.io/v1alpha1/namespaces/vmware-system-tkg/apps/h06vkspreprodcbopscls-antrea","verb":"get","user":{"username":"system:serviceaccount:tkg-system:kapp-controller-sa","uid":"a9759357-928a-46ff-b411-ac3d8fd5b2a4","groups":["system:serviceaccounts","system:serviceaccounts:tkg-system","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["JTI=0d3698b0-9528-4791-ab32-8649ff26bbaf"],"authentication.kubernetes.io/node-name":["h06vkspreprodcbopscls-9jx4s-5cl9p"],"authentication.kubernetes.io/node-uid":["9f67c212-eacc-4692-aa50-e98a0c5e81db"],"authentication.kubernetes.io/pod-name":["kapp-controller-658988b597-4757s"],"authentication.kubernetes.io/pod-uid":["5e33ed6c-262d-4fc6-9f63-9e362805cdf3"]}},"sourceIPs":["10.244.7.214"],"userAgent":"kapp-controller/v0.0.0 (linux/amd64) kubernetes/$Format","objectRef":{"resource":"apps","namespace":"vmware-system-tkg","name":"h06vkspreprodcbopscls-antrea","apiGroup":"kappctrl.k14s.io","apiVersion":"v1alpha1"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:03.900202Z","stageTimestamp":"2026-12-21T06:00:03.903674Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"kapp-controller-cluster-role-binding\" of ClusterRole \"kapp-controller-cluster-role\" to ServiceAccount \"kapp-controller-sa/tkg-system\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[2] apiserver_audit: [[1797832803.907625724, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"e79d4edb-6e15-48a8-bda2-956d2d91b6f4","stage":"ResponseComplete","requestURI":"/api/v1/namespaces/vmware-system-tkg/secrets/h06vkspreprodcbopscls-antrea-fetch-0","verb":"get","user":{"username":"system:serviceaccount:tkg-system:kapp-controller-sa","uid":"a9759357-928a-46ff-b411-ac3d8fd5b2a4","groups":["system:serviceaccounts","system:serviceaccounts:tkg-system","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["JTI=0d3698b0-9528-4791-ab32-8649ff26bbaf"],"authentication.kubernetes.io/node-name":["h06vkspreprodcbopscls-9jx4s-5cl9p"],"authentication.kubernetes.io/node-uid":["9f67c212-eacc-4692-aa50-e98a0c5e81db"],"authentication.kubernetes.io/pod-name":["kapp-controller-658988b597-4757s"],"authentication.kubernetes.io/pod-uid":["5e33ed6c-262d-4fc6-9f63-9e362805cdf3"]}},"sourceIPs":["10.244.7.214"],"userAgent":"kapp-controller/v0.0.0 (linux/amd64) kubernetes/$Format","objectRef":{"resource":"secrets","namespace":"vmware-system-tkg","name":"h06vkspreprodcbopscls-antrea-fetch-0","apiVersion":"v1"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:03.904920Z","stageTimestamp":"2026-12-21T06:00:03.907387Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"kapp-controller-cluster-role-binding\" of ClusterRole \"kapp-controller-cluster-role\" to ServiceAccount \"kapp-controller-sa/tkg-system\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[3] apiserver_audit: [[1797832803.960054090, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"c93576de-762d-4e62-9bd8-c905fa6a3e96","stage":"ResponseComplete","requestURI":"/apis/coordination.k8s.io/v1/namespaces/kube-system/leases/kube-scheduler?timeout=5s","verb":"get","user":{"username":"system:kube-scheduler","groups":["system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["X509SHA256=f14d5db76b555f06779e4dbf587bdfa9a93825141ba4a84e07884fc3169e1a71"]}},"sourceIPs":["10.244.7.214"],"userAgent":"kube-scheduler/v1.33.6+vmware.1 (linux/amd64) kubernetes/b043a29/leader-election","objectRef":{"resource":"leases","namespace":"kube-system","name":"kube-scheduler","apiGroup":"coordination.k8s.io","apiVersion":"v1"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:03.957252Z","stageTimestamp":"2026-12-21T06:00:03.959794Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"system:kube-scheduler\" of ClusterRole \"system:kube-scheduler\" to User \"system:kube-scheduler\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]
[4] apiserver_audit: [[1797832803.962905475, {}], {"log"=>"{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"2641a7e7-a51c-4abd-b0e2-db1ab7ac8cd2","stage":"ResponseComplete","requestURI":"/api/v1/namespaces/vmware-system-tkg/secrets/h06vkspreprodcbopscls-antrea-data-values","verb":"get","user":{"username":"system:serviceaccount:tkg-system:kapp-controller-sa","uid":"a9759357-928a-46ff-b411-ac3d8fd5b2a4","groups":["system:serviceaccounts","system:serviceaccounts:tkg-system","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["JTI=0d3698b0-9528-4791-ab32-8649ff26bbaf"],"authentication.kubernetes.io/node-name":["h06vkspreprodcbopscls-9jx4s-5cl9p"],"authentication.kubernetes.io/node-uid":["9f67c212-eacc-4692-aa50-e98a0c5e81db"],"authentication.kubernetes.io/pod-name":["kapp-controller-658988b597-4757s"],"authentication.kubernetes.io/pod-uid":["5e33ed6c-262d-4fc6-9f63-9e362805cdf3"]}},"sourceIPs":["10.244.7.214"],"userAgent":"kapp-controller/v0.0.0 (linux/amd64) kubernetes/$Format","objectRef":{"resource":"secrets","namespace":"vmware-system-tkg","name":"h06vkspreprodcbopscls-antrea-data-values","apiVersion":"v1"},"responseStatus":{"metadata":{},"code":200},"requestReceivedTimestamp":"2026-12-21T06:00:03.960657Z","stageTimestamp":"2026-12-21T06:00:03.962698Z","annotations":{"authorization.k8s.io/decision":"allow","authorization.k8s.io/reason":"RBAC: allowed by ClusterRoleBinding \"kapp-controller-cluster-role-binding\" of ClusterRole \"kapp-controller-cluster-role\" to ServiceAccount \"kapp-controller-sa/tkg-system\""}}", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls", "tkg_instance"=>"h06vkspreprodcbopscls", "tkg_cluster"=>"h06vkspreprodcbopscls"}]

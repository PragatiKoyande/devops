[root@fcppjump ~]# k get cm fluent-bit-config -n tanzu-system-logging -o yaml
apiVersion: v1
data:
  filters.conf: |
    [FILTER]
      Name                kubernetes
      Match               kube.*
      Kube_URL            https://kubernetes.default.svc:443
      Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
      Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
      Kube_Tag_Prefix     kube.var.log.containers.
      Merge_Log           On
      Merge_Log_Key       log_processed
      K8S-Logging.Parser  On
      K8S-Logging.Exclude On

    [FILTER]
      Name                record_modifier
      Match               *
      Record tkg_instance h06vkspreprodcbopscls
      Record tkg_cluster  h06vkspreprodcbopscls

    [FILTER]
      Name                record_modifier
      Match               apiserver_audit
      Record tkg_instance h06vkspreprodcbopscls
      Record tkg_cluster  h06vkspreprodcbopscls

    [FILTER]
      Name        record_modifier
      Match       audit.*
      Record      node_name ${HOSTNAME}


    [FILTER]
      Name                  modify
      Match                 kube.*
      Copy                  kubernetes k8s


    [FILTER]
      Name                  nest
      Match                 kube.*
      Operation             lift
      Nested_Under          kubernetes
  fluent-bit.conf: |
    [Service]
      Flush         1
      Log_Level     info
      Daemon        off
      Parsers_File  parsers.conf
      HTTP_Server   On
      HTTP_Listen   0.0.0.0
      HTTP_Port     2020
      HTTP_Listen   0.0.0.0
    @INCLUDE inputs.conf
    @INCLUDE filters.conf
    @INCLUDE outputs.conf
  inputs.conf: |
    [INPUT]
      Name                tail
      Path                /var/log/containers/*.log
      Parser              cri
      DB                  /var/log/flb_kube.db
      Tag                 kube.*
      Mem_Buf_Limit       50MB
      Skip_Long_Lines     On
      Refresh_Interval    10

    [INPUT]
      Name                systemd
      Tag                 kube_systemd.*
      Path                /var/log/journal
      DB                  /var/log/flb_kube_systemd.db
      Systemd_Filter      _SYSTEMD_UNIT=kubelet.service
      Systemd_Filter      _SYSTEMD_UNIT=containerd.service
      Read_From_Tail      On
      Strip_Underscores   On

    [INPUT]
      Name              tail
      Tag               apiserver_audit
      Path              /var/log/kubernetes/kube-apiserver.log
      Parser            syslog
      DB                /var/log/flb_kube_audit.db
      Mem_Buf_Limit     50MB
      Refresh_Interval  10
      Skip_Long_Lines   On

    [INPUT]
      Name                tail
      Tag                 audit.*
      Path                /var/log/audit/audit.log
      Parser              auditlog
      DB                  /var/log/flb_system_audit.db
      Mem_Buf_Limit       50MB
      Buffer_Chunk_Size   10MB
      Buffer_Max_Size     50MB
      Skip_Long_Lines     On
      Refresh_Interval    10
  outputs.conf: |
    [OUTPUT]
      Name                 stdout
      Match                *

    [OUTPUT]
      Name                 syslog
      Match                kube.*
      Host                 10.176.58.109
      Port                 514
      Mode                 tcp
      Syslog_Format        rfc5424
      Syslog_Hostname_key  tkg_cluster
      Syslog_Appname_key   pod_name
      Syslog_Procid_key    container_name
      Syslog_Message_key   message
      Syslog_SD_key        k8s
      Syslog_SD_key        labels
      Syslog_SD_key        annotations
      Syslog_SD_key        tkg
    # Syslog - systemd

    [OUTPUT]
      Name                  syslog
      Match                 kube.audit
      Host                  10.176.58.109
      Port                  514
      Mode                  tcp
      Syslog_Format         rfc5424
      Syslog_Hostname_key   node_name
      Syslog_Appname_key    kubernetes
      Syslog_Message_key    message

    [OUTPUT]
      Name                  syslog
      Match                 audit.*
      Host                  10.176.58.109
      Port                  514
      Mode                  tcp
      Syslog_Format         rfc5424
      Syslog_Hostname_key   node_name
      Syslog_Appname_key    kubernetes
      Syslog_Message_key    message

    [OUTPUT]
      Name                  syslog
      Match                 apiserver_audit
      Host                  10.176.58.109
      Port                  514
      Mode                  tcp
      Syslog_Format         rfc5424
      #Syslog_Hostname_key   host
      #Syslog_Appname_key    userAgent
      #Syslog_Procid_key     auditID
      Syslog_Message_key    log
      syslog_maxsize        8192

    [OUTPUT]
      Name                  loki
      Match                 *
      Host                  loki.logging.svc.cluster.local
      Port                  3100
      uri                   /loki/api/v1/push
      labels                job=fluentbit
      label_keys            $kubernetes['namespace_name'],$kubernetes['pod_name'],$kubernetes['container_name']
      line_format           json
  parsers.conf: |
    [PARSER]
      Name multiline
      Format regex
      Regex /(?<time>[A-Za-z]+ \d+ \d+\:\d+\:\d+)(?<message>.*)/
      Time_Key  time
      Time_Format %b %d %H:%M:%S
    [PARSER]
      Name                  json
      Format                json
      Time_Key              time
      Time_Format           %d/%b/%Y:%H:%M:%S %z


    [PARSER]
      Name                 logfmt
      Format               logfmt

    [PARSER]
      Name                 auditlog
      Format               regex
      Regex                ^(type=\w+)\s+msg=audit\((\d+\.\d+:\d+)\):\s+(.*)
      Time_Key             timestamp
      Time_Format          %s.%L

    [PARSER]
      Name                 docker
      Format               json
      Time_Key             time
      Time_Format          %Y-%m-%dT%H:%M:%S.%L
      Time_Keep            On

    [PARSER]
      Name                 docker-daemon
      Format               regex
      Regex                time="(?<time>[^ ]*)" level=(?<level>[^ ]*) msg="(?<msg>[^ ].*)"
      Time_Key             time
      Time_Format          %Y-%m-%dT%H:%M:%S.%L
      Time_Keep            On

    [PARSER]
      Name                 cri
      Format               regex
      Regex                ^(?<time>[^ ]+) (?<stream>stdout|stderr) (?<logtag>[^ ]*) (?<message>.*)$
      Time_Key             time
      Time_Format          %Y-%m-%dT%H:%M:%S.%L%z

    [PARSER]
      Name   auditlog
      Format regex
      Regex  ^(type=\w+)\s+msg=audit\((\d+\.\d+:\d+)\):\s+(.*)
      Time_Key timestamp
      Time_Format %s.%L

    [PARSER]
      Name        syslog
      Format      regex
      Regex       ^\<(?<pri>[0-9]+)\>(?<time>[^ ]* {1,2}[^ ]* [^ ]*) (?<host>[^ ]*) (?<ident>[a-zA-Z0-9_\/\.\-]*)(?:\[(?<pid>[0-9]+)\])?(?:[^\:]*\:)? *(?<message>.*)$
      Time_Key    time
      Time_Format %b %d %H:%M:%S

    [PARSER]
      Name                 syslog-rfc5424
      Format               regex
      Regex                ^\<(?<pri>[0-9]{1,5})\>1 (?<time>[^ ]+) (?<host>[^ ]+) (?<ident>[^ ]+) (?<pid>[-0-9]+) (?<msgid>[^ ]+) (?<extradata>(\[(.*)\]|-)) (?<message>.+)$
      Time_Key             time
      Time_Format          %Y-%m-%dT%H:%M:%S.%L
      Time_Keep            On

    [PARSER]
      Name                 kube-custom
      Format               regex
      Regex                (?<tag>[^.]+)?\.?(?<pod_name>[a-z0-9](?:[-a-z0-9]*[a-z0-9])?(?:\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*)_(?<namespace_name>[^_]+)_(?<container_name>.+)-(?<docker_id>[a-z0-9]{64})\.log$
  plugins.conf: ""
  streams.conf: ""
kind: ConfigMap
metadata:
  annotations:
    kapp.k14s.io/identity: v1;tanzu-system-logging//ConfigMap/fluent-bit-config;v1
    kapp.k14s.io/original: '{"apiVersion":"v1","data":{"filters.conf":"[FILTER]\n  Name                kubernetes\n  Match               kube.*\n  Kube_URL            https://kubernetes.default.svc:443\n  Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt\n  Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token\n  Kube_Tag_Prefix     kube.var.log.containers.\n  Merge_Log           On\n  Merge_Log_Key       log_processed\n  K8S-Logging.Parser  On\n  K8S-Logging.Exclude
      On\n\n[FILTER]\n  Name                record_modifier\n  Match               *\n  Record
      tkg_instance h06vkspreprodcbopscls\n  Record tkg_cluster  h06vkspreprodcbopscls\n\n[FILTER]\n  Name                record_modifier\n  Match               apiserver_audit\n  Record
      tkg_instance h06vkspreprodcbopscls\n  Record tkg_cluster  h06vkspreprodcbopscls\n\n[FILTER]\n  Name        record_modifier\n  Match       audit.*\n  Record      node_name
      ${HOSTNAME}\n\n\n[FILTER]\n  Name                  modify\n  Match                 kube.*\n  Copy                  kubernetes
      k8s\n\n\n[FILTER]\n  Name                  nest\n  Match                 kube.*\n  Operation             lift\n  Nested_Under          kubernetes\n","fluent-bit.conf":"[Service]\n  Flush         1\n  Log_Level     info\n  Daemon        off\n  Parsers_File  parsers.conf\n  HTTP_Server   On\n  HTTP_Listen   0.0.0.0\n  HTTP_Port     2020\n  HTTP_Listen   0.0.0.0\n@INCLUDE
      inputs.conf\n@INCLUDE filters.conf\n@INCLUDE outputs.conf\n","inputs.conf":"[INPUT]\n  Name                tail\n  Path                /var/log/containers/*.log\n  Parser              cri\n  DB                  /var/log/flb_kube.db\n  Tag                 kube.*\n  Mem_Buf_Limit       50MB\n  Skip_Long_Lines     On\n  Refresh_Interval    10\n\n[INPUT]\n  Name                systemd\n  Tag                 kube_systemd.*\n  Path                /var/log/journal\n  DB                  /var/log/flb_kube_systemd.db\n  Systemd_Filter      _SYSTEMD_UNIT=kubelet.service\n  Systemd_Filter      _SYSTEMD_UNIT=containerd.service\n  Read_From_Tail      On\n  Strip_Underscores   On\n\n[INPUT]\n  Name              tail\n  Tag               apiserver_audit\n  Path              /var/log/kubernetes/kube-apiserver.log\n  Parser            syslog\n  DB                /var/log/flb_kube_audit.db\n  Mem_Buf_Limit     50MB\n  Refresh_Interval  10\n  Skip_Long_Lines   On\n\n[INPUT]\n  Name                tail\n  Tag                 audit.*\n  Path                /var/log/audit/audit.log\n  Parser              auditlog\n  DB                  /var/log/flb_system_audit.db\n  Mem_Buf_Limit       50MB\n  Buffer_Chunk_Size   10MB\n  Buffer_Max_Size     50MB\n  Skip_Long_Lines     On\n  Refresh_Interval    10\n","outputs.conf":"[OUTPUT]\n  Name                 stdout\n  Match                *\n\n[OUTPUT]\n  Name                 syslog\n  Match                kube.*\n  Host                 10.176.58.109\n  Port                 514\n  Mode                 tcp\n  Syslog_Format        rfc5424\n  Syslog_Hostname_key  tkg_cluster\n  Syslog_Appname_key   pod_name\n  Syslog_Procid_key    container_name\n  Syslog_Message_key   message\n  Syslog_SD_key        k8s\n  Syslog_SD_key        labels\n  Syslog_SD_key        annotations\n  Syslog_SD_key        tkg\n#
      Syslog - systemd\n\n[OUTPUT]\n  Name                  syslog\n  Match                 kube.audit\n  Host                  10.176.58.109\n  Port                  514\n  Mode                  tcp\n  Syslog_Format         rfc5424\n  Syslog_Hostname_key   node_name\n  Syslog_Appname_key    kubernetes\n  Syslog_Message_key    message\n\n[OUTPUT]\n  Name                  syslog\n  Match                 audit.*\n  Host                  10.176.58.109\n  Port                  514\n  Mode                  tcp\n  Syslog_Format         rfc5424\n  Syslog_Hostname_key   node_name\n  Syslog_Appname_key    kubernetes\n  Syslog_Message_key    message\n\n[OUTPUT]\n  Name                  syslog\n  Match                 apiserver_audit\n  Host                  10.176.58.109\n  Port                  514\n  Mode                  tcp\n  Syslog_Format         rfc5424\n  #Syslog_Hostname_key   host\n  #Syslog_Appname_key    userAgent\n  #Syslog_Procid_key     auditID\n  Syslog_Message_key    log\n  syslog_maxsize        8192\n\n[OUTPUT]\n  Name                  loki\n  Match                 *\n  Host                  loki.logging.svc.cluster.local\n  Port                  3100\n  uri                   /loki/api/v1/push\n  labels                job=fluentbit\n  label_keys            $kubernetes[''namespace_name''],$kubernetes[''pod_name''],$kubernetes[''container_name'']\n  line_format           json\n","parsers.conf":"[PARSER]\n  Name
      multiline\n  Format regex\n  Regex /(?\u003ctime\u003e[A-Za-z]+ \\d+ \\d+\\:\\d+\\:\\d+)(?\u003cmessage\u003e.*)/\n  Time_Key  time\n  Time_Format
      %b %d %H:%M:%S\n[PARSER]\n  Name                  json\n  Format                json\n  Time_Key              time\n  Time_Format           %d/%b/%Y:%H:%M:%S
      %z\n\n\n[PARSER]\n  Name                 logfmt\n  Format               logfmt\n\n[PARSER]\n  Name                 auditlog\n  Format               regex\n  Regex                ^(type=\\w+)\\s+msg=audit\\((\\d+\\.\\d+:\\d+)\\):\\s+(.*)\n  Time_Key             timestamp\n  Time_Format          %s.%L\n\n[PARSER]\n  Name                 docker\n  Format               json\n  Time_Key             time\n  Time_Format          %Y-%m-%dT%H:%M:%S.%L\n  Time_Keep            On\n\n[PARSER]\n  Name                 docker-daemon\n  Format               regex\n  Regex                time=\"(?\u003ctime\u003e[^
      ]*)\" level=(?\u003clevel\u003e[^ ]*) msg=\"(?\u003cmsg\u003e[^ ].*)\"\n  Time_Key             time\n  Time_Format          %Y-%m-%dT%H:%M:%S.%L\n  Time_Keep            On\n\n[PARSER]\n  Name                 cri\n  Format               regex\n  Regex                ^(?\u003ctime\u003e[^
      ]+) (?\u003cstream\u003estdout|stderr) (?\u003clogtag\u003e[^ ]*) (?\u003cmessage\u003e.*)$\n  Time_Key             time\n  Time_Format          %Y-%m-%dT%H:%M:%S.%L%z\n\n[PARSER]\n  Name   auditlog\n  Format
      regex\n  Regex  ^(type=\\w+)\\s+msg=audit\\((\\d+\\.\\d+:\\d+)\\):\\s+(.*)\n  Time_Key
      timestamp\n  Time_Format %s.%L\n\n[PARSER]\n  Name        syslog\n  Format      regex\n  Regex       ^\\\u003c(?\u003cpri\u003e[0-9]+)\\\u003e(?\u003ctime\u003e[^
      ]* {1,2}[^ ]* [^ ]*) (?\u003chost\u003e[^ ]*) (?\u003cident\u003e[a-zA-Z0-9_\\/\\.\\-]*)(?:\\[(?\u003cpid\u003e[0-9]+)\\])?(?:[^\\:]*\\:)?
      *(?\u003cmessage\u003e.*)$\n  Time_Key    time\n  Time_Format %b %d %H:%M:%S\n\n[PARSER]\n  Name                 syslog-rfc5424\n  Format               regex\n  Regex                ^\\\u003c(?\u003cpri\u003e[0-9]{1,5})\\\u003e1
      (?\u003ctime\u003e[^ ]+) (?\u003chost\u003e[^ ]+) (?\u003cident\u003e[^ ]+)
      (?\u003cpid\u003e[-0-9]+) (?\u003cmsgid\u003e[^ ]+) (?\u003cextradata\u003e(\\[(.*)\\]|-))
      (?\u003cmessage\u003e.+)$\n  Time_Key             time\n  Time_Format          %Y-%m-%dT%H:%M:%S.%L\n  Time_Keep            On\n\n[PARSER]\n  Name                 kube-custom\n  Format               regex\n  Regex                (?\u003ctag\u003e[^.]+)?\\.?(?\u003cpod_name\u003e[a-z0-9](?:[-a-z0-9]*[a-z0-9])?(?:\\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*)_(?\u003cnamespace_name\u003e[^_]+)_(?\u003ccontainer_name\u003e.+)-(?\u003cdocker_id\u003e[a-z0-9]{64})\\.log$\n","plugins.conf":"","streams.conf":""},"kind":"ConfigMap","metadata":{"labels":{"k8s-app":"fluent-bit","kapp.k14s.io/app":"1770839910280958551","kapp.k14s.io/association":"v1.1eef7be45479a3b8c126212f0855b047"},"name":"fluent-bit-config","namespace":"tanzu-system-logging"}}'
    kapp.k14s.io/original-diff-md5: c6e94dc94aed3401b5d0f26ed6c0bff3
  creationTimestamp: "2026-02-11T19:58:30Z"
  labels:
    k8s-app: fluent-bit
    kapp.k14s.io/app: "1770839910280958551"
    kapp.k14s.io/association: v1.1eef7be45479a3b8c126212f0855b047
  name: fluent-bit-config
  namespace: tanzu-system-logging
  resourceVersion: "120059894"
  uid: fb1772d4-bd55-4699-bc45-864acc807f63
[root@fcppjump ~]# k describe pod -n pp-cbops react-app-deployment-cfbc66d7f-w5vcl
Name:             react-app-deployment-cfbc66d7f-w5vcl
Namespace:        pp-cbops
Priority:         0
Service Account:  react-app-sa
Node:             h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-9gq7g/10.244.7.219
Start Time:       Wed, 09 Dec 2026 13:24:50 +0530
Labels:           app=reactive-app
                  pod-template-hash=cfbc66d7f
Annotations:      kubectl.kubernetes.io/restartedAt: 2026-12-09T13:24:49+05:30
                  nodeportlocal.antrea.io: [{"podPort":80,"nodeIP":"10.244.7.219","nodePort":61032,"protocol":"tcp"}]
Status:           Running
IP:               192.168.2.39
IPs:
  IP:           192.168.2.39
Controlled By:  ReplicaSet/react-app-deployment-cfbc66d7f
Containers:
  reactive-container:
    Container ID:   containerd://0dd48420200ee0ef22335ee4fda185f312db81303f9d48c543a6c4a65b48a4fd
    Image:          h06vksharbor.corp.ad.sbi/cbops/react-service:UAT69
    Image ID:       h06vksharbor.corp.ad.sbi/cbops/react-service@sha256:9e4e9352a4e8df4e233fd41e32a8fa81f092ef7ee81fcb37fb7a68c88588098c
    Port:           80/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Wed, 09 Dec 2026 13:24:52 +0530
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-p2wx8 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-p2wx8:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:                      <none>

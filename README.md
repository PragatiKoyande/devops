react-app-deployment-cfbc66d7f-w5vcl   1/1     Running   0          11d
[root@fcppjump ~]# k exec -it react-app-deployment-cfbc66d7f-w5vcl -n pp-cbops -- sh
/ # which curl
/ # curl -v http://loki.logging.svc.cluster.local:3100/ready
sh: curl: not found
/ # wget
BusyBox v1.37.0 (2026-01-10 15:38:28 UTC) multi-call binary.

Usage: wget [-cqS] [--spider] [-O FILE] [-o LOGFILE] [--header STR]
        [--post-data STR | --post-file FILE] [-Y on/off]
        [-P DIR] [-U AGENT] [-T SEC] URL...

Retrieve files via HTTP or FTP

        --spider        Only check URL existence: $? is 0 if exists
        --header STR    Add STR (of form 'header: value') to headers
        --post-data STR Send STR using POST method
        --post-file FILE        Send FILE using POST method
        -c              Continue retrieval of aborted transfer
        -q              Quiet
        -P DIR          Save to DIR (default .)
        -S              Show server response
        -T SEC          Network read timeout is SEC seconds
        -O FILE         Save to FILE ('-' for stdout)
        -o LOGFILE      Log messages to FILE
        -U STR          Use STR for User-Agent header
        -Y on/off       Use proxy
/ # wget -O- http://loki.logging.svc.cluster.local:3100/ready
Connecting to loki.logging.svc.cluster.local:3100 (10.105.69.58:3100)
writing to stdout
ready
-                    100% |*********************************************************************************************************************************************************************************************|     6  0:00:00 ETA
written to stdout


---------------------------------------


[root@fcppjump ~]# k get svc -n logging -o wide
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE    SELECTOR
loki   ClusterIP   10.105.69.58   <none>        3100/TCP   153d   app=loki
[root@fcppjump ~]# k get endpoints -n logging
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME   ENDPOINTS           AGE
loki   192.168.1.32:3100   153d

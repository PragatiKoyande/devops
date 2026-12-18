[root@fcprodkubjump PROD-Deployment]# kubectl exec -it grafana-78644d4775-b7kxx -n prod-cbops -- \
wget -T 5 -S -O- http://192.168.32.22:3100/ready
Connecting to 192.168.32.22:3100 (192.168.32.22:3100)
wget: download timed out
command terminated with exit code 1
[root@fcprodkubjump PROD-Deployment]# k describe networkpolicy -n prod-cbops
Name:         airflow-postgress-db-egress
Namespace:    prod-cbops
Created on:   2026-03-26 19:18:41 +0530 IST
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     <none> (Allowing the specific traffic to all pods in this namespace)
  Not affecting ingress traffic
  Allowing egress traffic:
    To Port: 5435/TCP
    To:
      IPBlock:
        CIDR: 10.190.224.113/32
        Except:
  Policy Types: Egress


Name:         allow-druid-lb
Namespace:    prod-cbops
Created on:   2026-06-04 16:11:30 +0530 IST
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     <none> (Allowing the specific traffic to all pods in this namespace)
  Not affecting ingress traffic
  Allowing egress traffic:
    To Port: 19098/TCP
    To:
      IPBlock:
        CIDR: 10.190.224.81/32
        Except:
    ----------
    To Port: 53/UDP
    To Port: 53/TCP
    To:
      NamespaceSelector: kubernetes.io/metadata.name=kube-system
      PodSelector: k8s-app=kube-dns
  Policy Types: Egress


Name:         allow-egress-to-backend
Namespace:    prod-cbops
Created on:   2026-03-26 13:37:25 +0530 IST
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     <none> (Allowing the specific traffic to all pods in this namespace)
  Not affecting ingress traffic
  Allowing egress traffic:
    To Port: <any> (traffic allowed to all ports)
    To:
      NamespaceSelector: kubernetes.io/metadata.name=backend
    ----------
    To Port: 53/UDP
    To Port: 53/TCP
    To: <any> (traffic not restricted by destination)
  Policy Types: Egress


Name:         allow-ldap-egress
Namespace:    prod-cbops
Created on:   2026-03-24 17:14:24 +0530 IST
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     app=login-backend
  Not affecting ingress traffic
  Allowing egress traffic:
    To Port: 636/TCP
    To:
      IPBlock:
        CIDR: 10.176.53.145/32
        Except:
    To:
      IPBlock:
        CIDR: 10.176.54.30/32
        Except:
    To:
      IPBlock:
        CIDR: 10.176.54.31/32
        Except:
    To:
      IPBlock:
        CIDR: 10.176.54.32/32
        Except:
    To:
      IPBlock:
        CIDR: 10.189.37.135/32
        Except:
    To:
      IPBlock:
        CIDR: 10.189.37.136/32
        Except:
    To:
      IPBlock:
        CIDR: 10.189.37.137/32
        Except:
    To:
      IPBlock:
        CIDR: 10.189.37.138/32
        Except:
  Policy Types: Egress


Name:         allow-oracle-db-egress
Namespace:    prod-cbops
Created on:   2026-03-24 15:39:13 +0530 IST
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     <none> (Allowing the specific traffic to all pods in this namespace)
  Not affecting ingress traffic
  Allowing egress traffic:
    To Port: 1523/TCP
    To:
      IPBlock:
        CIDR: 10.190.224.79/32
        Except:
  Policy Types: Egress


Name:         allow-redis-egress
Namespace:    prod-cbops
Created on:   2026-03-24 19:28:56 +0530 IST
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     app=login-backend
  Not affecting ingress traffic
  Allowing egress traffic:
    To Port: 6379/TCP
    To:
      PodSelector: app=redis-server
  Policy Types: Egress
[root@fcprodkubjump PROD-Deployment]# k get pods -n prod-cbops -o wide
NAME                                   READY   STATUS    RESTARTS   AGE     IP               NODE                                             NOMINATED NODE   READINESS GATES
grafana-78644d4775-b7kxx               1/1     Running   0          32m     192.168.28.48    a2p05vkscbopscls-node-pool-0-48lq6-98525-rfs7l   <none>           <none>
react-app-deployment-ff9c97f75-bscf9   1/1     Running   0          7d19h   192.168.3.63     a2p05vkscbopscls-node-pool-0-48lq6-98525-ktcb6   <none>           <none>
react-app-deployment-ff9c97f75-d8d6n   1/1     Running   0          40h     192.168.13.101   a2p05vkscbopscls-node-pool-0-48lq6-98525-kf8p6   <none>           <none>
[root@fcprodkubjump PROD-Deployment]# k get pods -n logging -o wide
NAME                   READY   STATUS    RESTARTS   AGE   IP              NODE                                             NOMINATED NODE   READINESS GATES
loki-c74d6c988-d5nbm   1/1     Running   0          41m   192.168.32.22   a2p05vkscbopscls-node-pool-0-48lq6-98525-hmscw   <none>           <none>

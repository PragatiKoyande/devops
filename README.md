[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- python -c 'import socket,struct; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(4); q=struct.pack("!HHHHHH",1235,256,1,0,0,0)+b"\x06google\x03com\x00"+struct.pack("!HH",1,1); s.sendto(q,("10.96.0.10",53)); r,_=s.recvfrom(2048); print("DNS response code:",r[3]&15,"(0=NOERROR, 2=SERVFAIL, 3=NXDOMAIN)"); print("Response flags:",hex(struct.unpack("!H",r[2:4])[0]))'
DNS response code: 3 (0=NOERROR, 2=SERVFAIL, 3=NXDOMAIN)
Response flags: 0x8183
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- python -c 'import socket,struct; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(4); q=struct.pack("!HHHHHH",1236,256,1,0,0,0)+b"\x08fincoreuat\x03sbi\x00"+struct.pack("!HH",1,1); s.sendto(q,("10.96.0.10",53)); r,_=s.recvfrom(2048); print("DNS response code:",r[3]&15,"(0=NOERROR, 2=SERVFAIL, 3=NXDOMAIN)"); print("Response flags:",hex(struct.unpack("!H",r[2:4])[0]))'
DNS response code: 1 (0=NOERROR, 2=SERVFAIL, 3=NXDOMAIN)
Response flags: 0x8101

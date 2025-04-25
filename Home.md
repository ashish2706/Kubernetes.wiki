# Welcome to the Kubernetes Voulume wiki!
Container do not have persistent storage and whenever we need to have persistent storage and need to share the data across the container we come up for solution volumes. 
Volumes are flexible storage option that help containers work together and manage data in several ways which make our k8 cluster setup more versatile and powerful. 


Lets dive into k8 volume concept.  Kubernetes volumes are like shared storage spaces for containers in a pod. They're useful for many things:

1. Storing settings from ConfigMaps or Secrets
2. Providing temporary working space for a pod
3. Letting containers in the same pod share files
4. Sharing files between pods, even on different machines
5. Keeping data safe and available, even if a pod restarts or is replaced
6. Giving containers information about their pod (like which namespace it's in)
7. Allowing containers to read files from other container images



Container volumes are important for several key reasons:

Data Persistence

Without volumes, any data inside a container is lost when the container stops or crashes
Volumes ensure important data survives when container starts
Critical for databases, file storage, and stateful applications

Data Sharing

Enables containers within the same pod to share data
Allows different pods to access the same data
Makes collaboration between services possible


To use a volume, specify volume in section 

1. pod's.spec.volume 

To use this defined/declared volume, we can mount this volume into the 

2. spec.containers.[*].volumeMounts

![image](https://github.com/user-attachments/assets/507b149f-8bfc-4fa6-9dd6-e2f753f271fa)

## Introduction to Volumes

1. emptyDir --> Ephemeral storage with in the pod. Follows the lifecycle of the pod. when a pod is terminated its content are also delete. Data follow Pod lifecycle. 
2. local* --> Durable storage with in the specific node. Require setting node affinity to correctly schedule pods on the correct nodes. Preferred over hostPath. Data follow node lifecycle. 

3. persistentVolume -->> Durable storage backed by multiple technologies (e.g cloud storage). Can be statically or dynamically provisioned. 


# Create a Pod having emptyDir/Pod-level volume
```
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  labels:
    app: busybox
    type: stable

spec:
  containers:
  - name: mybusy-boxpod
    image: busybox:stable
    command:
      - 'sh'
      - '-c'
      - 'sleep 3600'
    resources:
      limits:
        memory: "128Mi"
        cpu: "500m"
    volumeMounts: 
    - name: temporary-storage
      mountPath: /usr/share/temp
  
  volumes:
   - name: temporary-storage
     emptyDir: {}

```
List the available pods
```
kc get pods
NAME            READY   STATUS    RESTARTS      AGE
busybox         1/1     Running   0             6s
```

Do exec into the pod
```
kc exec -it busybox -- sh
/ # 
/ # cd /usr/share/temp
/usr/share/temp # 
/usr/share/temp # 
/usr/share/temp # echo "This is the busybox container" > busybox.txt
/usr/share/temp # ls -l
total 4
-rw-r--r--    1 root     root            30 Apr 25 18:53 busybox.txt
/usr/share/temp # 

```

Now do exec into the available container and go to the path and see what you observe ?? 

```
kc exec -it busybox -c mybusy-boxpod -- sh
/ # 
/ # cd /usr/share/temp
/usr/share/temp # ls -l
total 4
-rw-r--r--    1 root     root            30 Apr 25 18:53 busybox.txt
/usr/share/temp # 
```
Since the emptyDir is the storage at the pod level, we will see the same output even if we see the created file from within the container or outside the container i.e, pod. 

## Create a Pod with 2 container specification having write permission on the Pod volume for one container and read-only permission for other container. 

```
apiVersion: v1
kind: Pod
metadata:
  name: webservers
  labels:
    app: httpd-nginx
    type: web-server

spec:
  containers:
  - name: apache-writer
    image: httpd
    command:
      - 'sh'
      - '-c'
      - 'sleep 3600'
    resources:
      limits:
        memory: "128Mi"
        cpu: "500m"
    volumeMounts: 
    - name: temporary-storage
      mountPath: /usr/share/temp
  

  - name: nginx-reader
    image: nginx
    command:
      - 'sh'
      - '-c'
      - 'sleep 3600'
    resources:
      limits:
        memory:  "128Mi"
        cpu: "500m"
    volumeMounts: 
    - name: temporary-storage
      mountPath: /temp
      readOnly: true

  volumes:
   - name: temporary-storage
     emptyDir: {}
```

```
kc get pods
NAME         READY   STATUS    RESTARTS      AGE
busybox      1/1     Running   0             45m
webservers   2/2     Running   4 (27m ago)   148m


kc describe pod webservers
Name:             webservers
Namespace:        default
Priority:         0
Service Account:  default
Node:             ip-192-168-11-110.ec2.internal/192.168.11.110
Start Time:       Fri, 25 Apr 2025 22:05:38 +0530
Labels:           app=httpd-nginx
                  type=web-server
Annotations:      <none>
Status:           Running
IP:               192.168.21.123
IPs:
  IP:  192.168.21.123
Containers:
  apache-writer:
    Container ID:  containerd://a08a54abf7fdb9a5da06905f391940338335af81080045cdce50ad157ac482a7
    Image:         httpd
    Image ID:      docker.io/library/httpd@sha256:4564ca7604957765bd2598e14134a1c6812067f0daddd7dc5a484431dd03832b
    Port:          <none>
    Host Port:     <none>
    Command:
      sh
      -c
      sleep 3600
    State:          Running
      Started:      Sat, 26 Apr 2025 00:05:39 +0530
    Last State:     Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Fri, 25 Apr 2025 23:05:39 +0530
      Finished:     Sat, 26 Apr 2025 00:05:39 +0530
    Ready:          True
    Restart Count:  2
    Limits:
      cpu:     500m
      memory:  128Mi
    Requests:
      cpu:        500m
      memory:     128Mi
    Environment:  <none>
    Mounts:
      /usr/share/temp from temporary-storage (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-z56fl (ro)
  nginx-reader:
    Container ID:  containerd://c7130535749c06196aabcbb5597263b1627e82cd55bb983ab4b7d54b595ec885
    Image:         nginx
    Image ID:      docker.io/library/nginx@sha256:5ed8fcc66f4ed123c1b2560ed708dc148755b6e4cbd8b943fab094f2c6bfa91e
    Port:          <none>
    Host Port:     <none>
    Command:
      sh
      -c
      sleep 3600
    State:          Running
      Started:      Sat, 26 Apr 2025 00:05:40 +0530
    Last State:     Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Fri, 25 Apr 2025 23:05:40 +0530
      Finished:     Sat, 26 Apr 2025 00:05:40 +0530
    Ready:          True
    Restart Count:  2
    Limits:
      cpu:     500m
      memory:  128Mi
    Requests:
      cpu:        500m
      memory:     128Mi
    Environment:  <none>
    Mounts:
      /temp from temporary-storage (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-z56fl (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  temporary-storage:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:     
    SizeLimit:  <unset>
  kube-api-access-z56fl:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   Guaranteed
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason   Age                 From     Message
  ----    ------   ----                ----     -------
  Normal  Pulling  28m (x3 over 148m)  kubelet  Pulling image "httpd"
  Normal  Created  28m (x3 over 148m)  kubelet  Created container: apache-writer
  Normal  Started  28m (x3 over 148m)  kubelet  Started container apache-writer
  Normal  Pulled   28m                 kubelet  Successfully pulled image "httpd" in 138ms (138ms including waiting). Image size: 58508723 bytes.
  Normal  Pulling  28m (x3 over 148m)  kubelet  Pulling image "nginx"
  Normal  Created  28m (x3 over 148m)  kubelet  Created container: nginx-reader
  Normal  Started  28m (x3 over 148m)  kubelet  Started container nginx-reader
  Normal  Pulled   28m                 kubelet  Successfully pulled image "nginx" in 135ms (135ms including waiting). Image size: 72403299 bytes.
```

Now there are two containers this time which has been launched from the yaml manifest file. Explore the concept of "emptyDir" volume with the help of writer and reader example. 


```
kc exec -it webservers -c apache-writer -- sh
# cd /usr/share/temp
# echo "This is the apache-writer container writing some content to pod level volume" > apache-writer.txt
# 
# ls -l
total 4
-rw-r--r-- 1 root root 77 Apr 25 19:07 apache-writer.txt
```

Now Login to NGINX container and create a file like we did just now. 

```
kc exec -it webservers -c nginx-reader -- sh
# 
# cd /temp
# ls -l
total 4
-rw-r--r-- 1 root root 77 Apr 25 19:07 apache-writer.txt
# 
# echo "This is the nginx-reader container" > nginx-reader.txt
sh: 6: cannot create nginx-reader.txt: Read-only file system
# 
```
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

## Create a Pod with 2 container specification having write permission on the Pod volume for one container and readonly permission for other container. 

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

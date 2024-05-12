## 介紹

Kubernetes（簡稱 k8s）是一個開源的容器編排平台，用於自動部署、擴展和管理容器化應用程序。它由 Google 團隊設計並於 2014 年開源，現在由 Cloud Native Computing Foundation (CNCF) 維護。Kubernetes 提供了一個框架來運行分佈式系統，並以高效率、可擴展性和彈性的方式處理應用部署和擴展。

## 雲端服務的支持(Cloud Neutral)

目前主流的雲端服務都支持K8S，包括Google Cloud Platform、Azure、Amazon Web Server

## k8s的組件

## Node

Node為K8S中的節點，每一個節點都代表一台機器(可以是實體機器或虛擬機器)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/cab3520a-2717-4ad5-8ee6-bde906f6e833/c28526a5-1238-466c-b2b8-39317c99fa34/Untitled.png)

### Deployment

### Pod

**Pod** 是最基本的運行單元。一個 Pod 可以包含一個或多個容器（通常是 Docker 容器）。在 Pod 中運行的容器共享存儲、網絡地址和調度生命周期，它們被設計為協同運作

### **Replicaset**

在 Kubernetes (k8s) 中，**ReplicaSet** 是一个确保指定数量副本的 Pod 始终在运行的控制器。ReplicaSet 的主要目的是提供 Pod 的冗余和负载均衡。如果某个 Pod 因为任何原因崩溃或删除，ReplicaSet 将自动创建新的 Pod 来替换它，以维持配置中定义的副本数目。这种特性使得 Kubernetes 应用可以获得更高的可用性和容错能力。

## Service

**`Service`** 是一種非常重要的資源，它提供了一種抽象方式來暴露應用程序運行的一組 Pod 為網路服務。由於 Pod 可以動態創建和銷毀，它們的 IP 地址可能會發生變化。因此，直接使用 Pod IP 地址來通信不僅不實際，也不穩定。Service 通過提供一個持久的 IP 地址和 DNS 名稱來解決這個問題，從而隔離了後端 Pod 的變化對前端消費者的影響。

**Service三種類型**

1. ClusterIp
    
    这是默认的 Service 类型。ClusterIP 为 Service 提供一个内部的 IP 地址，使得 Service 只能在集群内部访问，不能从集群外部访问。
    
2. NodePort
    
    NodePort 类型的 Service 使得你可以通过每个 Node（节点）的 IP 地址和一个静态端口（NodePort）从集群外部访问一个 Service。
    
3. LoadBalancer
    
    LoadBalancer 类型的 Service 旨在提供从外部网络到 Kubernetes 集群内部服务的负载均衡入口
    

## 命令

kubectl為kubernates的命令介面工具，可用來與K8S Cluster的控制API進行溝通

## 

### **kubectl describe**

**`kubectl describe`** 命令用于获取 Kubernetes 中一个或多个具体资源的当前状态和详细信息。这包括运行时的配置细节、最近的事件等。

```java
kubectl describe deployment hello-world-rest-api
```

### kubectl explain

用于获取 Kubernetes 资源的详细信息和其 API 字段的说明。这个命令非常有用，特别是在你需要理解特定 Kubernetes 资源（如 Pods, Deployments, Services 等）的各种配置选项和属性时。

```java
kubectl explain pods
```

### kubectl get pods

取得Pods

### kubectl  delete pods (刪除Pod)

```java

```

### kubectl create deployment(建立一個應用部屬)

```java
kubectl create deployment hello-world-rest-api --image=in28min/hello-world-rest-api:0.0.1.RELEASE
```

image 指令使用的docker image

### kubectl expose deployment (暴露一個服務)

```java
kubectl expose deployment hello-world-rest-api --type=LoadBalancer --port=8080
```

`port`指定服務端口

`type`指令服務類型，LoadBalancer 為雲服務提供的負載均衡

### Kubectl scale deployment (設定Pod最小數量)

```java
kubectl scale deployment hello-world-rest-api --replicas=3
```

`replicas`Pod的最小數量

### kubectl get events(列出 Kubernetes 集群中发生的事件)

在 Kubernetes 中，事件是系统中发生的重要时间的记录，如 Pod 的调度、启动、重启、容器的创建或启动失败等。这些事件有助于了解集群的操作状态和诊断可能出现的问题。

```java
kubectl get events
```

```java
kubectl get events --sort-by=metadata.creationTimestamp
```

--sort-by 排序

metadata.creationTimestamp 事件建立時間

### kubectl set image (更新 Kubernetes 部署中的容器映像)

```java
kubectl set image deployment hello-world-rest-api hello-world-rest-api=in28min/hello-world-rest-api:0.0.2.RELEASE
```

這段 **`kubectl`** 指令用於更新 Kubernetes 部署中的容器映像。具體來說，這條指令做了以下幾件事：

1. **指令目標**：**`kubectl set image`** 是 Kubernetes 命令行工具 **`kubectl`** 的一部分，用於更新一個或多個資源的映像。在這個指令中，目標資源是一個部署（deployment）。
2. **指定部署**：指令中的 **`deployment hello-world-rest-api`** 指定了要更新映像的部署名稱是 **`hello-world-rest-api`**。
3. **容器和映像設定**：**`hello-world-rest-api=**in28min/hello-world-rest-api:0.0.2.RELEASE` 這部分指定了部署中名為 **`hello-world-rest-api`** 的容器應該更新到新的映像 `in28min/hello-world-rest-api:0.0.2.RELEASE`

總結來說，這條指令的作用是將 Kubernetes 部署 **`hello-world-rest-api`** 中的容器 **`hello-world-rest-api`** 更新為映像 `in28min/hello-world-rest-api:0.0.2.RELEASE`。這種更新通常用於部署新版本的應用或修正，並即時應用於運行的系統中。在生產環境中，這樣的更新可以實現無停機部署。

**Zero-downtime Deployment**

佈署程式時不會造成停機

Rolling Update

滾動式更新，是kubernates的預設佈署策略，會逐一的啟動新的pod，然後逐一關閉舊的pod

### **Master Node（主節點）**

Master Node 是 Kubernetes 集群的控制平面，負責整個集群的管理和調度。主節點的主要職能包括：

1. **API Server（kube-apiserver）**：
    - Kubernetes API 的服務入口，所有的操作和通訊都要通過 API Server。
    - 處理集群內部的各種資源（pods、服務賬戶、服務類型等）的創建、修改、刪除操作。
2. **Cluster Scheduler（kube-scheduler）**：
    - 負責調度容器應用（pods）到合適的 worker node。
    - 根據資源需求、硬性/軟性限制條件等因素選擇最適節點。
3. **Controller Manager（kube-controller-manager）**：
    - 管理控制器，這些控制器負責處理集群內的標準狀態，例如確保所需的 pod 副本數量。
    - 處理節點失敗、端點創建等事件。
4. **etcd**：
    - 一個輕量級、分布式的鍵值存儲，用於保存所有集群數據。
    - 這是 Kubernetes 的主要數據存儲，用來存儲運行狀態和配置。

### **Worker Node（工作節點）**

Worker Nodes 是運行容器化應用的機器。它們的主要職能包括：

1. **Kubelet**：
    - 負責管理 Pod 和其中的容器，這些 Pod 是由 API Server 指派的。
    - 報告節點和 Pod 狀態給 master。
2. **Kube-proxy**：
    - 網絡代理，實現 pod 網絡服務的部分網絡規則。
    - 處理節點內的網絡通訊，例如負載均衡和轉發。
3. **Container Runtime**：
    - 容器運行時環境，如 Docker、containerd 等。
    - 負責實際運行容器。
    

## 如何提取k8s應用檔

```java
kubectl get deployment {name} -o yaml >> deployment.yaml
```

提取的設定檔可以不同元件合併在同一份，要使用`- - -`作分隔

一個設定檔範例

```yaml
# Deployment設定
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: currency-exchange # 元件標籤
  name: currency-exchange
  namespace: default
spec:
  replicas: 2
  selector: # Label selector for pods
    matchLabels:
      app: currency-exchange # 所匹配到的標籤
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template: # Template describes the pods that will be created.
    metadata:
      labels: # Map of string keys and values that can be used to organize and categorize (scope and select) objects. May match selectors of replication controllers and services. More info:
        app: currency-exchange
    spec:
      containers:
      - image: andy880712/mmv3-currency-exchange-service:0.0.11-SNAPSHOT
        imagePullPolicy: Always
        name: mmv3-currency-exchange-service
        resources:
          limits:
            cpu: 500m
            ephemeral-storage: 1Gi
            memory: 2Gi
          requests:
            cpu: 500m
            ephemeral-storage: 1Gi
            memory: 2Gi
---
# Service 設定
apiVersion: v1
kind: Service
metadata:
  labels:
    app: currency-exchange
  name: currency-exchange
  namespace: default
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 8000
  selector:
    app: currency-exchange
  sessionAffinity: None # Session 親和性
  type: LoadBalancer

```

## 如何刪除特定標籤的元件

```java
kubectl delete all -l app=currency-exchange
```

delete all 刪除所有資源 包含deployment、pod、replica sets、service..等

-l 標籤選擇器

## 從文件中創建或更新元件

```yaml
kubectl apply -f <filename>
```

## **Google Cloud 指令列介面 (gcloud CLI)**

可以直接在指令列上或透過使用 Google Cloud CLI 的指令碼建立及管理 Google Cloud 資源與服務。這項服務不僅提供廣泛的平台相容性和服務涵蓋範圍，還可讓您更快執行常見平台工作，並大規模控管雲端資源。

# 探針(Probe)

配置探針(Liveness Probe & Readiness Probe)

在 Kubernetes 中，探针（Probes）是一种机制，用于定期检查容器内的进程健康状态。Kubernetes 提供了三种类型的探针：

1. **存活探针（Liveness Probes）**：
    - 用来确定容器是否还在运行。如果存活探针失败，kubelet 会杀死容器，并根据容器的重启策略决定是否重启容器。
    - 例如，如果一个应用陷入死锁，存活探针可以帮助识别这个问题，并自动重启应用恢复服务。
2. **就绪探针（Readiness Probes）**：
    - 用来确定容器是否准备好接受流量。如果就绪探针失败，该容器的 IP 地址会从服务所有的 Endpoints 中移除，不再接收新的流量。
    - 这种类型的探针对于确保流量只被发送到已准备好处理请求的容器至关重要。
3. **启动探针（Startup Probes）**：
    - 用于确定容器内的应用是否已成功启动。如果设置了启动探针，系统将等待启动探针成功后才会开始进行存活或就绪检查。
    - 启动探针特别适用于启动时间较长的应用，避免过早地执行存活或就绪检查导致不必要的重启。

### **探针的检查方式**

探针可以通过以下几种方式来检查容器的状态：

- **HTTP GET**：kubelet 通过执行 HTTP GET 请求来检查容器的健康。如果响应的状态码是成功的（200-399），则认为探针成功。
- **TCP Socket**：kubelet 尝试建立 TCP 连接到容器的指定端口。如果成功建立连接，则认为探针成功。
- **Exec**：kubelet 在容器内执行指定的命令。如果命令退出状态为 0，则认为探针成功。

## Rollout (查看更新版本或狀態)

**`kubectl rollout`** 命令是 Kubernetes 中用于管理应用部署的一组命令。它主要用于控制、监视和管理部署的滚动更新过程。以下是 **`kubectl rollout`** 命令的几个主要用途和相关子命令：

1. **查看状态（`kubectl rollout status`）**：
    - 这个命令用于查看特定资源（如 Deployment、DaemonSet 或 StatefulSet）的滚动更新状态。它可以告诉你更新是否成功，以及当前的更新进度。
    - 例子：**`kubectl rollout status deployment/myapp`**
2. **暂停/恢复更新（`kubectl rollout pause` 和 `kubectl rollout resume`）**：
    - **`pause`** 命令可以暂停资源的滚动更新，这在你想要暂停更新过程，手动干预或修改配置之前很有用。
    - **`resume`** 命令用于恢复之前被暂停的滚动更新。
    - 例子：**`kubectl rollout pause deployment/myapp`** 和 **`kubectl rollout resume deployment/myapp`**
3. **回滚更新（`kubectl rollout undo`）**：
    - 如果最新的更新导致问题，你可以使用 **`undo`** 命令将部署回滚到以前的版本。这是一个非常重要的特性，可以帮助快速恢复到已知良好的状态。
    - 例子：**`kubectl rollout undo deployment/myapp`**
    - 也可以指定回滚到特定的历史版本：**`kubectl rollout undo deployment/myapp --to-revision=2`**
4. **查看历史（`kubectl rollout history`）**：
    - **`history`** 命令列出了特定资源的滚动更新历史，这可以帮助你了解过去的变更和版本。
    - 例子：**`kubectl rollout history deployment/myapp`**

# 如何實現自動擴展(Auto Scale)

### Horizontal Pod Autoscaler

Kubernetes 的 HPA（Horizontal Pod Autoscaler）是一个自动化的系统组件，它能够根据定义的指标（如 CPU 使用率或其他应用特定的自定义指标）自动调整 Pod 的数量。HPA 的主要目的是使得在负载变化时，应用能够保持高效和稳定的运行。通过动态调整 Pod 数量，HPA 有助于应对突然增加的流量或减少不必要的资源使用。

### **工作原理**

HPA 会周期性地检查关联资源（如 Deployment 或 ReplicaSet）的指标。根据这些指标相对于用户设定的目标值，HPA 会自动增加或减少 Pod 的副本数量。例如，如果目标是保持 CPU 使用率不超过 50%，而当前平均 CPU 使用率超过这个目标，则 HPA 会增加 Pod 的数量，反之则减少。

### **使用场景**

HPA 特别适用于负载波动大的应用，如：

- 网页服务器，在用户访问高峰时自动扩展以保持响应时间。
- 数据处理应用，根据作业的需求动态调整资源，以保持处理效率。
- 任何需要根据实时数据动态调整计算资源的应用。

## Command

### **查看 HPA**

1. **查看现有的 HPA**：这个命令将列出当前命名空间中的所有 HPA。
    
    ```bash
    bashCopy code
    kubectl get hpa
    
    ```
    

### **查看 HPA 详细信息**

1. **查看特定 HPA 的详细信息**：这个命令提供 **`myapp-hpa`** 的详细状态和事件历史，包括它如何调整 Pod 数量。
    
    ```bash
    bashCopy code
    kubectl describe hpa myapp-hpa
    ```
    

### **修改 HPA**

1. **编辑 HPA**：这个命令会打开编辑器，允许你直接修改 HPA 的配置。你可以改变如最大/最小副本数、目标 CPU 使用率等设置。
    
    ```bash
    bashCopy code
    kubectl edit hpa myapp-hpa
    
    ```
    

### **删除 HPA**

1. **删除 HPA**：
    
    ```bash
    bashCopy code
    kubectl delete hpa myapp-hpa
    
    ```
    

### **示例 YAML 配置**

这是一个基本的 HPA 配置示例，它根据 CPU 使用率自动调整 Pod 数量：

```yaml
yamlCopy code
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp-deployment
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50

```
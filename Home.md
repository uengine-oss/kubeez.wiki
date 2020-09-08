# Kuber-Ez 사용자 가이드

## 기본 설치

### 1. Standalone Mode
###### If you want to use the KuberEz for simply drawing models and generating Yaml, you only need to run front-end server

```
npm install
npm run serve
```
or
```
docker run --name="kuberEz" -p 8081:8080 -d ohsy818/kuber-ez
```


###### 실행 화면 (localhost:8081 접속)
![image](https://user-images.githubusercontent.com/48265118/92222813-8501f280-eeda-11ea-9c0b-9b6c6d6ce45f.png)


### 2. Full-fledged Mode
###### If you want to use KuberEz for managing your clusters, you have to run all the components of KuberEz in a Kubernetes cluster

1. KuberEz, API-Server, Webkubectl 배포
```
kubectl create -f https://raw.githubusercontent.com/uengine-oss/kuber-ez/master/kubernetes/deploy.yaml
```
2. ingress-nginx-controller 배포
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/static/provider/cloud/deploy.yaml
```

3. Ingress IP를 확인한다.
```
kubectl get ingress
# NAME      HOSTS                       ADDRESS          PORTS   AGE
# kuberez   kuberez.io,api.kuberez.io   35.225.135.251   80      39m
```

4. host와 Ingress IP가 포워딩되도록 hosts 파일을 수정한다.
```
xx.xx.xx.xx kuberez.io api.kuberez.io
```

###### 실행 화면(kuberez.io 접속)
![image](https://user-images.githubusercontent.com/48265118/92230281-d368be80-eee5-11ea-90f9-295a246ede69.png)



## UI 사용법

### Snapshots
![kuberEz_ui2](https://user-images.githubusercontent.com/48265118/92429611-6e56e680-f1cd-11ea-9397-da718947d8d4.png)

#### 1. k8s object palette
- 쿠버네티스 오브젝트 팔레트로 각 카테고리에서 모델링할 오브젝트를 찾아 클릭하여 캔버스에 객체를 생성할 수 있다.

#### 2. manage cluster, deploy, code preview button
- 왼쪽부터 클러스터 관리, 디플로이, Code Preview 버튼이다. 
- 클러스터 관리 버튼을 클릭시 화면에서 사용할 클러스터를 등록 및 삭제, 선택할 수 있다.
- 디플로이 버튼을 클릭시 선택된 클러스터에 객체를 배포할 수 있다.
- Code Preview 버튼을 클릭시 캔버스에 모델링된 모든 객체의 Yaml을 template별로 확인할 수 있다. (e.g. Separate File per kind, Helm)
- Code의 Download Archive 클릭시 객체의 Yaml 파일을 template별로 다운 받을 수 있다.

#### 3. Web Kubectl
- kuberentes CLI 커멘드 명령어를 출력하는 shell 영역으로 객체의 컨텍스트 메뉴에서 Terminal Open을 클릭시 화면에 호출된다.
- 객체의 컨텍스트 메뉴에서 명령어를 클릭시 호출된 화면에 명령어가 출력되어 쿠버네티스 명령어 기능을 학습할 수 있다.


### Palette Category Object

|          Category         |          Object         |                       |                 |                    |                |           |      |           |                  |          |
|:-------------------------:|:-----------------------:|-----------------------|-----------------|--------------------|----------------|-----------|------|-----------|------------------|----------|
| Workload                  | Namespace               | Deployment            | Replicaset      | Pod                | StatefulSet    | DaemonSet |      |           |                  |          |
| Routing                   | Service                 | Ingress               |                 |                    |                |           |      |           |                  |          |
| Persistence               | PersistentVolume        | PersistentVolumeClaim | StorageClass    |                    |                |           |      |           |                  |          |
| Autoscaler                | HorizontalPodAutoScaler |                       |                 |                    |                |           |      |           |                  |          |
| Job                       | Job                     | CronJob               |                 |                    |                |           |      |           |                  |          |
| Configuration             | ConfigMap               | Secret                |                 |                    |                |           |      |           |                  |          |
| Role Based Access Control | Role                    | RoleBinding           | ClusterRole     | ClusterRoleBinding | ServiceAccount |           |      |           |                  |          |
| Istio                     | Gateway                 | VirtualService        | DestinationRule | ServiceEntry       | Sidecar        | Quota     | Rule | QuotaSpec | QuotaSpecBinding | MemQuota |
| Knative                   | Service                 |                       |                 |                    |                |           |      |           |                  |          |
| Argo                      | Workflow                |                       |                 |                    |                |           |      |           |                  |          |

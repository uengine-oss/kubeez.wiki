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
###### Kubernetes 서버에 배포 하기 위해선 Kubernetes Cluster가 필요하다.

### 0. 사용자의 Kubernetes Cluster 등록

> 1. 우측 상단의 톱니바퀴 버튼을 클릭한다.
> 2. +버튼을 클릭하여 팝업창에 클러스터 정보를 입력하고 SAVE 버튼을 누른다.
> 3. 등록된 클러스터를 클릭한다.

### 1. Deployment 생성

> 1. k8s 팔레트의 Workload 카테고리에서 Deployment를 클릭한다.
> 2. 해당 Deployment 객체를 더블클릭하여 프로퍼티 편집창을 오픈한다. UI 편집기를 통해 Deployment의 name, replicas, image, port 번호를 설정한다.

### 2. Service 생성

> 1. k8s 팔레트의 Routing 카테고리에서 Service를 클릭한다.
> 2. 해당 Service 객체를 더블클릭하여 프로퍼티 편집창을 오픈한다. UI 편집기를 통해 Service의 name, 서비스 할 App name, 서비스 port, 서비스 target port, 서비스 type을 설정한다.
> 3. Service 객체의 화살표 연결선 이미지를 클릭하여 Deployment 객체에 연결할 경우 Deployment 객체의 name과 port가 Service의 App name, target port에 자동으로 설정된다.

### 3. Volume 생성

> 1. k8s 팔레트의 Persistence 카테고리에서 Persistent Volume을 클릭한다.
> 2. 해당 Volume 객체의 편집창을 통해 Volume의 name, Access Mode, Storage, Reclaim Policy, Volume Mode를 설정한다.




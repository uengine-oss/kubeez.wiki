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
# NAME      HOSTS                                             ADDRESS          PORTS   AGE
# gateway   kuberez.io,api.kuberez.io,webkubectl.kuberez.io   [IP]             80      3h42m
```

4. host와 Ingress IP가 포워딩되도록 hosts 파일을 수정한다.
```
xx.xx.xx.xx kuberez.io api.kuberez.io webkubectl.kuberez.io
```

###### 실행 화면(kuberez.io 접속)
![image](https://user-images.githubusercontent.com/48265118/92230281-d368be80-eee5-11ea-90f9-295a246ede69.png)



## UI 사용법
###### Kubernetes 서버에 배포 하기 위해선 Kubernetes Cluster가 필요하다.

### 0. 사용자의 Kubernetes Cluster 등록

> 1. 우측 상단의 톱니바퀴 버튼을 클릭한다.
> 2. +버튼을 클릭하여 팝업창에 클러스터 정보를 입력하고 SAVE 버튼을 누른다.
> 3. 등록된 클러스터를 클릭한다.

### 1. Deployment 생성 및 배포

> 1. k8s 팔레트의 Workload 카테고리에서 Deployment를 선택한다.
> 2. 해당 Deployment 객체를 더블클릭하여 프로퍼티 편집창을 오픈한다. UI 편집기를 통해 쿠버네티스 객체의 yaml를 직접 편집할 수 있다.
> 3. 우측 상단의 Deploy 버튼을 클릭하여 등록된 클러스터에 배포한다.
> 4. 객체의 컨텍스트 메뉴에서 Terminal Open을 클릭하여 화면 하단에 터미널창이 생성되는지 확인한다.
> 5. 컨텍스트 메뉴에서 Get Deployment 메뉴를 클릭하여 터미널창에서 명령어가 실행되는지 확인한다.

### 2. Service 배포

> 1. k8s 팔레트의 Routing 카테고리에서 Service를 선택한다.
> 2. 해당 Service 객체를 더블클릭하여 프로퍼티 편집창을 오픈한다. UI 편집기를 통해 Service yaml을 편집한다.


# Kuber-Ez 사용자 가이드

## 기본 설치

### Standalone Mode
```
npm install
npm run serve
```
or
```
docker run --name="kuberEz" -p 8081:8080 -d ohsy818/kuber-ez
```
### Full-fledged Mode
```
kubectl create -f https://raw.githubusercontent.com/uengine-oss/kuber-ez/master/kubernetes/deploy.yaml
```

실행 화면

![image](https://user-images.githubusercontent.com/48265118/92088433-d42b2300-ee07-11ea-87d7-03fcf754484d.png)

## UI 사용법

###### 배포를 하기 위해선 Kubernetes Cluster가 필요하다.

### 0. 사용자의 Kubernetes Cluster 등록

> 1. 우측 상단의 톱니바퀴 버튼을 클릭한다.
> 2. +버튼을 클릭하여 팝업창에 클러스터 정보를 입력하고 SAVE 버튼을 누른다.
> 3. 등록된 클러스터를 클릭한다.

### 1. Deployment 생성 및 배포

> 1. Kubernetes 오브젝트 팔레트의 Workload 카테고리에서 Deployment를 선택한다.
> 2. 해당 Deployment 오브젝트를 더블클릭하여 프로퍼티 편집창을 오픈한다. UI code 편집기를 통해 쿠버네티스 객체의 yaml를 직접 편집할 수 있다.
> 3. 객체의 컨텍스트 메뉴에서 Terminal Open을 클릭하여 화면 하단에 터미널창이 생성되는지 확인한다.


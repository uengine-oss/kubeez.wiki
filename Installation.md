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



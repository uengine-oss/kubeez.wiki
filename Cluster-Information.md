### Test Case #0. 사용자가 등록할 클러스터 설정 정보를 확인합니다.
<hr/>

#### 0-1. 쿠버네티스 클러스터 서버 정보 확인
#### 0-1-1. kubectl config view 명령어를 통해 클러스터의 API 주소를 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/97250077-813e7c80-1848-11eb-8f6e-1252c207c97a.png">

 > - 터미널 창을 오픈합니다. (로컬 minikube를 사용한다면 cmd, GCP를 사용한다면 SDK)
 > - kubectl config view 명령어 입력 후 cluster의 server를 확인합니다.

#### 0-1-2. ServiceAccount를 생성하고 권한을 부여하여 Token 값을 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/97251171-b3e97480-184a-11eb-8563-4134e1bcc594.png" width="80%">
<img src="https://user-images.githubusercontent.com/48265118/97252360-24919080-184d-11eb-9457-37f3d7dde79b.png">
<img src="https://user-images.githubusercontent.com/48265118/97252367-26f3ea80-184d-11eb-9f0d-1e6c328bfcac.png" width="80%">

 > - 다음 명령어를 입력하여 Token 값을 얻어냅니다.
 > - kubectl create sa <<유저명>>
 > - kubectl create clusterrolebinding cluster-admin-binding --clusterrole=cluster-admin --serviceaccount=default:<<유저명>>
 > - kubectl describe sa <<유저명>>
 > - kubectl describe secret <얻어낸 Tokens: e.g. test-token-wq7vq>

#### 0-1-3. 확인한 API-Server 정보와 Token 값은 Manage Clusters에서 사용할 클러스터로 등록합니다.
<img src="https://user-images.githubusercontent.com/48265118/97257744-231a9500-185a-11eb-9eff-5735a34187b5.png" width="70%">

<br/>
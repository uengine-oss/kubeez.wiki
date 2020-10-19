### Use Case #0. 사용할 클러스터 정보를 확인합니다.
<hr/><br/>

#### 0-1. 클러스터 정보 확인
#### 0-1-1. kubectl config view 명령어를 통해 클러스터의 API 주소를 확인합니다.
<img src="" width="">

 > - kubectl config view 명령어 입력 후 config yaml에서 사용할 cluster의 server를 확인합니다.

#### 0-1-2. 서비스 어카운트를 생성하고 권한을 부여하여 클러스터의 Token 값을 확인합니다.
<img src="" width="">

 > - kubectl create sa <<유저명>> 명령어를 통해 서비스 어카운트 생성합니다.
 > - kubectl create clusterrolebinding cluster-admin-binding --clusterrole=cluster-admin --serviceaccount=default:<<유저명>> 명령어를 통해 권한을 생성합니다.
 > - kubectl describe sa <<유저명>> 명령어 입력 후 항목의 Tokens 값을 확인합니다.
 > - kubectl describe secret <얻어낸 Tokens: e.g. <<유저명>>-token-w5dzt> 명령어 입력 후 항목의 token 값을 확인합니다.

<br/><br/>
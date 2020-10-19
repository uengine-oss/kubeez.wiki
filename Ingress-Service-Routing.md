### Use Case #2. API Gateway 단일 창구를 통해, 요청 패스 기반(Path based)으로 서비스가 분기되도록 설정합니다.
<hr/><br/>

#### 2-1. API Gateway 생성 및 설정
#### 2-1-1. 오브젝트 팔레트에서 Routing의 Ingress 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93407446-2f134e80-f8cd-11ea-909b-ce7bb66ecfbb.png" width="60%">

 > - Routing에 마우스를 hover하였을 때 나타난 객체들 중 Ingress를 클릭합니다.

#### 2-1-2. 캔버스에 그려진 Ingress 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/93408700-240ded80-f8d0-11ea-8975-38353cf7d8d2.png" width="70%">

 > - Ingress 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: api-gateway<br/>
<br/>

#### 2-2. API Gateway와 서비스 연결
#### 2-2-1. 캔버스에 그려진 Ingress 객체를 Service 객체와 연결합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93409403-cbd7eb00-f8d1-11ea-8016-61226a70a568.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93409413-ced2db80-f8d1-11ea-8946-e45257577206.png" width="40%">
</p>

> - Ingress 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
> - 연결 점선이 나타나면 Service 객체를 클릭합니다.
> - 화살표 방향이 Service를 향한 연결 실선이 나타났는지 확인합니다.

#### 2-2-2. 요청 패스 기반으로 서비스가 분기되도록 설정합니다.
<img src="https://user-images.githubusercontent.com/48265118/93409415-ced2db80-f8d1-11ea-9ccc-add3ff1f98e5.png" width="70%">

> - Ingress와 Service의 연결선을 더블클릭하여 연결 프로퍼티 편집창을 호출합니다.
> - 각 연결선의 Service Path는 다음과 같이 입력합니다.
   >> Service Path: /orders<br/><hr/>
   >> Service Path: /products<br/><hr/>
   >> Service Path: /deliveries<br/>
<br/>

#### 2-3. Yaml 확인 및 클라우드 배포
#### 2-3-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/93414573-8a007200-f8dc-11ea-8eb4-06ef5ab07e6f.png" width="50%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 2-3-2. 메뉴 영역에서 Deploy 버튼을 클릭하여 객체를 배포합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413385-22492780-f8da-11ea-8c44-34605e630f44.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93413386-22e1be00-f8da-11ea-9a3a-09d9ccd469fb.png" width="30%">
</p>

 > - 배포 전 클러스터 정보를 확인하고 Deploy를 클릭합니다.
<br/>

#### 2-4. kubectl CLI
##### 2-4-1. Shell 영역에서 kubectl get ing 명령어로 배포를 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93414876-33dffe80-f8dd-11ea-95a6-f1079298e9f5.png" width="70%">

 > - kubectl get ingress -n default 명령어 입력 후 Ingress 객체가 정상적으로 배포되었는지 확인합니다.

<br/><br/>
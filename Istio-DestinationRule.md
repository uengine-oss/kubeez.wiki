### Test Case #7. 상품 서비스에 장애 발생시, 장애전파를 사전 차단하기 위해, Istio의 Circuit Breaker를 적용하여 서비스의 Resilency를 높이는 전략을 적용합니다.
<hr/><br/>

#### 7-1. Istio DestinationRule 생성
#### 7-1-1. 오브젝트 팔레트에서 Istio의 DestinationRule 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93853689-45ffd980-fcef-11ea-8e96-9312e3a5ef91.png" width="70%">

#### 7-1-2. 캔버스에 그려진 DestinationRule 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/97149842-a4b5e880-17b0-11eb-94ab-e9659801bc18.png" width="70%">

 > - DestinationRule 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: dr-product<br/>
   >> Version: version1<br/>

<br/>

#### 7-2. DestinationRule와 Service 연결
#### 7-2-1. DestinationRule과 Service 객체를 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/97149855-a8e20600-17b0-11eb-9f42-6806c60fc904.png" width="70%">

 > - dr-product 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 product-svc 객체를 클릭합니다.
 > - 연결선이 생기면 dr-product 객체를 더블클릭하여 spec.host에 Service 객체의 Name: product-svc 가 주입되었는지 확인합니다.

<br/>

#### 7-3. Yaml 확인 및 클라우드 배포
#### 7-3-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/97154383-26a91000-17b7-11eb-9f41-7535075bd7c4.png" width="50%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 7-3-2. 메뉴 영역에서 Deploy 버튼을 클릭하여 객체를 배포합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413385-22492780-f8da-11ea-8c44-34605e630f44.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93413386-22e1be00-f8da-11ea-9a3a-09d9ccd469fb.png" width="30%">
</p>

 > - 배포 전 클러스터 정보를 확인하고 Deploy를 클릭합니다.
<br/>

#### 7-4. kubectl CLI
##### 7-4-1. Shell 영역에서 kubectl get 명령어로 배포를 확인합니다.
<img src="" width="70%">

 > - kubectl get destinationrule -n default 명령어 입력 후 DestinationRule 객체가 정상적으로 배포되었는지 확인합니다.

<br/><br/>
### Use Case #7. 동기호출이 많은 상품 서비스에 장애 발생시, 장애전파를 사전에 차단하기 위해 Istio의 Circuit Breaker를 적용하여 서비스의 Resilency를 높이는 전략을 적용합니다.
<hr/><br/>

#### 7-1. Istio DestinationRule 생성
#### 7-1-1. 오브젝트 팔레트에서 Istio의 DestinationRule 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93853689-45ffd980-fcef-11ea-8e96-9312e3a5ef91.png" width="70%">

#### 7-1-2. 캔버스에 그려진 DestinationRule 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/93853692-47c99d00-fcef-11ea-872b-67fd17f98706.png" width="70%">

 > - DestinationRule 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: order<br/>
   >> Version: version1<br/><hr/>
   >> Name: product<br/>
   >> Version: version1<br/><hr/>
   >> Name: delivery<br/>
   >> Version: version1<br/>

<br/>

#### 7-2. Ingress 삭제 및 DestinationRule과 Service 객체 연결
#### 7-2-1. Ingress 객체를 삭제합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93858956-ee19a080-fcf7-11ea-930d-69287838cc0d.png" width="35%">
<img src="https://user-images.githubusercontent.com/48265118/93859555-bceda000-fcf8-11ea-9783-638845fd31c6.png" width="45%">
</p>
<img src="https://user-images.githubusercontent.com/48265118/93859857-279edb80-fcf9-11ea-84ed-eb8d13d10a87.png" width="40%">


 > - Ingress 객체의 컨텍스트 메뉴에서 Delete Ingress를 클릭합니다.
 > - shell 영역에 kubectl delete ingress 명령어가 정상적으로 실행되었는지 확인합니다.
 > - Ingress 객체의 휴지통 버튼을 클릭하여 캔버스에서 객체를 삭제합니다.

#### 7-2-2. DestinationRule과 Service 객체를 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/93861719-f1169000-fcfb-11ea-8787-4b29633ca342.png" width="70%">

 > - DestinationRule 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 Service 객체를 클릭합니다.
 > - 연결선이 생기면 DestinationRule 객체를 더블클릭하여 spec.host에 쿠버네티스 Service의 name이 있는지 확인합니다.

<br/>

#### 7-3. VirtualService와 DestinationRule 연결
#### 7-3-1. 캔버스에 그려진 VirtualService와 DestinationRule 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/93960614-58801e80-fd94-11ea-892d-e26c1a273b7b.png" width="70%">

 > - VirtualService 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 DestinationRule 객체를 클릭합니다.
 > - 연결선이 생기면 VirtualService 객체를 더블클릭하여 route.destination 속성이 생겼는지 확인합니다.

<br/>

#### 7-4. Yaml 확인 및 클라우드 배포
#### 7-4-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/93972303-f8e23d00-fdac-11ea-811d-a7caff17fe7f.png" width="50%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 7-4-2. 메뉴 영역에서 Deploy 버튼을 클릭하여 객체를 배포합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413385-22492780-f8da-11ea-8c44-34605e630f44.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93413386-22e1be00-f8da-11ea-9a3a-09d9ccd469fb.png" width="30%">
</p>

 > - 배포 전 클러스터 정보를 확인합니다.
<br/>

#### 7-5. kubectl CLI
##### 7-5-1.  Shell 영역에서 명령어로 배포를 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/94118040-ee48a600-fe87-11ea-99d8-e446b9279fe2.png" width="70%">
<img src="https://user-images.githubusercontent.com/48265118/94118714-dde4fb00-fe88-11ea-9c15-8b7d16140ab7.png" width="70%">
<img src="https://user-images.githubusercontent.com/48265118/94118764-edfcda80-fe88-11ea-850b-319b65e0ee45.png" width="70%">

 > - kubectl get gateway 명령어를 입력하여 gateway 배포를 확인합니다.
 > - kubectl get virtualservice 명령어를 입력하여 gateway 배포를 확인합니다.
 > - kubectl get destinationrule 명령어를 입력하여 gateway 배포를 확인합니다.

<br/><br/>
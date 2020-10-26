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

#### 7-3. VirtualService와 DestinationRule 연결
#### 7-3-1. VirtualService와 DestinationRule 연결 전 VirtualService와 Service의 연결선을 삭제합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/97152391-29eecc80-17b4-11eb-9761-ea83ce07343f.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/97152395-2a876300-17b4-11eb-9277-a28451e57e2d.png" width="30%">
</p>

 > - vs-product 객체와 product-svc 객체의 연결선을 클릭합니다.
 > - 연결선의 휴지통 아이콘을 클릭하여 객체 간 연결을 삭제합니다.

#### 7-3-2. VirtualService와 DestinationRule 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/97154150-e8abec00-17b6-11eb-8fcb-3e6bee3f225b.png" width="70%">

 > - vs-product 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 dr-product 객체를 클릭합니다.
 > - 연결선이 생기면 vs-product 객체를 더블클릭하여 http 설정에 route, weight, timeout, retries 속성이 주입되었는지 확인합니다.

<br/>

#### 7-4. Yaml 확인
#### 7-4-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/97154383-26a91000-17b7-11eb-9f41-7535075bd7c4.png" width="50%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.


<br/><br/>
### Use Case #3. 12st Mall의 핵심 서비스(주문/상품)에 대해 사용자 요청이 쇄도할 것을 고려, 자동으로 서비스가 확장 되도록 설정합니다.
<hr/><br/>

#### 3-1. HPA(Horizontal Pod AutoScaler) 설정
#### 3-1-1. 오브젝트 팔레트에서 AutoScaler의 HPA(Horizontal Pod AutoScaler) 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93428614-c04cea00-f8fa-11ea-90fb-34985f068325.png" width="60%">

 > - AutoScaler에 마우스를 hover하였을 때 나타난 객체들 중 HPA(Horizontal Pod AutoScaler)를 클릭합니다.

#### 3-1-2. 캔버스에 그려진 HPA(Horizontal Pod AutoScaler) 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/93550751-111a1c80-f9a7-11ea-997b-29c262e74731.png" width="70%">

 > - HPA(Horizontal Pod AutoScaler) 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: order-hpa<br/>
   >> MinReplicas: 2<br/>
   >> MaxReplicas: 10<br/>
   >> Resource Type: cpu <br/>
   >> AverageUtilization: 50<br/><hr/>
   >> Name: product-hpa<br/>
   >> MinReplicas: 2<br/>
   >> MaxReplicas: 10<br/>
   >> Resource Type: cpu <br/>
   >> AverageUtilization: 50<br/>
<br/>

#### 3-2. ScaleTarget 설정
#### 3-2-1. 캔버스에 그려진 HPA(Horizontal Pod AutoScaler) 객체의 스케일 타겟을 설정합니다.
<img src="https://user-images.githubusercontent.com/48265118/93551027-c220b700-f9a7-11ea-951f-5427d07f378a.png" width="70%">

 > - HPA 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 Deployment 객체를 클릭합니다.
 > - 화살표 방향이 Deployment를 향한 연결 실선이 나타났는지 확인합니다.
 > - HPA 객체를 더블클릭하여 spec.scaleTargetRef에 Deployment 객체가 있는지 확인합니다.
<br/>

#### 3-3. Yaml 확인 및 클라우드 배포
#### 3-3-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/93551370-a2d65980-f9a8-11ea-9254-6b0914dc9be0.png" width="50%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 3-3-2. 메뉴 영역에서 Deploy 버튼을 클릭하여 객체를 배포합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413385-22492780-f8da-11ea-8c44-34605e630f44.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93413386-22e1be00-f8da-11ea-9a3a-09d9ccd469fb.png" width="30%">
</p>

 > - 배포 전 클러스터 정보를 확인합니다.
<br/>

#### 3-4. kubectl CLI
##### 3-4-1. Shell 영역에서 kubectl get hpa 명령어로 배포를 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93559108-e7b6bc00-f9b9-11ea-8b1e-ba5d5d2ca28f.png" width="70%">

 > - kubectl get hpa -n default명령어 입력 후 HPA 객체가 정상적으로 배포되었는지 확인합니다.

<br/><br/>
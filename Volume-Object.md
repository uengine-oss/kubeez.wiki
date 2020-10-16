### Use Case #4. 상품 서비스에서는 MD가 상품정보 등록시 첨부하는 이미지를 저장하기 위해 파일 스토리지를 추가로 활용합니다.
<hr/><br/>

#### 4-1. PersistentVolumeClaim 설정
#### 4-1-1. 오브젝트 팔레트에서 Persistence의 PersistentVolume, PersistentVolumeClaim 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93436875-50dcf780-f906-11ea-933d-18b83bde875d.png" width="70%">

#### 4-1-2. 캔버스에 그려진 PV(PersistentVolume), PVC(PersistentVolumeClaim) 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/93556309-6bb97580-f9b3-11ea-8fab-bcdc70e58cd2.png" width="70%">
<img src="https://user-images.githubusercontent.com/48265118/93556312-6ceaa280-f9b3-11ea-9872-9bc1a997f169.png" width="70%">

 > - PersistentVolume, PersistentVolumeClaim 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티 값은 다음과 같이 입력합니다.
   >> Name: product-pv<br/>
   >> AccessModes: ReadOnlyMany<br/>
   >> Storage: 10Gi<br/>
   >> ReclaimPolicy: Recycle<br/>
   >> VolumeMode: Filesystem<br/><hr/>
   >> Name: product-pvc<br/>
   >> AccessModes: ReadOnlyMany<br/>
   >> Storage: 10<br/>
   >> VolumeMode: Filesystem<br/>

#### 4-1-3.  PV(PersistentVolume)와 PVC(PersistentVolumeClaim)을 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/93439297-55ef7600-f909-11ea-86b1-2b189f87bfd4.png" width="70%">

 > - PVC(PersistentVolumeClaim) 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 PV(PersistentVolume) 객체를 클릭합니다.
 > - 연결선이 생기면 PVC 객체를 더블클릭하여 volumeName에 PV 객체의 Name이 있는지 확인합니다.

<br/>

#### 4-2. Deployment에 Volume 설정
##### 4-2-1. Product Deployment 객체와 Product PVC 객체를 연결하여 Volume을 설정합니다.
<img src="https://user-images.githubusercontent.com/48265118/93439932-1b3a0d80-f90a-11ea-8af4-32095654c677.png" width="70%">

 > - product Deployment 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 product-pvc 객체를 클릭합니다.
 > - 연결선이 생기면 Deployment 객체를 더블클릭하여 spec.volumes에 PVC 객체가 있는지 확인합니다.

<br/>

#### 4-3. Yaml 확인 및 클라우드 배포
#### 4-3-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="50%">
<p>
<img src="https://user-images.githubusercontent.com/48265118/93558573-b12c7180-f9b8-11ea-88b7-873a57d2cc7f.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93558574-b25d9e80-f9b8-11ea-82fc-bfb36439dac4.png" width="40%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 4-3-2. 메뉴 영역에서 Deploy 버튼을 클릭하여 객체를 배포합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413385-22492780-f8da-11ea-8c44-34605e630f44.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93413386-22e1be00-f8da-11ea-9a3a-09d9ccd469fb.png" width="30%">
</p>

 > - 배포 전 클러스터 정보를 확인합니다.
<br/>

#### 4-4. kubectl CLI
##### 4-4-1. Shell 영역에서 kubectl get pv, kubectl get pvc 명령어로 배포를 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93559385-94913900-f9ba-11ea-8b0d-8757f7ea1f52.png" width="80%">
<img src="https://user-images.githubusercontent.com/48265118/93559257-41b78180-f9ba-11ea-8e30-5a8bd51bc87d.png" width="70%">
</p>

 > - kubectl get pv 명령어 입력 후 PV 객체가 정상적으로 배포되었는지 확인합니다.
 > - kubectl get pvc 명령어 입력 후 PVC 객체가 정상적으로 배포되었는지 확인합니다.

<br/><br/>
### Test Case #6. 보다 효율적인 서비스 관리를 위해, 서비스 메시 도구인 이스티오(Istio)를 도입하고 Istio가 제공하는 Gateway를 통한 서비스로 전환합니다.
<hr/><br/>

#### 6-1. Istio 설치
#### 6-1-1. shell 영역에서 명령어를 통해 Istio 패키지를 다운로드하고 설치합니다.
<img src="" width="80%">

 > - 다음 명령어를 실행합니다.
 > - curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.7.1 TARGET_ARCH=x86_64 sh -
 > - cd istio-1.7.1
 > - export PATH=$PWD/bin:$PATH
 > - istioctl install --set profile=demo

#### 6-1-2. 설치가 정상적으로 되었는지 명령어(kubectl get pod -n istio-system)를 통해 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93735845-53e32b00-fc19-11ea-9338-324d99f04063.png" width="70%">

 > - 다음 명령어를 입력하고 출력된 값을 확인합니다.
 > - kubectl get pod -n istio-system

#### 6-1-3. Istio의 sidecar injection 활성화
<img src="https://user-images.githubusercontent.com/48265118/93738232-382f5300-fc20-11ea-856f-08e676aa1543.png" width="70%">

 > - 다음 명령어를 입력하여 default namespace에 istio-injection=enabled 라벨을 추가합니다.
 > - kubectl label namespace default istio-injection=enabled
 > - kubectl get ns --show-labels 명령어를 입력하여 라벨이 적용되었는지 확인합니다.

<br/>

#### 6-2. Istio Gateway, VirtualSevice 생성
#### 6-2-1. 오브젝트 팔레트에서 Istio의 Gateway, VirtualSevice 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93747041-14283d80-fc31-11ea-8901-784625e7b758.png" width="70%">

#### 6-2-2. 캔버스에 그려진 Gateway, VirtualSevice 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/96972244-36bfb600-1551-11eb-97b9-7697858b5cd1.png" width="70%">
<img src="https://user-images.githubusercontent.com/48265118/96972248-37f0e300-1551-11eb-8875-a78009a85193.png" width="70%">

 > - Gateway, VirtualSevice 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: istio-gateway<br/>
   >> Server Port: 80<br/>
   >> Server Name: http<br/>
   >> Protocol: HTTP<br/>
   >> Server Hosts: *<br/><hr/>
   >> Name: vs-order<br/><hr/>
   >> Name: vs-product<br/><hr/>
   >> Name: vs-delivery<br/>

#### 6-2-3. Gateway와 VirtualService 객체를 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/96973723-3de7c380-1553-11eb-8ba6-60d6f577f939.png" width="70%">

 > - Gateway 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 VirtualService 객체를 클릭합니다.
 > - 연결선이 생기면 VirtualService 객체를 더블클릭하여 gateways 설정값과 hosts에 Gateway 객체에서 설정한 hosts 값이 있는지 확인합니다.

<br/>

#### 6-3. Ingress 삭제 및 VirtualService와 Service 연결
#### 6-3-1. Ingress 객체를 삭제합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93858956-ee19a080-fcf7-11ea-930d-69287838cc0d.png" width="35%">
<img src="https://user-images.githubusercontent.com/48265118/93859555-bceda000-fcf8-11ea-9783-638845fd31c6.png" width="45%">
</p>
<img src="https://user-images.githubusercontent.com/48265118/93859857-279edb80-fcf9-11ea-84ed-eb8d13d10a87.png" width="40%">

 > - Ingress 객체의 컨텍스트 메뉴에서 Delete Ingress를 클릭합니다.
 > - shell 영역에 kubectl delete ingress 명령어가 정상적으로 실행되었는지 확인합니다.
 > - Ingress 객체의 휴지통 버튼을 클릭하여 캔버스에서 객체를 삭제합니다.

#### 6-3-2. VirtualService와 Service 객체를 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/96975729-d8490680-1555-11eb-9313-e5ee82c79d72.png" width="70%">

 > - VirtualService객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 Service객체를 클릭합니다.
 > - 연결선이 생기면 VirtualService 객체를 더블클릭하여 http 설정에 match, route, retries 설정값이 주입되었는지 확인합니다.

<br/>

#### 6-4. Yaml 확인 및 클라우드 배포
#### 6-4-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="50%">
<p>
<img src="https://user-images.githubusercontent.com/48265118/97126040-225e0200-1779-11eb-8cf5-d1ad803901e4.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/97126041-238f2f00-1779-11eb-8b39-9c3fe2188069.png" width="40%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 6-4-2. 메뉴 영역에서 Deploy 버튼을 클릭하여 객체를 배포합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413385-22492780-f8da-11ea-8c44-34605e630f44.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93413386-22e1be00-f8da-11ea-9a3a-09d9ccd469fb.png" width="30%">
</p>

 > - 배포 전 클러스터 정보를 확인하고 Deploy를 클릭합니다.
<br/>

#### 6-5. kubectl CLI
##### 6-5-1. Shell 영역에서 kubectl get 명령어로 배포를 확인합니다.
<img src="" width="70%">

 > - kubectl get gateway -n default 명령어 입력 후 Gateway 객체가 정상적으로 배포되었는지 확인합니다.
 > - kubectl get virtualservice -n default 명령어 입력 후 VirtualService 객체가 정상적으로 배포되었는지 확인합니다.

<br/><br/>
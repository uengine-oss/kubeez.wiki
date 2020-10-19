### Use Case #6. 12 Mall에서는 마이크로서비스가 추가될 것을 고려, 서비스 메시 도구인 Istio 적용을 결정하였고, Istio가 제공하는 Gateway를 통한 서비스 라우팅을 적용하기로 합니다.
<hr/><br/>

#### 6-1. Istio 설치
#### 6-1-1. shell 영역에서 명령어를 통해 Istio 패키지를 다운로드하고 설치합니다.
<img src="https://user-images.githubusercontent.com/48265118/93735182-0bc30900-fc17-11ea-8ae0-1e8001ca2e31.png" width="80%">

 > - 다음 명령어를 실행합니다.
 > - curl -L https://github.com/istio/istio/releases/download/1.1.13/istio-1.1.13-linux.tar.gz | tar xz
 > - cd istio-1.1.13
 > - export PATH=$PWD/bin:$PATH
 > - kubectl apply -f install/kubernetes/istio-demo.yaml

#### 6-1-2. 설치가 정상적으로 되었는지 kubectl get po 명령어를 통해 확인합니다.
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
<img src="https://user-images.githubusercontent.com/48265118/93847410-cc152380-fce1-11ea-9562-4796875eb988.png" width="70%">
<img src="https://user-images.githubusercontent.com/48265118/93847406-cb7c8d00-fce1-11ea-9b4e-0aa1bd2d842a.png" width="70%">

 > - Gateway, VirtualSevice 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: api-gateway<br/>
   >> Port: 80<br/>
   >> Server Name: http<br/>
   >> Protocol: HTTP<br/><hr/>
   >> Name: order<br/>
   >> Host: order<br/><hr/>
   >> Name: product<br/>
   >> Host: product<br/><hr/>
   >> Name: delivery<br/>
   >> Host: delivery<br/>

#### 6-2-3. Gateway와 VirtualService 객체를 연결합니다.
<img src="https://user-images.githubusercontent.com/48265118/93848401-72fabf00-fce4-11ea-982f-d9a0737a1458.png" width="70%">

 > - Gateway 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
 > - 연결 점선이 나타나면 VirtualService 객체를 클릭합니다.
 > - 연결선이 생기면 Gateway 객체를 더블클릭하여 hosts에 VirtualService 객체에서 설정한 host 값이 있는지 확인합니다.

<br/>

#### 6-3. Yaml 확인
#### 6-3-1. Code Preview에 들어가 객체의 Yaml을 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="50%">
<p>
<img src="https://user-images.githubusercontent.com/48265118/93849443-1b118780-fce7-11ea-95d2-f632e0d26b53.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93849444-1c42b480-fce7-11ea-9b9d-5d6b4d26a4fa.png" width="40%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

<br/><br/>
### Test Case #1. 주문/상품/배송의 각 마이크로서비스를 배포하고 서비스를 생성합니다.
<hr/>

#### 1-1. 쿠버네티스 클러스터 정보 설정
#### 1-1-1. 메뉴 영역에서 클러스터 관리 버튼을 클릭합니다.
<img src="https://user-images.githubusercontent.com/48265118/93052167-96988680-f6a0-11ea-9401-bf6aba209b53.png" width="50%">

#### 1-1-2. +버튼을 클릭해 나오는 팝업창에 클러스터 이름, API Server, Token 정보를 입력하여 등록합니다. 
#### 클러스터의 API-Server, Token 정보를 얻는 방법은 [Test Case #0. 사용자가 등록할 클러스터 설정 정보를 확인합니다.](https://github.com/uengine-oss/kuber-ez/wiki/Cluster-Information) 페이지에서 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/93052175-97c9b380-f6a0-11ea-97d6-c9d00f720797.png" width="70%">

#### 1-1-3. 등록된 클러스터를 확인하고 클릭하여 캔버스의 클러스터 관리 버튼에 사용할 클러스터가 표시되었는지 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93052177-97c9b380-f6a0-11ea-9535-1c778e33c46c.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93053800-51c21f00-f6a3-11ea-873d-8effbe1f98f7.png" width="40%">
</p>
<br/>

#### 1-2. Deployment 객체 생성
#### 1-2-1. 오브젝트 팔레트에서 Workload의 Deployment 객체를 선택합니다. (주문/상품/배송용 Deployment 3개 생성)
<img src="https://user-images.githubusercontent.com/48265118/93057137-681ea980-f6a8-11ea-9f63-ee56db1e7fb6.png">

 > - Workload에 마우스를 hover하였을 때 나타난 객체들 중 Deployment를 클릭합니다.

#### 1-2-2. 캔버스에 그려진 Deployment 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/93057142-69e86d00-f6a8-11ea-9d62-0906523e911f.png" width="70%">

 > - Deployment 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다.
   >> Name: order<br/>
   >> Replicas: 3<br/>
   >> Image: apexacme/order:latest<br/>
   >> Target Port: 8080<br/><hr/>
   >> Name: product<br/>
   >> Replicas: 3<br/>
   >> Image: apexacme/product:latest<br/>
   >> Target Port: 8080<br/><hr/>
   >> Name: delivery<br/>
   >> Replicas: 3<br/>
   >> Image: apexacme/delivery:latest<br/>
   >> Target Port: 8080<br/>
<br/>

#### 1-3. Service 객체 생성/ 연관설정
#### 1-3-1. 오브젝트 팔레트에서 Routing의 Service 객체를 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93062671-3c9fbd00-f6b0-11ea-9503-962fb19554a9.png">

 > - Routing에 마우스를 hover하였을 때 나타난 객체들 중 Service를 클릭합니다.

#### 1-3-2. 캔버스에 그려진 Service 객체를 Deployment 객체와 연결합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93062910-81c3ef00-f6b0-11ea-9d4c-33ebe02e0d3c.png">
<img src="https://user-images.githubusercontent.com/48265118/93168754-95c62a00-f75e-11ea-9c2f-fda3539a0ac1.png">
<img src="https://user-images.githubusercontent.com/48265118/93153524-69011b00-f73c-11ea-8fe2-cf5bc91be923.png">
</p>

> - Service 객체를 클릭하여 ↗ 화살표 버튼을 클릭합니다.
> - 연결 점선이 나타나면 Deployment 객체를 클릭합니다.
> - 화살표 방향이 Deployment를 향한 연결 실선이 나타났는지 확인합니다.

#### 1-3-3. Service 객체의 프로퍼티를 정의합니다.
<img src="https://user-images.githubusercontent.com/48265118/93168748-9363d000-f75e-11ea-8b62-1db3c02af903.png" width="70%">

 > - Service 객체를 더블클릭하여 프로퍼티 편집창을 호출합니다.
 > - 각 프로퍼티값은 다음과 같이 입력합니다. (App Name과 Target Port는 연결된 Deployment 객체의 이름과 port로 입력됩니다.)
   >> Name: order-svc<br/>
   >> Port: 8080<br/>
   >> Type: ClusterIP<br/><hr/>
   >> Name: product-svc<br/>
   >> Port: 8080<br/>
   >> Type: ClusterIP<br/><hr/>
   >> Name: delivery-svc<br/>
   >> Port: 8080<br/>
   >> Type: ClusterIP<br/>
<br/>

#### 1-4. Yaml 확인 및 클라우드 배포
#### 1-4-1. 메뉴 영역에서 Code 버튼의 Code Preview 클릭하여 Template을 선택합니다.
<img src="https://user-images.githubusercontent.com/48265118/93284037-be0c6200-f80c-11ea-960b-2d9ecfc949d5.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93301288-3554ec80-f833-11ea-96b3-031ae78d071a.png" width="40%">

 > - Template은 Separate File, Single File, Separate File per kind, Helm으로 4가지이며 기본값은 Separate File per kind입니다.
 > - Separate File은 각 객체의 Yaml을 확인할 수 있습니다.
 > - Single File은 모든 객체를 하나의 Yaml에서 확인 할 수 있습니다.
 > - Separate File per kind은 객체의 kind별로 Yaml을 확인할 수 있습니다.
 > - Helm은 Helm Chart 구조로 객체의 Yaml을 확인할 수 있습니다.

#### 1-4-2. 모델링 객체의 Yaml을 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93548410-204a9b80-f9a2-11ea-9a7d-7f10e650f944.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93558974-90b0e700-f9b9-11ea-9bde-983faf138738.png" width="40%">
</p>

 > - Yaml과 프로퍼티 편집창에서 설정한 값이 맞는지 확인합니다.

#### 1-4-3. 메뉴 영역에서 Deploy 버튼을 클릭합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93176247-f740c580-f76b-11ea-8060-7502a767a40f.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93176521-59012f80-f76c-11ea-84bb-447cba4ee358.png" width="30%">
</p>

 > - 클러스터 관리에서 설정한 클러스터 정보와 일치하는지 확인하고 Deploy를 클릭하여 서버에 배포합니다.

#### 1-4-4. Deployment 객체가 정상적으로 배포되었는지 확인합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93546136-225e2b80-f99d-11ea-9081-d3af1e977e8f.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93546138-24c08580-f99d-11ea-8425-9d9505c49515.png" width="40%">
</p>

 > - 배포된 Deployment 객체에 availableReplicas/Replicas 표시가 나타났는지 확인합니다.
 > - Deployment의 replicas가 프로퍼티창에서 설정한 만큼 모두 사용 가능해졌는지 확인합니다.
<br/>

#### 1-5. kubectl CLI
#### 1-5-1. 모델링 객체의 Context Menu에서 Terminal Open을 클릭합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93546505-d95aa700-f99d-11ea-95ab-3fc513d8efff.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93312538-4b1dde00-f842-11ea-8ec3-3a4cdaf0efdd.png" width="40%">
</p>

> - 객체의 + 버튼을 클릭하거 우클릭하여 나오는 Context Menu에서 Teminal Open 선택합니다.
> - 화면 하단에 Shell 영역이 정상적으로 호출되는지 확인합니다.

#### 1-5-2. 화면 하단의 Shell 영역에서 kubectl get deploy, kubectl get svc 명령어로 배포를 확인합니다. 
<p>
<img src="https://user-images.githubusercontent.com/48265118/93546826-a7961000-f99e-11ea-9fed-09efaf4f347d.png" width="40%">
<img src="https://user-images.githubusercontent.com/48265118/93546858-b977b300-f99e-11ea-83d0-4d13c4e7ef55.png" width="40%">
</p>

 > - kubectl get deploy -n default 명령어 입력 후 모든 Deployment 객체가 정상적으로 배포되었는지 확인합니다.
 > - kubectl get svc -n default 명령어 입력 후 모든 Service 객체가 정상적으로 배포되었는지 확인합니다.

<br/>
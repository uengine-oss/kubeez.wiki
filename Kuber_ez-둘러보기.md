# Kuber-Ez는

## 화면 구성
![kuberEz_ui2](https://user-images.githubusercontent.com/48265118/92445281-16c97280-f1ef-11ea-8601-a76bcc9f4c2d.png)


### 1. 팔레트 영역
Kubernetes 오브젝트 팔레트 영역으로 쿠버네티스 객체 목록을 그룹화하여 각 카테고리별로 나눠져 있다.

### 2. 메뉴 영역
좌측부터 Manage Clusters, Deploy, Code 버튼으로 각 버튼의 기능은 다음과 같다.

- Manage Clusters: 사용자의 클러스터를 등록 및 삭제할 수 있으며 등록된 클러스터를 클릭하여 사용할 클러스터를 선택할 수 있다.
- Deploy: 사용자가 선택한 클러스터가 있는 경우, 해당 클러스터로 캔버스에 모델링한 객체를 배포할 수 있다.
- Code: Code Preview, Download Archive로 캔버스에 모델링한 객체의 Yaml 파일을 Template별로 미리보기 및 다운로드 할 수 있다.

### 3. 커맨드 영역
Kubernetes CLI 명령어를 출력하는 Shell 영역으로 캔버스 상에 객체를 정의하고, 객체의 컨텍스트 메뉴에서 명령어를 클릭시 해당 커맨드를 출력할 수 있다.

### 4. 캔버스 영역
오브젝트 팔레트에서 선택한 객체가 구현되는 영역으로 오브젝트를 더블클릭시, 해당 오브젝트의 프로퍼티를 수정할 수 있는 편집창이 나와 객체의 추가적인 정의를 할 수 있다.




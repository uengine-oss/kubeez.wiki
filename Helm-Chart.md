### Use Case #8. 완료된 디플로이 다이어그래밍에 대해, Helm 차트를 생성하고 이를 통해 GCP에 배포가 가능한지 확인합니다.
<hr/><br/>

#### 8-1. Helm Chart 생성 확인
#### 8-1-1. Code Preview에 들어가 Template에 Helm을 선택합니다.
<p>
<img src="https://user-images.githubusercontent.com/48265118/93413383-21b09100-f8da-11ea-8351-3e814f6e4d2b.png" width="30%">
<img src="https://user-images.githubusercontent.com/48265118/94121073-dd9a2f00-fe8b-11ea-8c41-6402358303b9.png" width="40%">
</p>

#### 8-1-2. Helm Chart 구조로 오브젝트의 Yaml 파일이 정상적으로 생성되었는지 확인합니다.
<img src="https://user-images.githubusercontent.com/48265118/94244918-844a0280-ff54-11ea-9e97-9359ede2d8d7.png" widht="70%">

 > - local 폴더 아래 Chart.yaml, templates 폴더, values.yaml이 있는지 확인합니다.
 > - templates 폴더에 NOTES.txt 파일과 오브젝트 kind별 Yaml 파일이 생성되었는지 확인합니다.

<br/>

#### 8-3. Helm Chart 다운로드
#### 8-3-1. Code의 Download Archive를 클릭하여 Yaml을 로컬에 다운로드 합니다.
<img src="https://user-images.githubusercontent.com/48265118/94244568-0980e780-ff54-11ea-820c-e3467b25e1bc.png">

 > - 다운로드할 Template이 Helm인지 확인하고 Download 버튼을 클릭합니다.
 > - 다운로드된 압축 파일을 풀고 Code Preview에서 확인한 구조와 파일이 일치하는지 확인합니다.

<br/><br/>
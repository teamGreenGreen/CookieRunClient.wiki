Client 모델


----- Test ----- <br>
[맵, 젤리 코드 설명] <br>
(1) 프리팹 생성
- Objects.csv 파일을 읽어와 프리팹 생성
- 해당 프리팹에 속성값 부여(ID, NAME, TYPE, ScorePoint, JellyPoint)
- 속성에 변경 사항이 생기면 프리팹을 수정할 필요 없이 csv 파일만 수정하면 됨

(2) Dictionary 사용
- 만들어진 프리팹들을 통해 화면을 그리기 위해서는 매번 csv에서 찾아오는 것 보다 Dictionary에 저장하는 것이 효율적이라 생각함
- Resources/Obj에 저장된 프리팹들을 가져와 Dictionary에 ID와 GameObject 저장
- 이 때, 에디터 내에서 생성한 여러 프리팹을 합쳐 만든 프리팹도 함께 저장 (준철님의 미리 만들어 놓고 쓰기 의견 반영)

(3) 씬에 해당 프리팹들 배치

(4) SingleMap.csv 업데이트
- 현재 씬의 Hierarchy에 있는 GameObject 중 RootObject가 "Map"인 Object를 가져옴
- Root 내부에 있는 Child들의 ID와 Transform 정보(2d 이므로 x, y)를 SingleMap.csv에 저장

(5) SingleMap.csv를 읽어서 맵 생성
- csv에 저장된 내용(ID, x, y) 값을 바탕으로 Instantiate() 호출하여 맵 생성

[결론] <br>
테스트 씬에 맵을 만들고 해당 오브젝트들의 ID, Transform 정보를 csv에 저장한다. <br>
테스트 씬이 완성되면 제거 또는 패키징 시 제외하고 실제 플레이 할 맵은 csv 파일을 읽어서 만든다.
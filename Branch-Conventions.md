## 📌 브랜치 컨벤션

![gitflow](https://github.com/user-attachments/assets/4f0ba3e4-a1b9-48dd-91c3-4da4677eb91a)

종류 | 설명 | 예 | 비고
-- | -- | -- | --
Main | master브랜치 | main | 배포 가능한 상태만 관리하는 브랜치
Hotfix | 디버깅 브랜치( main에서오류발생시) | hotfix-* | 배포를 했는데 배포한 버전에서 수정해야할 경우가 생기면 main 브랜치에서 분리해서 브랜치를 생성해서 수정을 해주고 수정을 마치면 develop 브랜치와 main에 반영해주어야 함.
Release | 다음 버전 배포를 준비하는 브랜치(develop 브랜치로 부터 가지가 뻗어나옴) | release-* | 배포를 위한 최종 버그수정용. develop이 완성이 되면, release 브랜치 생성 → 배포 가능 상태가 되면 main 브랜치로 병합시킴(만약 release 브랜치에서 버그가 발견되어서 수정을 하게 되면 수정 사항을 develop브랜치에도 적용시켜야함)
Develop | 다음 버전 배포를 위한 기능개발 브랜치 | develop | 해당 브랜치를 기반으로 개발 진행
Feature | 추가 기능개발 브랜치(develop에서 가지가 뻗어나옴) | feature/{issue-number}-{feature-name} or feature/기능명 | 개발 후 develop에 들어감. 기능을 다 완성할 때까지 유지하다가 다 완성되면 develop 브랜치로 merge함.


<p>1. 개발자는 기능개발이 필요하면 develop 브랜치로 부터 본인이 개발할 기능을 위한 feature 브랜치를 생성해서 작업을 진행하고,<br/>기능을 완성하면 develop 
       브랜치에 merge를 진행</p>
<p>2. feature 브랜치들이 develop 브랜치에 merge가 되면 release 브랜치를 생성해서 오류가 있으면 release브랜치에서 해결하고,<br/>
       해결되었다면 release 브랜치를 main 브랜치로 merge함 (오류수정이 발생한 경우 동기화를 위해서 develop 브랜치에도 merge)</p>
<p>3. main에 배포가 된 상태에서 오류가 발생한다면, hotfix 브랜치를 만들어서 디버깅을 진행하고,<br/> 
      완료가 되었으면 main과 develop에 merge하여 동기화를 시킴</p>

<p>feature/기능 OR feature/페이지 중에서 멘토링 후 feature/기능 으로 결정함.</p>
## Git Branch 전략
```text
main : 기준이 되는 브랜치로 제품을 배포하는 브랜치
develop : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 Merge
release : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기위한 브랜치
feature/{issue번호} : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 Merge
hotfix/{issue번호} : master 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치
```

## commit prefix
```text
커밋을 할때는 해당 커밋의 최 앞단에 아이콘을 꼭 넣어주세요!

🎨 :art      - style과 관련된 코드 작성시 사용 (기존 commit prefix의 style과 대응)
🐛 :bug      - 버그 해결과 관련된 코드 작성시 사용 (기존 commit prefix의 fix와 대응)
✨ :sparkles - 새로운 기능과 관련된 코드 작성시 사용 (기존 commit prefix의 feat과 대응)
📝 :memo     - 문서와 관련된 코드 작성시 사용 (기존 commit prefix의 docs와 대응)
♻️ :recycle   - 리팩터링과 관련된 코드 작성시 사용, 파일의 일부를 지우는 경우 (기존 commit prefix의 refactor와 대응)
🔥 :fire     - 파일의 전체를 지우는 경우
⏪ :rewind   - revert시 사용
🔀 :twisted_rightwards_arrows - merge commit에서 사용
```

## styled-components 요소
```text
styled-components 관련 스타일 요소를 해당 컴포넌트/페이지 하단에 작성해주세요!
```
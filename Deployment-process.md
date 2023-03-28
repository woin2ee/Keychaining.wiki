### 1. Develop features
- on feature or develop branch etc...

### 2. 지정한 버전에 포함시킬 개발 내역을 develop branch 에 취합
- Recommended commit title: "Prepare v0.0.0"

### 3. Create release branch based on develop branch's last commit
- Use the specified workflow
- main 으로의 PR 자동 생성(github action 을 이용한 빌드&테스트)

### 4. Prepare deployment
- Check podspec file
- Other tests
- fix bugs

### 5. Deploy
- This means merge PR to main
- Run specified workflow
  1. Tag deployment version
  2. deploy by cocoapods(currently only this)

### 6. Hotfix
- 배포 중 생긴 문제
- 배포 후 생긴 문제

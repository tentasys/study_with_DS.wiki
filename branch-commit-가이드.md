**꼭 master branch에 직접 커밋하지 말고 개인 branch 따서 커밋하기!!**

**안그러면 희정이가 뭐라 할 수 있음!!!**

1. (clone 안되어있으면) clone 하기

2. branch 생성 : git branch 브랜치명

3. branch간 전환 : git checkout 브랜치명

4. 전환 후 push : git push origin 브랜치명

5. push하면 github에서 pull request 확인하고 merge하기

[참고 : 토큰 만료 해결법]

push 안될 때
https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token
위 가이드의 creating token의 1번부터 9번까지 따라하기

그래도 안되면(맥)
https://docs.github.com/en/get-started/getting-started-with-git/updating-credentials-from-the-macos-keychain
이거 따라해서 키체인에서 암호 -> 토큰으로 변경하기
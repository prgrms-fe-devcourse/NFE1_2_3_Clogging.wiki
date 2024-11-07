<html>
<body>
<!--StartFragment--><h2>Git Commit Convention</h2>
<h3>커밋 메시지 구조</h3>
<p>&lt;aside&gt;</p>
<p>&lt;type&gt;: &lt;subject&gt;</p>
<p>&lt;/aside&gt;</p>
<h3>📊 Commit Types</h3>

Type | 설명
-- | --
✨ feat | 새로운 기능 추가
🐛 fix | 버그 수정
♻️ refactor | 코드 리팩토링
💄 style | 코드 형식 변경 (세미콜론 추가 등)
📚 docs | 문서 수정
✅ test | 테스트 코드 추가 또는 수정
🔧 chore | 빌드 프로세스 또는 보조 도구 변경
😐conflict | 충돌해결 완료


<ul>
<li>PullRequest, Commit의 단위는 최소의 기능 단위로 세분화한다</li>
</ul>
<!-- notionvc: 5282735d-58e7-448c-a881-adcf572623c2 --><!--EndFragment-->
</body>
</html>## Git Commit Convention

### 커밋 메시지 구조

<aside>

<type>: <subject>

</aside>

### 📊 Commit Types

| Type | 설명 |
| --- | --- |
| ✨ feat | 새로운 기능 추가 |
| 🐛 fix | 버그 수정 |
| ♻️ refactor | 코드 리팩토링 |
| 💄 style | 코드 형식 변경 (세미콜론 추가 등) |
| 📚 docs | 문서 수정 |
| ✅ test | 테스트 코드 추가 또는 수정 |
| 🔧 chore | 빌드 프로세스 또는 보조 도구 변경 |
| 😐conflict | 충돌해결 완료 |

### ✍️ Subject 규칙

- 50자 이내로 작성
- 명령조로 작성 (과거 시제 사용 금지)
- 마침표나 특수 기호로 끝내지 않음
- [[https://inpa.tistory.com/entry/GIT-⚡️-Gitmoji-사용법-Gitmoji-cli](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-Gitmoji-%EC%82%AC%EC%9A%A9%EB%B2%95-Gitmoji-cli)](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-Gitmoji-%EC%82%AC%EC%9A%A9%EB%B2%95-Gitmoji-cli)

## 🔄 PR 컨벤션

## **👥 리뷰 규칙**

- 최소 1명 이상의 승인 필요
- 건설적인 피드백

## **🎭 코드 리뷰 이모지 (Cremoji)**

| **이모지** | **의미** |
| --- | --- |
| 👍 | 칭찬 |
| 🤔 | 질문 |
| 🐛 | 버그 발견 |
| 💡 | 제안 |
| 🚨 | 중요한 문제 |

## **🔢 코드 리뷰 중요도 (Pn 룰)**

- Pn룰은 코드 리뷰 과정에서 리뷰어가 코멘트의 중요도를 표현하는 방식입니다.
- 이 방식은 뱅크샐러드에서 처음 도입되어 다른 기업들에서도 활용되고 있습니다.

### **Pn룰의 목적**

[1](https://mong-blog.tistory.com/entry/Team-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0-%EC%BD%94%EB%A9%98%ED%8A%B8%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EC%84%B1%ED%95%98%EB%A9%B4-%EC%A2%8B%EC%9D%84%EA%B9%8C-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0-%EC%9B%90%EC%B9%99-%EB%93%A4%EC%97%AC%EB%B3%B4%EA%B8%B0). **명확한 의사소통**: 온라인 코드 리뷰에서 발생할 수 있는 의사소통의 한계를 보완합니다
2. **우선순위 설정**: 리뷰어가 코멘트의 중요도를 명확히 전달할 수 있습니다[1](https://mong-blog.tistory.com/entry/Team-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0-%EC%BD%94%EB%A9%98%ED%8A%B8%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EC%84%B1%ED%95%98%EB%A9%B4-%EC%A2%8B%EC%9D%84%EA%B9%8C-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0-%EC%9B%90%EC%B9%99-%EB%93%A4%EC%97%AC%EB%B3%B4%EA%B8%B0).
3. **효율적인 리뷰 프로세스**: 리뷰 요청자가 코멘트의 중요도에 따라 적절히 대응할 수 있습니다

### **Pn룰의 구조**

- Pn룰은 P1부터 P5까지 5단계로 구성되며, 각 단계는 코멘트의 중요도를 나타냅니다

| **레벨** | **의미** |
| --- | --- |
| P1 | 반드시 반영해야 함 |
| P2 | 적극적으로 고려해야 함 |
| P3 | 웬만하면 반영해 주세요 |
| P4 | 반영해도 좋고 넘어가도 좋음 |
| P5 | 사소한 의견 |
- PullRequest, Commit의 단위는 최소의 기능 단위로 세분화한다
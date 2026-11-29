# 🪄Grammar in Use📚

개인용 영어 문장 카드 앱 (단원별 학습, 별점 복습, 프로필, 대시보드).
학습 기록은 Firebase Firestore에 저장되어 기기끼리 이어집니다.

## GitHub Pages로 올리기
1. 이 폴더의 파일을 저장소 맨 위(root)에 올립니다.
2. Settings → Pages → Source: Deploy from a branch, Branch: `main` / `/ (root)` → Save
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 열립니다.

## 기기 연결
가족 코드가 들어간 연결 링크(`…/#k=가족코드`)를 기기마다 한 번 엽니다.
가족 코드는 이 저장소에 들어 있지 않습니다. 따로 보관하세요.

## Firestore 규칙
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /spaces/{code}/{document=**} {
      allow read, write: if code.size() >= 24;
    }
  }
}
```

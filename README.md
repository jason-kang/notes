# GitHub Pages Notes

Markdown 기반 메모 저장소 예시입니다.

## 포함된 구조
- `index.md`: 홈
- `_config.yml`: GitHub Pages/Jekyll 설정
- `dev/rbac.md`: 개발 메모 예시
- `daily/2026-04-10.md`: 일일 메모 예시
- `assets/images/`: 이미지 저장 폴더

## GitHub에 올리는 방법
```bash
git init
git add .
git commit -m "Initial notes site"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
git push -u origin main
```

## GitHub Pages 설정
GitHub 저장소에서:
1. Settings
2. Pages
3. Build and deployment → Source: Deploy from a branch
4. Branch: `main`, Folder: `/ (root)`
5. 저장

배포 주소 예시:
`https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`

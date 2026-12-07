# 할 일 웹앱 (todo-app)

할 일을 추가하고, 완료 표시하고, 삭제할 수 있는 간단한 웹앱입니다.

- 서버: Python Flask (화면만 보내 줌)
- 데이터 저장: 브라우저 localStorage (서버에 파일을 저장하지 않아 Vercel에서도 동작)
- 배포 주소: https://todo-app-chi-taupe-41.vercel.app

## 내 PC에서 실행하기

```powershell
cd "C:\Users\ETNERS\Desktop\프로젝트\todoapp"
python -m pip install -r requirements.txt
python app.py
```

브라우저에서 http://127.0.0.1:5000 에 접속합니다. 종료할 때는 `Ctrl + C`를 누릅니다.

## 배포

`main` 브랜치에 push하면 Vercel이 자동으로 다시 배포합니다.

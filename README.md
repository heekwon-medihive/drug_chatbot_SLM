# MediHive Medicine - 의약품 정보 Q&A 챗봇

식약처 API를 활용한 의약품 정보 검색 및 Q&A 챗봇 시스템

## 🚀 기능

- 식약처 의약품개요정보 API 연동
- 의약품 검색 및 상세 정보 제공
- AI 기반 Q&A 챗봇
- RESTful API 제공

## 📁 프로젝트 구조

```
MediHive_medicine/
├── drug_chatbot_data/          # 가상환경 및 메인 코드
│   ├── core/                   # 핵심 모듈
│   │   ├── __init__.py
│   │   ├── config.py          # 설정 관리
│   │   ├── api_client.py      # 식약처 API 클라이언트
│   │   └── db.py              # 데이터베이스 관리
│   ├── scripts/               # 유틸리티 스크립트
│   │   ├── processor.py
│   │   └── scraper.py
│   ├── requirements.txt       # Python 패키지 목록
│   ├── test_api.py           # API 테스트 스크립트
│   └── .env.example          # 환경변수 예시
├── .gitignore
└── README.md
```

## 🛠 설치 및 설정

### 1. 가상환경 생성 및 활성화

```bash
python3 -m venv drug_chatbot_data
source drug_chatbot_data/bin/activate
```

### 2. 패키지 설치

```bash
pip install -r drug_chatbot_data/requirements.txt
```

### 3. 환경변수 설정

```bash
cp drug_chatbot_data/.env.example drug_chatbot_data/.env
```

`.env` 파일에 다음 정보를 입력:

```
# 식약처 API 키 (https://www.data.go.kr에서 발급)
MFDS_API_KEY=your_mfds_api_key_here

# OpenAI API 키 (ChatGPT API 사용용)
OPENAI_API_KEY=your_openai_api_key_here

# 디버그 모드
DEBUG=False
```

### 4. API 테스트

```bash
cd drug_chatbot_data
python test_api.py
```

## 📊 사용된 API

- **식약처 의약품개요정보 API**: 의약품 기본 정보, 효능, 사용법, 주의사항 등
- **OpenAI API**: AI 기반 자연어 처리 및 챗봇 기능

## 🔧 기술 스택

- **Backend**: Python, FastAPI
- **API**: 식약처 공공데이터, OpenAI API
- **Database**: SQLite (선택사항)
- **HTTP Client**: Requests
- **Environment**: python-dotenv

## 📝 개발 상태

- [x] 프로젝트 구조 설정
- [x] 식약처 API 클라이언트 구현
- [x] 기본 설정 및 환경 구성
- [ ] 챗봇 로직 구현
- [ ] 웹 API 서버 구현
- [ ] 프론트엔드 개발

## 🤝 기여

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 있습니다.

## 📞 연락처

프로젝트 링크: [https://github.com/yourusername/MediHive_medicine](https://github.com/yourusername/MediHive_medicine)
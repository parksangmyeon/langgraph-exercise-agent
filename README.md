# 🏃 멀티에이전트 운동 추천 시스템
### Multi-Agent Exercise Recommendation System with LangGraph

> LangGraph의 상태 기반 멀티에이전트 아키텍처를 활용하여  
> 사용자의 건강 고민을 분석하고 맞춤형 운동 루틴을 자동 생성하는 AI 시스템입니다.

---

## 🤖 멀티에이전트 시스템 소개

이 프로젝트는 단일 LLM 호출이 아닌 **역할이 분리된 3개의 전문 에이전트**가 협력하는 파이프라인 구조입니다.  
각 에이전트는 독립적인 책임을 갖고 `AgentState`를 통해 데이터를 공유하며 순차적으로 실행됩니다.

| 에이전트 | 역할 | 입력 | 출력 |
|----------|------|------|------|
| `extract_symptoms` | 사용자 질문에서 증상 추출 | 자연어 질문 | 증상 키워드 리스트 |
| `exercise_candidate` | 증상 기반 운동 후보 선정 | 증상 리스트 | 운동 후보 리스트 |
| `answer_generation` | 맞춤형 루틴 및 답변 생성 | 증상 + 운동 후보 | 최종 운동 추천 답변 |

**멀티에이전트 설계의 핵심 장점:**
- 각 에이전트가 하나의 작업에 집중 → 출력 품질 향상
- 에이전트 단위로 교체·확장 가능한 모듈 구조
- LangGraph의 `StateGraph`로 실행 흐름을 명시적으로 제어

---

## 🧱 기술 스택

| 분류 | 기술 | 설명 |
|------|------|------|
| 에이전트 오케스트레이션 | **LangGraph** | 상태 기반 에이전트 그래프 관리 |
| LLM 프레임워크 | **LangChain** | 프롬프트 구성 및 LLM 체인 |
| 로컬 LLM 실행 | **Ollama** | 인터넷 없이 로컬에서 LLM 구동 |
| 언어 모델 | **EXAONE 3.5 2.4B** | LG AI Research 경량 한국어 모델 |
| 개발 환경 | **Jupyter Notebook** | 단계별 실행 및 시각화 |

---

## 🔄 그래프 구조

LangGraph의 `StateGraph`로 구성된 에이전트 실행 흐름입니다.  
`START → extract_symptoms → exercise_candidate → answer_generation → END` 순서로 실행됩니다.

![그래프 구조](./images/graph_structure.png)

---

## 📊 실행 결과

### 추출된 증상 & 운동 후보

![결과 1](./images/result1.png)

### 최종 운동 추천 답변

![결과 2](./images/result2.png)

---

## 🗂️ 공유 상태 (AgentState)

```python
class ExerciseState(TypedDict):
    question: str                  # 사용자 질문
    symptoms: List[str]            # 추출된 증상
    exercise_candidates: List[str] # 추천 운동 후보
    final_answer: str              # 최종 답변
```

모든 에이전트는 이 상태를 읽고 자신의 결과를 추가하여 다음 에이전트에 전달합니다.

---

## ⚙️ 설치 및 실행

### 1. 패키지 설치

```bash
pip install langchain langgraph langchain-community langchain-openai chromadb
```

### 2. Ollama 설치 및 모델 다운로드

```bash
# Ollama 설치: https://ollama.com
ollama pull exaone3.5:2.4b
ollama serve
```

### 3. 노트북 실행

```bash
jupyter notebook langgraph_simple.ipynb
```

---

## 🚀 사용 예시

```python
question = "체력이 안좋고 살이 계속 찌는데 어떤 운동을 할까"

result = graph.invoke({
    "question": question,
    "symptoms": [],
    "exercise_candidates": [],
    "final_answer": ""
})

print(result["final_answer"])
```

---

## 📁 파일 구조

```
📦 프로젝트
 ┣ 📓 langgraph_simple.ipynb
 ┣ 📁 images
 │   ┣ 🖼️ graph_structure.png   # LangGraph 에이전트 구조도
 │   ┣ 🖼️ result1.png           # 증상 추출 & 운동 후보 출력
 │   └ 🖼️ result2.png           # 최종 운동 추천 답변 출력
 └ 📄 README.md
```

---

## 📝 라이선스

MIT License

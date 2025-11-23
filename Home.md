# 🌳 Garden of Eden V3 - 완전 가이드

> **"사람의 외로움을 제거하면서 옆에서 친구처럼 도와주고 위로해주기도하고 나의 생산성을 올려주는 자비스를 만든다"**
>
> *"Creating JARVIS that eliminates loneliness, supports you like a friend, comforts you, and enhances your productivity"*

**Version**: 3.4.0 (Phase 5 Complete - Reasoning Engine 2.0)  
**Last Updated**: 2025-11-23  
**Platform**: macOS • Windows • Linux  
**License**: MIT

---

## 📖 목차 (Table of Contents)

### 시작하기 (Getting Started)
- [프로젝트 소개](#-프로젝트-소개)
- [왜 Garden of Eden인가](#-왜-garden-of-eden인가)
- [빠른 시작 (5분)](#-빠른-시작-5분)
- [시스템 요구사항](#-시스템-요구사항)

### 핵심 기능 (Core Features)
- [AI 지능](#-ai-지능)
- [Reasoning Engine 2.0](#-reasoning-engine-20-phase-5)
- [RAG 메모리 시스템](#-rag-메모리-시스템)
- [GPU 가속](#-gpu-가속)
- [페르소나 & LoRA](#-페르소나--lora-파인튜닝)

### 고급 기능 (Advanced Features)
- [Chain-of-Thought](#chain-of-thought-추론)
- [Visual Analyzer](#visual-analyzer)
- [Context Enricher](#context-enricher)
- [Semantic Wiki](#semantic-wiki)
- [Task Planner](#task-planner)

### API & 개발
- [Tauri 커맨드](#-tauri-커맨드-api)
- [서비스 아키텍처](#-서비스-아키텍처)
- [데이터베이스](#-데이터베이스-스키마)

### 문제 해결
- [일반적인 문제](#-일반적인-문제)
- [FAQ](#-자주-묻는-질문-faq)

---

## 🎯 프로젝트 소개

Garden of Eden V3는 **Tony Stark의 JARVIS에서 영감을 받은 100% 로컬 AI 어시스턴트**입니다.

### 핵심 철학

```
🔒 100% Private    모든 데이터는 당신의 컴퓨터에만 저장
⚡ 100% Local      클라우드 없이 완전히 로컬에서 작동
💰 0% Cloud        클라우드 API 비용 제로
🆓 0% Subscription 평생 무료, 구독료 없음
```

### 기술 스택

- **프레임워크**: Tauri 2.9 (Rust + React)
- **LLM**: Qwen 2.5 14B (9.0GB Q4_K_M via Ollama)
- **임베딩**: BGE-M3 (543MB INT8, 1024-dim)
- **벡터 DB**: LanceDB (10-100배 성능)
- **UI**: React 18 + TypeScript + Tailwind

---

## ✨ 왜 Garden of Eden인가?

### vs 클라우드 AI (ChatGPT, Claude)

| 특징 | Garden of Eden | 클라우드 AI |
|------|----------------|-------------|
| 프라이버시 | ✅ 모든 데이터 로컬 | ❌ 클라우드 전송 |
| 비용 | ✅ 완전 무료 | ❌ 월 $20-200 |
| 오프라인 | ✅ 작동 | ❌ 불가능 |
| 속도 | ✅ 2-4초 | ⚠️ 네트워크 의존 |
| 커스터마이징 | ✅ 10개 파라미터 + LoRA | ❌ 제한적 |

---

## 🚀 빠른 시작 (5분)

### 설치

#### Option 1: 바이너리 다운로드 (권장)

1. [GitHub Releases](https://github.com/wannahappyaroundme/Garden_of_Eden_V3/releases) 방문
2. 다운로드:
   - **macOS**: `Garden of Eden V3_1.0.0_aarch64.dmg`
   - **Windows**: `Garden of Eden V3_1.0.0_x64-setup.msi`

#### Option 2: 소스에서 빌드

\`\`\`bash
git clone https://github.com/wannahappyaroundme/Garden_of_Eden_V3.git
cd Garden_of_Eden_V3
npm install
npm run dev
\`\`\`

### 첫 실행

온보딩 마법사가 자동으로 안내합니다:

1. 언어 선택 (한국어/English)
2. Ollama 자동 설치 (필요시)
3. 모델 다운로드 (Qwen 2.5 14B, ~10-15분)
4. 페르소나 설정
5. 채팅 시작! 🎉

---

## 💻 시스템 요구사항

### 추론/대화용

**최소**:
- RAM: 16GB
- 저장공간: 20GB
- GPU: 선택 (CPU도 작동, 단 느림)

**권장**:
- RAM: 24GB+
- GPU: RTX 4090 / M3 Max
- SSD 필수

### LoRA 파인튜닝용

**최소**:
- GPU VRAM: 16GB
- RAM: 24GB

**권장**:
- GPU VRAM: 24GB+ (RTX 4090, M3 Max)
- RAM: 32GB+

---

## 🤖 AI 지능

### Qwen 2.5 14B

**스펙**:
- 파라미터: 14.8B
- 양자화: Q4_K_M (4-bit)
- 크기: 9.0GB
- Context: 128K tokens

**성능**:
```
M3 Max:      ~25ms/token (2-3초)
RTX 4090:    ~20ms/token (2-3초)
CPU (i9):    ~200ms/token (10-15초)
```

### BGE-M3 Embeddings

**스펙**:
- 차원: 1024-dim
- 다국어: 100+ languages
- 크기: 543MB (INT8)

**성능**:
```
M3 Max (CoreML):    ~40ms
RTX 4090 (CUDA):    ~40ms
CPU:                ~300ms
```

---

## 🧠 Reasoning Engine 2.0 (Phase 5)

4-Stage Sequential Pipeline:

\`\`\`
Stage 1: Context Gathering
├─ Visual Analyzer (LLaVA 2GB lazy load)
├─ Context Enricher (5 sources)
└─ Temporal/Window/Conversation/RAG

Stage 2: Knowledge Management
├─ Semantic Wiki (fact extraction)
├─ Memory Enhancer (quality scoring)
└─ BGE-M3 semantic search

Stage 3: Reasoning
├─ Chain-of-Thought (multi-step)
├─ Confidence scoring (> 0.6)
└─ Self-correction + LRU cache

Stage 4: Learning & Planning
├─ Task Planner (decomposition)
├─ Learning Style (VARK)
└─ Goal Tracker (milestones)
\`\`\`

### Chain-of-Thought 추론

멀티스텝 추론 with self-correction:

**Features**:
- 최대 5 steps
- Confidence 0.0-1.0
- Auto retry if < 0.6
- LRU cache (50 entries)

**API**:
\`\`\`typescript
const result = await window.api.cotReason("What is 15% of 240?", 3);
// { steps: [...], final_answer: "36", confidence: 0.95 }
\`\`\`

### Visual Analyzer

LLaVA 7B 이미지 이해:

**Lazy Loading**: 0MB idle → 2GB active → 0MB unloaded

**API**:
\`\`\`typescript
const analysis = await window.api.visualAnalyzeScreen('detailed');
// { description, objects, text, colors, ui_elements }
\`\`\`

### Context Enricher

5개 소스 집계:

1. Conversation (priority 4)
2. Visual (priority 3)
3. Active Window (priority 3)
4. RAG (priority 2)
5. Temporal (priority 1)

**Token Budget**: 1000 tokens (≈4000 chars)

### Semantic Wiki

자동 사실 추출 & 지식 베이스:

**Categories**:
- Preference (선호도)
- Knowledge (지식)
- Task (할 일)
- Definition (정의)
- Instruction (명령)
- Other (기타)

**API**:
\`\`\`typescript
const facts = await window.api.wikiExtractFacts(conversationId);
const results = await window.api.wikiSearch("Rust", 5);
\`\`\`

### Task Planner

자율적 작업 분해:

**Features**:
- LLM 분해
- 의존성 그래프 (Kahn's 알고리즘)
- Critical path 분석

**API**:
\`\`\`typescript
const tasks = await window.api.taskDecompose(
  "Create a web scraper"
);
\`\`\`

---

## 💾 RAG 메모리 시스템

### RAG v2.0 - LanceDB

**v1.0 → v2.0**:
```
TF-IDF (128-dim)      → BGE-M3 (1024-dim)
SQLite                → LanceDB
~500ms/query          → ~40-50ms/query
                        (10-100배 빠름!)
```

### RAFT - Hallucination Reduction

환각 감소: 15% → 3% (**5배 개선**)

---

## ⚡ GPU 가속

모든 플랫폼에서 GPU 지원:

| 플랫폼 | EP | 지원 GPU | 성능 |
|--------|-----|---------|------|
| macOS | CoreML | M1/M2/M3 | ~40ms |
| Windows | DirectML | AMD/NVIDIA/Intel | ~50-150ms |
| Linux | CUDA | NVIDIA | ~40-100ms |

### GPU 설정

#### macOS
자동 활성화 (Metal)

#### Windows
DirectML 자동 감지
드라이버 최신 유지

#### Linux
\`\`\`bash
# CUDA 설치
sudo apt install cuda-12-0 libcudnn8
\`\`\`

---

## 🎭 페르소나 & LoRA 파인튜닝

### 10가지 파라미터 (0-10)

1. Formality (격식)
2. Verbosity (장황함)
3. Humor (유머)
4. Emoji Usage (이모지)
5. Empathy (공감)
6. Creativity (창의성)
7. Proactiveness (능동성)
8. Technical Depth (기술 깊이)
9. Code Examples (코드 예제)
10. Questioning (질문)

### 프리셋

- **Default**: 균형
- **Professional**: 격식, 간결
- **Friendly**: 캐주얼, 공감
- **Technical**: 기술적, 상세
- **Creative**: 창의적, 유머
- **Teacher**: 소크라테스식, 질문

### LoRA 파인튜닝

**1인 1모델 시스템**:

```
Base model: 30GB (1번, 공유)
Adapter: 50-200MB (사용자당)
비용: 100배 절감!
```

**워크플로우**:

1. 훈련 데이터 내보내기
   \`\`\`typescript
   await window.api.loraExportTrainingData(userId, 'alpaca', 0.7)
   \`\`\`

2. LLaMA-Factory로 훈련 (1-3시간)
   \`\`\`bash
   python src/train_bash.py \\
     --model_name qwen2.5-14b \\
     --lora_rank 16 \\
     --num_epochs 3
   \`\`\`

3. 어댑터 등록
   \`\`\`typescript
   await window.api.loraRegisterAdapter(...)
   \`\`\`

4. A/B 테스팅
5. 활성화

---

## 🛠️ Tauri 커맨드 API

### Phase 5 Commands (54 new)

#### Chain-of-Thought (5)
\`\`\`typescript
window.api.cotReason(query, max_steps)
window.api.cotGetCacheStats()
window.api.cotClearCache()
\`\`\`

#### Visual Analyzer (6)
\`\`\`typescript
window.api.visualAnalyzeImage(path, prompt, level)
window.api.visualAnalyzeScreen(level)
window.api.visualIsLoaded()
\`\`\`

#### Semantic Wiki (7)
\`\`\`typescript
window.api.wikiExtractFacts(conversation_id)
window.api.wikiSearch(query, top_k)
window.api.wikiGetByEntity(entity)
\`\`\`

#### Task Planner (9)
\`\`\`typescript
window.api.taskDecompose(description)
window.api.taskCreate(title, description)
window.api.taskGenerateExecutionPlan(task_id)
\`\`\`

### Core Commands

#### AI & Chat
\`\`\`typescript
window.api.sendMessage(conversationId, content)
window.api.getConversations()
window.api.createConversation(title)
\`\`\`

#### RAG
\`\`\`typescript
window.api.ragSearch(query, top_k)
window.api.ragStoreEpisode(user_msg, ai_resp, metadata)
\`\`\`

#### Persona
\`\`\`typescript
window.api.getPersonaSettings()
window.api.updatePersonaSettings(settings)
window.api.detectPersonality(userId)
\`\`\`

---

## 🏗️ 서비스 아키텍처

### Core (8)
- ollama.rs - Ollama 통합
- embedding.rs - BGE-M3 임베딩
- learning.rs - 페르소나 최적화
- personality_detector.rs - Big Five
- lora_data_collector.rs - 훈련 데이터
- lora_adapter_manager.rs - 어댑터 관리

### RAG (6)
- rag_v2.rs - LanceDB RAG
- raft.rs - 환각 감소
- vector_store.rs - 벡터 검색
- temporal_memory.rs - 시간적 메모리
- memory_consolidation.rs - 메모리 통합

### Reasoning (8)
- chain_of_thought.rs - CoT
- visual_analyzer.rs - LLaVA
- context_enricher.rs - 맥락 집계
- semantic_wiki.rs - 지식 베이스
- memory_enhancer.rs - 품질 향상
- task_planner.rs - 작업 분해
- learning_style_adapter.rs - VARK
- goal_tracker.rs - 목표 추적

### Integration (8+)
- screen.rs - 화면 캡처
- active_window.rs - 활성 창
- file.rs - 파일 작업
- git.rs - Git 통합
- calendar.rs - 캘린더
- webhook.rs - Webhook
- plugin_runtime.rs - V8 플러그인

---

## 🗄️ 데이터베이스 스키마

### Core Tables
\`\`\`sql
-- 대화
CREATE TABLE conversations (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  created_at DATETIME,
  updated_at DATETIME
);

-- 메시지
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  conversation_id TEXT NOT NULL,
  role TEXT CHECK(role IN ('user', 'assistant')),
  content TEXT NOT NULL,
  created_at DATETIME,
  FOREIGN KEY (conversation_id) REFERENCES conversations(id)
);

-- 페르소나
CREATE TABLE persona_settings (
  id INTEGER PRIMARY KEY,
  formality INTEGER CHECK(formality BETWEEN 0 AND 10),
  verbosity INTEGER CHECK(verbosity BETWEEN 0 AND 10),
  humor INTEGER CHECK(humor BETWEEN 0 AND 10),
  -- ... 7 more parameters
);
\`\`\`

### Phase 5 Tables (10)
\`\`\`sql
-- Visual Memories
CREATE TABLE visual_memories (
  id TEXT PRIMARY KEY,
  description TEXT,
  objects TEXT,  -- JSON
  created_at DATETIME
);

-- Wiki Facts
CREATE TABLE wiki_facts (
  id TEXT PRIMARY KEY,
  entity TEXT,
  fact_type TEXT,
  content TEXT,
  confidence REAL
);

-- Tasks
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  title TEXT,
  status TEXT,
  priority TEXT,
  dependencies TEXT  -- JSON
);

-- Learning Profiles
CREATE TABLE learning_style_profiles (
  user_id TEXT PRIMARY KEY,
  visual_score REAL,
  auditory_score REAL,
  reading_score REAL,
  kinesthetic_score REAL
);
\`\`\`

---

## 🆘 일반적인 문제

### 1. Ollama 연결 실패

\`\`\`bash
# Ollama 실행 확인
curl http://localhost:11434/api/tags

# 재시작
ollama serve
\`\`\`

### 2. GPU 인식 안 됨

**macOS**: 자동 (Metal)
**Windows**: 드라이버 업데이트
**Linux**:
\`\`\`bash
nvidia-smi  # CUDA 확인
\`\`\`

### 3. 메모리 부족

작은 모델 사용:
\`\`\`bash
ollama pull qwen2.5:7b  # 9GB → 4.7GB
ollama pull qwen2.5:3b  # 2GB
\`\`\`

### 4. 데이터베이스 손상

\`\`\`bash
# macOS
rm -rf ~/Library/Application\\ Support/garden-of-eden-v3/data.db

# Windows
del %APPDATA%\\garden-of-eden-v3\\data.db
\`\`\`

---

## 💡 자주 묻는 질문 (FAQ)

**Q: 완전 오프라인 작동?**
A: 네! 모델 다운로드 후 100% 오프라인.

**Q: 안전한가요?**
A: 모든 데이터 로컬 (AES-256 암호화).

**Q: 다른 언어 지원?**
A: 100+ 언어 (Qwen 2.5 14B).

**Q: GPU 없이 작동?**
A: 네, CPU로 가능 (단, 느림).

**Q: M1 Air (8GB) 작동?**
A: 어려움. 최소 16GB RAM 권장.

**Q: RTX 3060 (12GB) 충분?**
A: 추론 OK. LoRA 훈련은 tight.

---

## 📚 추가 리소스

### 문서
- [README.md](../README.md) - 프로젝트 개요
- [QUICKSTART.md](../docs/QUICKSTART.md) - 빠른 시작
- [TROUBLESHOOTING.md](../docs/TROUBLESHOOTING.md) - 문제 해결
- [LORA_FINE_TUNING_GUIDE.md](../docs/LORA_FINE_TUNING_GUIDE.md) - LoRA 가이드

### 커뮤니티
- [GitHub Issues](https://github.com/wannahappyaroundme/Garden_of_Eden_V3/issues)
- [GitHub Discussions](https://github.com/wannahappyaroundme/Garden_of_Eden_V3/discussions)
- Email: bu5119@hanyang.ac.kr

### 로드맵

**완료** (v3.4.0):
- ✅ Phase 1-5
- ✅ GPU 가속 (All platforms)
- ✅ Reasoning Engine 2.0

**진행 중** (v3.5.0):
- 🔄 Whisper Large V3
- 🔄 Plugin Marketplace

**계획** (v3.6.0+):
- 📅 Phase 6-7
- 📅 Stable Diffusion
- 📅 Linux Build

---

## 🎉 축하합니다!

이제 다음을 할 수 있습니다:
- ✅ Garden of Eden 설치
- ✅ 페르소나 커스터마이징
- ✅ LoRA 파인튜닝
- ✅ GPU 가속 설정
- ✅ API 활용

**질문/피드백?**
- GitHub Issues
- Email: bu5119@hanyang.ac.kr

---

<div align="center">

**Made with ❤️ by [Matthew](https://github.com/wannahappyaroundme)**

**Privacy-First • Local-First • Open Source**

⭐ **Star를 눌러주세요!**

*Last updated: 2025-11-23*

</div>

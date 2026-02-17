# Stoa — ML/AI 파이프라인 아키텍처

> **최종 업데이트:** 2026-02-17
> **담당:** ML/AI 팀
> **레포지토리:** `stoa-ml`, `stoa-backend`

---

## 목차

1. [개요](#1-개요)
2. [모델 서빙 아키텍처](#2-모델-서빙-아키텍처)
3. [파이프라인 1 — 뉴스 감성 분석](#3-파이프라인-1--뉴스-감성-분석)
4. [파이프라인 2 — Fed/FOMC 실시간 트랜스크립션](#4-파이프라인-2--fedfomc-실시간-트랜스크립션)
5. [파이프라인 3 — 이상 탐지](#5-파이프라인-3--이상-탐지)
6. [파이프라인 4 — 크로스 에셋 상관관계 엔진](#6-파이프라인-4--크로스-에셋-상관관계-엔진)
7. [파이프라인 5 — 어닝 영향 예측](#7-파이프라인-5--어닝-영향-예측)
8. [파이프라인 6 — AI 일일 다이제스트](#8-파이프라인-6--ai-일일-다이제스트)
9. [파이프라인 7 — 피처 엔지니어링](#9-파이프라인-7--피처-엔지니어링)
10. [임베딩 & 벡터 검색](#10-임베딩--벡터-검색)
11. [Temporal.io 워크플로우](#11-temporalio-워크플로우)
12. [인프라 및 배포](#12-인프라-및-배포)

---

## 1. 개요

Stoa 플랫폼에서 AI는 단순한 부가 기능이 아니라 **핵심 차별화 요소**이다. 기존 주식 분석 플랫폼이 차트와 재무 데이터를 나열하는 데 그치는 반면, Stoa는 AI를 통해 뉴스 감성 분석, 시장 이상 탐지, 실시간 Fed 발언 분석, 어닝 예측 등 투자자가 직접 수행하기 어려운 고차원 분석을 자동으로 제공한다.

### 다중 모델 접근 방식

Stoa는 하나의 만능 모델에 의존하지 않고, 각 작업에 최적화된 다중 모델을 조합하여 사용한다.

| 모델 유형 | 사용 모델 | 용도 |
|-----------|---------|------|
| LLM (텍스트 분석) | Claude 4.5 Sonnet | 뉴스 감성 분석, FOMC 분석, 다이제스트 생성 |
| 음성 인식 (STT) | Deepgram Nova-3 | Fed/FOMC 실시간 트랜스크립션 |
| 임베딩 | Voyage AI (voyage-finance-2) | 금융 텍스트 벡터화, 시맨틱 검색 |
| 커스텀 ML | PyTorch / scikit-learn | 이상 탐지, 상관관계 분석, 어닝 예측 |
| 피처 엔지니어링 | pandas / NumPy | 기술적 지표 계산, 데이터 전처리 |

### 설계 원칙

1. **레이턴시 최우선:** 실시간 시장 환경에서 AI 분석이 의미를 가지려면 빠른 응답이 필수이다. 각 파이프라인에 엄격한 SLA를 설정한다.
2. **비용 효율성:** LLM 호출은 비용이 크므로, 캐싱, 배치 처리, 모델 선택 최적화를 통해 비용을 관리한다.
3. **점진적 개선:** 초기에는 간단한 규칙 기반 + LLM 조합으로 시작하고, 데이터가 축적되면 커스텀 모델로 점진적으로 대체한다.
4. **페일오버:** AI 서비스 장애 시에도 기본 데이터 서비스는 정상 동작해야 한다. AI 기능은 graceful degradation을 지원한다.

---

## 2. 모델 서빙 아키텍처

### 2.1 전체 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                        클라이언트 (웹/모바일)                     │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTPS / WebSocket
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Go 백엔드 (stoa-backend)                     │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ REST API │  │WebSocket │  │  Kafka   │  │   Temporal    │  │
│  │ Handler  │  │  Hub     │  │ Consumer │  │   Client      │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───────┬───────┘  │
│       │              │              │                │          │
│       └──────────────┴──────────────┴────────────────┘          │
│                            │                                    │
│                         gRPC (50051)                            │
│                            │                                    │
└────────────────────────────┼────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Python ML 서비스 (stoa-ml)                      │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    gRPC Server                            │  │
│  └──────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│  ┌───────────┐  ┌───────────┴────┐  ┌──────────────────────┐  │
│  │ 감성 분석  │  │ FOMC 분석     │  │  이상 탐지           │  │
│  │  모듈     │  │  모듈         │  │   모듈               │  │
│  └─────┬─────┘  └───────┬───────┘  └──────────┬───────────┘  │
│        │                │                      │               │
│  ┌─────┴─────┐  ┌───────┴───────┐  ┌──────────┴───────────┐  │
│  │ 상관관계  │  │ 어닝 예측     │  │  다이제스트 생성      │  │
│  │  엔진    │  │  모듈         │  │   모듈               │  │
│  └─────┬─────┘  └───────┬───────┘  └──────────┬───────────┘  │
│        │                │                      │               │
│  ┌─────┴────────────────┴──────────────────────┴───────────┐  │
│  │              공통 레이어                                   │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐  │  │
│  │  │  Claude  │ │ Deepgram │ │ Voyage   │ │  피처 엔진 │  │  │
│  │  │  Client  │ │  Client  │ │  Client  │ │  (pandas)  │  │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
         │              │              │
         ▼              ▼              ▼
    ┌─────────┐   ┌──────────┐   ┌─────────┐
    │PostgreSQL│   │  QuestDB │   │ Valkey  │
    │(pgvector)│   │(시계열)  │   │ (캐시)  │
    └─────────┘   └──────────┘   └─────────┘
```

### 2.2 Go 백엔드 ↔ Python ML 서비스 통신

Go 백엔드와 Python ML 서비스 간 통신은 **gRPC**를 사용한다. gRPC는 Protocol Buffers 기반의 고성능 RPC 프레임워크로, 타입 안전성과 낮은 레이턴시를 보장한다.

```protobuf
// proto/ml_service.proto
syntax = "proto3";
package stoa.ml.v1;

option go_package = "github.com/stoa-app/stoa-backend/gen/ml/v1";

service MLService {
  // 뉴스 감성 분석
  rpc AnalyzeNewsSentiment(SentimentRequest) returns (SentimentResponse);

  // FOMC 실시간 분석
  rpc AnalyzeFOMCTranscript(FOMCRequest) returns (stream FOMCResponse);

  // 이상 탐지 결과 조회
  rpc GetAnomalies(AnomalyRequest) returns (AnomalyResponse);

  // 상관관계 매트릭스 계산
  rpc GetCorrelationMatrix(CorrelationRequest) returns (CorrelationResponse);

  // 어닝 영향 예측
  rpc PredictEarningsImpact(EarningsRequest) returns (EarningsResponse);

  // 일일 다이제스트 생성
  rpc GenerateDailyDigest(DigestRequest) returns (DigestResponse);

  // 텍스트 임베딩 생성
  rpc GenerateEmbedding(EmbeddingRequest) returns (EmbeddingResponse);

  // 시맨틱 검색
  rpc SemanticSearch(SearchRequest) returns (SearchResponse);
}

// ───────────── 공통 타입 ─────────────

message Ticker {
  string symbol = 1;
  string name = 2;
}

// ───────────── 감성 분석 ─────────────

message SentimentRequest {
  string article_id = 1;
  string title = 2;
  string content = 3;
  repeated Ticker related_tickers = 4;
}

message SentimentResponse {
  string article_id = 1;
  double overall_score = 2;           // 1.0 ~ 10.0
  string sentiment_label = 3;         // "매우 부정" ~ "매우 긍정"
  string summary = 4;                 // 한국어 요약
  repeated TickerSentiment ticker_sentiments = 5;
  double confidence = 6;              // 0.0 ~ 1.0
  int64 processing_time_ms = 7;
}

message TickerSentiment {
  string symbol = 1;
  double score = 2;
  string impact_summary = 3;
  string direction = 4;               // "bullish", "bearish", "neutral"
}

// ───────────── FOMC 분석 ─────────────

message FOMCRequest {
  string session_id = 1;
  string transcript_chunk = 2;
  string speaker = 3;
  int64 timestamp_ms = 4;
}

message FOMCResponse {
  string session_id = 1;
  string transcript = 2;
  string analysis = 3;
  string market_impact = 4;           // "hawkish", "dovish", "neutral"
  double hawkish_score = 5;           // -1.0 (dovish) ~ +1.0 (hawkish)
  repeated string key_phrases = 6;
  repeated AssetImpact asset_impacts = 7;
}

message AssetImpact {
  string asset_class = 1;             // "equities", "bonds", "commodities", "fx"
  string direction = 2;               // "positive", "negative", "neutral"
  string reasoning = 3;
}
```

### 2.3 Temporal.io 기반 오케스트레이션

장시간 실행되는 ML 워크플로우와 복잡한 파이프라인은 **Temporal.io**로 오케스트레이션한다. Temporal은 내구성 있는 워크플로우 실행을 보장하므로, 중간에 실패하더라도 자동으로 재시도하고 상태를 복구한다.

```
┌────────────────────────────────────────────────────┐
│                Temporal Cluster                      │
│                                                    │
│  ┌─────────────────────────────────────────────┐  │
│  │            워크플로우 큐                      │  │
│  │                                             │  │
│  │  news-sentiment-queue ──→ 감성 분석 워커     │  │
│  │  fomc-analysis-queue  ──→ FOMC 분석 워커     │  │
│  │  anomaly-queue        ──→ 이상 탐지 워커     │  │
│  │  digest-queue         ──→ 다이제스트 워커    │  │
│  │  earnings-queue       ──→ 어닝 예측 워커     │  │
│  │  feature-eng-queue    ──→ 피처 엔진 워커     │  │
│  └─────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────┘
```

---

## 3. 파이프라인 1 — 뉴스 감성 분석

### 3.1 개요

뉴스 기사와 소셜 미디어 포스트를 실시간으로 분석하여 각 종목에 대한 감성 점수(1-10)를 산출한다. 이 점수는 주식 상세 페이지, 알림, 다이제스트 등에 활용된다.

**SLA:**
- 레이턴시: < 5초 (뉴스 수신 → 감성 점수 생성)
- 처리량: 분당 최대 100건
- 가용성: 99.5%

### 3.2 파이프라인 흐름

```
뉴스 소스                     스트리밍              ML 처리                 저장/배포
───────────                 ─────────            ────────               ──────────

NewsAPI     ─┐
Benzinga    ─┤  ┌──────────┐   ┌──────────┐   ┌──────────────┐   ┌─────────┐
SEC Filing  ─┼─→│ news.raw │──→│ 전처리    │──→│ Claude 4.5   │──→│PostgreSQL│
Reddit      ─┤  │ (Kafka)  │   │ & 중복제거│   │ Sonnet 분석  │   │(감성DB) │
Twitter/X   ─┘  └──────────┘   └──────────┘   └──────┬───────┘   └─────────┘
                                                       │
                                                       ├──→ Valkey (캐시)
                                                       │
                                                       ├──→ news.analyzed (Kafka)
                                                       │        │
                                                       │        └──→ WebSocket 푸시
                                                       │
                                                       └──→ Typesense (검색 인덱스)
```

### 3.3 Claude 4.5 Sonnet 프롬프트 설계

```python
# stoa-ml/services/sentiment/analyzer.py

SENTIMENT_SYSTEM_PROMPT = """당신은 금융 뉴스 감성 분석 전문가입니다.
주어진 뉴스 기사를 분석하여 관련 종목에 대한 투자 감성을 평가합니다.

분석 기준:
1. 기사의 전반적인 논조 (긍정/부정/중립)
2. 각 관련 종목에 대한 구체적 영향
3. 단기(1-3일) vs 중기(1-3개월) 영향 구분
4. 신뢰도 수준 (확정적 사실 vs 추측/루머)

점수 기준 (1-10):
1-2: 매우 부정적 (파산, 사기, 대규모 소송)
3-4: 부정적 (실적 하회, 다운그레이드, 규제 강화)
5: 중립 (영향 없음 또는 혼재)
6-7: 긍정적 (실적 상회, 업그레이드, 신제품)
8-9: 매우 긍정적 (인수합병, 대형 계약, 혁신적 발표)
10: 극도로 긍정적 (역사적 돌파구)

반드시 JSON 형식으로 응답하세요."""

SENTIMENT_USER_TEMPLATE = """다음 뉴스 기사를 분석해주세요:

제목: {title}
출처: {source}
발행일: {published_at}
관련 종목: {tickers}

본문:
{content}

다음 JSON 형식으로 응답하세요:
{{
  "overall_score": <1-10>,
  "sentiment_label": "<매우 부정적|부정적|중립|긍정적|매우 긍정적>",
  "summary": "<2-3문장 핵심 요약>",
  "ticker_sentiments": [
    {{
      "symbol": "<종목코드>",
      "score": <1-10>,
      "direction": "<bullish|bearish|neutral>",
      "impact_summary": "<해당 종목에 대한 구체적 영향>",
      "time_horizon": "<short_term|medium_term|long_term>"
    }}
  ],
  "key_factors": ["<핵심 요인 1>", "<핵심 요인 2>", ...],
  "confidence": <0.0-1.0>
}}"""
```

### 3.4 구현 세부사항

```python
# stoa-ml/services/sentiment/service.py

import anthropic
import hashlib
from datetime import datetime, timedelta
from typing import Optional

class NewsSentimentService:
    """뉴스 감성 분석 서비스

    Claude 4.5 Sonnet을 사용하여 뉴스 기사의 감성을 분석하고
    종목별 영향도를 산출한다.
    """

    def __init__(self, config: SentimentConfig):
        self.client = anthropic.Anthropic(api_key=config.anthropic_api_key)
        self.model = "claude-sonnet-4-5-20250514"
        self.cache = ValkeyCacheClient(config.valkey_url)
        self.db = PostgresClient(config.database_url)

    async def analyze(self, article: NewsArticle) -> SentimentResult:
        """뉴스 기사 감성 분석 수행

        1. 캐시에서 기존 분석 결과 확인
        2. 중복 기사 탐지 (제목 해시 기반)
        3. Claude API 호출
        4. 결과 저장 및 캐시
        5. 이벤트 발행
        """
        # 캐시 확인
        cache_key = f"sentiment:{hashlib.sha256(article.url.encode()).hexdigest()}"
        cached = await self.cache.get(cache_key)
        if cached:
            return SentimentResult.from_cache(cached)

        # 중복 기사 탐지 (24시간 내 유사 기사)
        if await self._is_duplicate(article):
            return await self._get_similar_result(article)

        # Claude API 호출
        response = await self.client.messages.create(
            model=self.model,
            max_tokens=1024,
            system=SENTIMENT_SYSTEM_PROMPT,
            messages=[{
                "role": "user",
                "content": SENTIMENT_USER_TEMPLATE.format(
                    title=article.title,
                    source=article.source,
                    published_at=article.published_at.isoformat(),
                    tickers=", ".join([t.symbol for t in article.tickers]),
                    content=article.content[:3000]  # 토큰 제한을 위해 잘라냄
                )
            }]
        )

        # JSON 파싱 및 검증
        result = self._parse_response(response.content[0].text, article)

        # 결과 저장
        await self.db.save_sentiment(result)
        await self.cache.set(cache_key, result.to_cache(), ttl=3600)

        # 이벤트 발행 (Kafka)
        await self._publish_event(result)

        return result

    async def _is_duplicate(self, article: NewsArticle) -> bool:
        """24시간 내 유사한 기사가 있는지 확인
        제목의 유사도(Jaccard similarity)를 기반으로 판단.
        """
        recent_titles = await self.db.get_recent_titles(
            tickers=[t.symbol for t in article.tickers],
            since=datetime.utcnow() - timedelta(hours=24)
        )
        for title in recent_titles:
            if self._jaccard_similarity(article.title, title) > 0.7:
                return True
        return False

    def _parse_response(self, raw: str, article: NewsArticle) -> SentimentResult:
        """Claude 응답을 파싱하고 유효성을 검증한다.
        점수 범위(1-10), 필수 필드 존재 여부 등을 확인.
        """
        import json
        data = json.loads(raw)

        # 점수 범위 검증
        overall_score = max(1.0, min(10.0, float(data["overall_score"])))

        ticker_sentiments = []
        for ts in data.get("ticker_sentiments", []):
            ticker_sentiments.append(TickerSentiment(
                symbol=ts["symbol"],
                score=max(1.0, min(10.0, float(ts["score"]))),
                direction=ts["direction"],
                impact_summary=ts["impact_summary"],
                time_horizon=ts.get("time_horizon", "short_term")
            ))

        return SentimentResult(
            article_id=article.id,
            overall_score=overall_score,
            sentiment_label=data["sentiment_label"],
            summary=data["summary"],
            ticker_sentiments=ticker_sentiments,
            key_factors=data.get("key_factors", []),
            confidence=max(0.0, min(1.0, float(data["confidence"]))),
            model_version=self.model,
            analyzed_at=datetime.utcnow()
        )
```

### 3.5 성능 최적화

| 최적화 기법 | 설명 | 효과 |
|------------|------|------|
| 응답 캐싱 | 동일 URL 기사 결과를 1시간 캐싱 | API 호출 30% 절감 |
| 중복 탐지 | 유사 기사 분석 건너뛰기 | API 호출 20% 절감 |
| 배치 처리 | 비급한 기사 5건씩 묶어 분석 | 처리량 향상 |
| 본문 제한 | 3,000자로 본문 절단 | 토큰 비용 절감 |
| 프롬프트 캐싱 | Claude의 prompt caching 활용 | 비용 90% 절감 (시스템 프롬프트) |

---

## 4. 파이프라인 2 — Fed/FOMC 실시간 트랜스크립션

### 4.1 개요

연방준비제도(Fed) 의장 기자회견, FOMC 회의 결과 발표, 주요 Fed 위원 연설 등을 실시간으로 트랜스크립션하고, AI로 시장 영향을 즉시 분석한다. 이는 트레이더에게 결정적인 정보 우위를 제공한다.

**SLA:**
- 음성→텍스트 레이턴시: < 1초
- 텍스트→분석 레이턴시: < 3초
- 전체 레이턴시 (음성→분석): < 5초
- 가용성: 99.9% (이벤트 발생 시)

### 4.2 파이프라인 흐름

```
음성 소스            음성 인식          AI 분석           전달
──────────         ─────────        ────────          ─────

FOMC 라이브  ──→  Deepgram     ──→  Claude 4.5  ──→  WebSocket
스트림             Nova-3           Sonnet           (실시간 푸시)
(오디오)        (실시간 STT)    (시장 영향 분석)          │
                    │                  │               │
                    ▼                  ▼               ▼
               텍스트 버퍼         분석 결과        클라이언트
              (문장 단위)       (hawkish/dovish)    대시보드
                    │                  │
                    └───── 저장 ────→ PostgreSQL
                                      QuestDB (타임라인)
```

### 4.3 Deepgram Nova-3 통합

```python
# stoa-ml/services/fomc/transcription.py

import asyncio
from deepgram import DeepgramClient, LiveOptions, LiveTranscriptionEvents

class FOMCTranscriptionService:
    """FOMC 실시간 트랜스크립션 서비스

    Deepgram Nova-3 모델을 사용하여 Fed 이벤트의
    실시간 음성을 텍스트로 변환한다.
    """

    def __init__(self, config: FOMCConfig):
        self.deepgram = DeepgramClient(config.deepgram_api_key)
        self.claude_analyzer = FOMCAnalyzer(config)
        self.sentence_buffer = ""
        self.analysis_queue = asyncio.Queue()

    async def start_live_session(self, session_id: str, audio_stream):
        """실시간 트랜스크립션 세션 시작

        오디오 스트림을 수신하여 Deepgram으로 전송하고,
        문장 단위로 Claude 분석을 트리거한다.
        """
        options = LiveOptions(
            model="nova-3",
            language="en-US",
            smart_format=True,
            punctuate=True,
            diarize=True,           # 화자 분리
            filler_words=False,     # 필러 단어 제거
            interim_results=True,   # 중간 결과 전송
            utterance_end_ms=1000,  # 문장 종료 감지 임계값
            encoding="linear16",
            sample_rate=16000,
            channels=1
        )

        connection = self.deepgram.listen.asynclive.v("1")

        # 이벤트 핸들러 등록
        connection.on(LiveTranscriptionEvents.Transcript, self._on_transcript)
        connection.on(LiveTranscriptionEvents.UtteranceEnd, self._on_utterance_end)
        connection.on(LiveTranscriptionEvents.Error, self._on_error)

        await connection.start(options)

        # 오디오 스트림 전달
        async for chunk in audio_stream:
            await connection.send(chunk)

        await connection.finish()

    async def _on_transcript(self, client, result, **kwargs):
        """트랜스크립트 수신 콜백

        중간 결과(is_final=False)는 UI에 미리 보여주고,
        최종 결과(is_final=True)는 분석 큐에 추가한다.
        """
        transcript = result.channel.alternatives[0]

        if result.is_final:
            self.sentence_buffer += transcript.text + " "

            # 완성된 문장이면 분석 큐에 추가
            if self._is_complete_sentence(self.sentence_buffer):
                speaker = self._identify_speaker(result)
                await self.analysis_queue.put({
                    "text": self.sentence_buffer.strip(),
                    "speaker": speaker,
                    "timestamp": result.start,
                    "confidence": transcript.confidence
                })
                self.sentence_buffer = ""

        # 중간 결과도 WebSocket으로 전송 (타이핑 효과)
        await self._broadcast_interim(transcript.text, result.is_final)

    async def _on_utterance_end(self, client, result, **kwargs):
        """발화 종료 감지 시 버퍼의 남은 텍스트를 분석 큐에 추가"""
        if self.sentence_buffer.strip():
            await self.analysis_queue.put({
                "text": self.sentence_buffer.strip(),
                "speaker": "unknown",
                "timestamp": None,
                "confidence": 0.0
            })
            self.sentence_buffer = ""
```

### 4.4 Claude 시장 영향 분석

```python
# stoa-ml/services/fomc/analyzer.py

class FOMCAnalyzer:
    """FOMC 발언에 대한 시장 영향 분석

    각 발언을 hawkish/dovish 스펙트럼에서 평가하고,
    자산 클래스별 예상 영향을 분석한다.
    """

    FOMC_ANALYSIS_PROMPT = """당신은 연방준비제도(Fed) 통화정책 분석 전문가입니다.
다음 FOMC/Fed 발언을 분석하여 시장 영향을 평가하세요.

분석 기준:
1. Hawkish/Dovish 스코어: -1.0(매우 dovish) ~ +1.0(매우 hawkish)
2. 금리 방향 시사: 인상/동결/인하
3. 핵심 키워드 및 문구 추출
4. 자산 클래스별 영향: 주식, 채권, 원자재, 외환

컨텍스트:
- 현재 기준금리: {current_rate}%
- 시장 예상 (Fed Funds Futures): {market_expectation}
- 최근 CPI: {recent_cpi}%
- 최근 실업률: {recent_unemployment}%

반드시 JSON 형식으로 응답하세요. 3문장 이내로 간결하게."""

    async def analyze_statement(
        self,
        text: str,
        speaker: str,
        context: FOMCContext
    ) -> FOMCAnalysis:
        """개별 발언 분석

        발언 텍스트를 받아 hawkish/dovish 평가와
        자산별 영향을 산출한다.
        """
        response = await self.client.messages.create(
            model="claude-sonnet-4-5-20250514",
            max_tokens=512,
            system=self.FOMC_ANALYSIS_PROMPT.format(
                current_rate=context.current_rate,
                market_expectation=context.market_expectation,
                recent_cpi=context.recent_cpi,
                recent_unemployment=context.recent_unemployment
            ),
            messages=[{
                "role": "user",
                "content": f"화자: {speaker}\n발언: {text}"
            }]
        )

        return self._parse_analysis(response.content[0].text)
```

### 4.5 실시간 대시보드 데이터 구조

```json
{
  "session_id": "fomc-2026-01-29",
  "event_type": "fomc_press_conference",
  "timestamp": "2026-01-29T14:30:00Z",
  "timeline": [
    {
      "time": "14:30:05",
      "speaker": "Jerome Powell",
      "transcript": "Good afternoon. The Federal Open Market Committee decided to maintain the target range...",
      "analysis": {
        "hawkish_score": 0.1,
        "market_impact": "neutral",
        "summary": "기준금리 동결 확인. 예상과 일치하여 시장 영향 미미.",
        "key_phrases": ["maintain the target range"],
        "asset_impacts": [
          {"asset": "equities", "direction": "neutral", "reasoning": "예상대로 동결"},
          {"asset": "bonds", "direction": "neutral", "reasoning": "금리 경로 변화 없음"},
          {"asset": "usd", "direction": "neutral", "reasoning": "서프라이즈 없음"}
        ]
      }
    },
    {
      "time": "14:32:15",
      "speaker": "Jerome Powell",
      "transcript": "Inflation has shown further progress toward our 2 percent objective...",
      "analysis": {
        "hawkish_score": -0.3,
        "market_impact": "dovish",
        "summary": "인플레이션 진전을 인정. 향후 금리 인하 가능성을 시사하는 dovish한 발언.",
        "key_phrases": ["further progress", "2 percent objective"],
        "asset_impacts": [
          {"asset": "equities", "direction": "positive", "reasoning": "금리 인하 기대감 상승"},
          {"asset": "bonds", "direction": "positive", "reasoning": "금리 하락 기대로 채권가 상승"},
          {"asset": "usd", "direction": "negative", "reasoning": "달러 약세 압력"}
        ]
      }
    }
  ],
  "running_hawkish_score": -0.15,
  "overall_assessment": "전반적으로 dovish 톤. 인플레이션 진전 인정하며 금리 인하 가능성 열어둠."
}
```

---

## 5. 파이프라인 3 — 이상 탐지

### 5.1 개요

시장 데이터에서 비정상적인 패턴을 실시간으로 감지하여 사용자에게 경고한다. 이상 탐지는 급격한 가격 변동, 비정상적 거래량, 이상 옵션 활동, 다크풀 대량 거래 등을 포괄한다.

**SLA:**
- 탐지 레이턴시: < 30초 (데이터 수신 → 알림)
- 오탐률(False Positive): < 15%
- 미탐률(False Negative): < 5% (고위험 이벤트 기준)

### 5.2 이상 탐지 카테고리

```
┌─────────────────────────────────────────────────────────────┐
│                      이상 탐지 엔진                          │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ 가격 이상   │  │ 거래량 이상 │  │ 옵션 플로우 이상    │ │
│  │             │  │             │  │                     │ │
│  │ - 급등/급락 │  │ - 비정상    │  │ - 대규모 콜/풋     │ │
│  │ - 갭 발생   │  │   거래량    │  │ - 스윕 주문        │ │
│  │ - 지지/저항 │  │ - VWAP 이탈 │  │ - 내재변동성 급변  │ │
│  │   돌파      │  │ - 비정상    │  │ - 비정상 스큐      │ │
│  │             │  │   시간대    │  │                     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│                                                             │
│  ┌─────────────────────────┐  ┌───────────────────────────┐ │
│  │ 다크풀 플로우 이상      │  │ 복합 이상                 │ │
│  │                         │  │                           │ │
│  │ - 대규모 블록 거래      │  │ - 가격 + 거래량 동시 이상 │ │
│  │ - 비정상 다크풀 비율    │  │ - 옵션 + 다크풀 복합 신호 │ │
│  │ - 기관 매집/분산 패턴   │  │ - 섹터 전반 이상          │ │
│  └─────────────────────────┘  └───────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 탐지 알고리즘

```python
# stoa-ml/services/anomaly/detectors.py

import numpy as np
from scipy import stats
from dataclasses import dataclass
from enum import Enum

class AnomalyType(Enum):
    PRICE_SPIKE = "price_spike"
    VOLUME_SURGE = "volume_surge"
    OPTIONS_UNUSUAL = "options_unusual"
    DARKPOOL_LARGE = "darkpool_large"
    COMPOSITE = "composite"

@dataclass
class AnomalyAlert:
    symbol: str
    anomaly_type: AnomalyType
    severity: str          # "low", "medium", "high", "critical"
    score: float           # 0.0 ~ 1.0
    description: str
    details: dict
    detected_at: datetime

class VolumeAnomalyDetector:
    """비정상 거래량 탐지기

    Z-score 기반으로 현재 거래량이 최근 N일 평균 대비
    얼마나 벗어나 있는지 계산한다.
    """

    def __init__(self, lookback_days: int = 20, z_threshold: float = 2.5):
        self.lookback_days = lookback_days
        self.z_threshold = z_threshold

    async def detect(self, symbol: str, current_volume: int) -> Optional[AnomalyAlert]:
        """현재 거래량의 이상 여부를 판단

        1. 최근 N일간 같은 시간대의 평균 거래량 조회
        2. Z-score 계산
        3. 임계값 초과 시 알림 생성
        """
        # QuestDB에서 최근 거래량 이력 조회
        historical = await self.questdb.query(f"""
            SELECT volume
            FROM market_data
            WHERE symbol = '{symbol}'
              AND timestamp > dateadd('d', -{self.lookback_days}, now())
            ORDER BY timestamp
        """)

        if len(historical) < 5:
            return None

        volumes = np.array([row['volume'] for row in historical])
        mean_vol = np.mean(volumes)
        std_vol = np.std(volumes)

        if std_vol == 0:
            return None

        z_score = (current_volume - mean_vol) / std_vol

        if z_score > self.z_threshold:
            severity = self._calculate_severity(z_score)
            return AnomalyAlert(
                symbol=symbol,
                anomaly_type=AnomalyType.VOLUME_SURGE,
                severity=severity,
                score=min(1.0, z_score / 10.0),
                description=f"{symbol} 거래량이 평균 대비 {z_score:.1f} 표준편차 상승",
                details={
                    "current_volume": current_volume,
                    "average_volume": int(mean_vol),
                    "z_score": round(z_score, 2),
                    "volume_ratio": round(current_volume / mean_vol, 1)
                },
                detected_at=datetime.utcnow()
            )

        return None

    def _calculate_severity(self, z_score: float) -> str:
        if z_score > 5.0:
            return "critical"
        elif z_score > 4.0:
            return "high"
        elif z_score > 3.0:
            return "medium"
        else:
            return "low"


class OptionsFlowDetector:
    """이상 옵션 활동 탐지기

    대규모 옵션 거래, 비정상적 풋/콜 비율,
    스윕 주문 등을 탐지한다.
    """

    async def detect(self, symbol: str, flow_data: OptionsFlow) -> Optional[AnomalyAlert]:
        """옵션 플로우 이상 탐지

        기준:
        1. 프리미엄 $1M 이상 단일 거래
        2. 콜/풋 비율이 20일 평균 대비 2 표준편차 이상
        3. 스윕(Sweep) 주문 다수 동시 발생
        4. 만기까지 7일 이내 대규모 OTM 옵션 매수
        """
        alerts = []

        # 대규모 프리미엄 거래 탐지
        if flow_data.premium > 1_000_000:
            alerts.append(self._large_premium_alert(symbol, flow_data))

        # 비정상 풋/콜 비율 탐지
        pc_ratio_alert = await self._detect_pcr_anomaly(symbol, flow_data)
        if pc_ratio_alert:
            alerts.append(pc_ratio_alert)

        # 스윕 주문 집중 탐지
        sweep_alert = await self._detect_sweep_cluster(symbol, flow_data)
        if sweep_alert:
            alerts.append(sweep_alert)

        # 가장 심각한 알림 반환
        if alerts:
            return max(alerts, key=lambda a: a.score)

        return None


class DarkPoolDetector:
    """다크풀 거래 이상 탐지기

    대규모 블록 거래, 비정상적 다크풀 비율,
    기관 매집/분산 패턴을 탐지한다.
    """

    async def detect(self, symbol: str, darkpool_data: DarkPoolTrade) -> Optional[AnomalyAlert]:
        """다크풀 이상 탐지

        기준:
        1. 단일 블록 거래가 일평균 거래량의 5% 이상
        2. 다크풀 거래 비율이 20일 평균 대비 50% 이상 증가
        3. 연속 3건 이상 같은 방향(매수/매도) 대형 블록
        """
        # 대규모 블록 거래
        avg_daily_volume = await self._get_avg_daily_volume(symbol)
        if darkpool_data.size > avg_daily_volume * 0.05:
            return AnomalyAlert(
                symbol=symbol,
                anomaly_type=AnomalyType.DARKPOOL_LARGE,
                severity="high",
                score=min(1.0, darkpool_data.size / (avg_daily_volume * 0.1)),
                description=f"{symbol} 대규모 다크풀 블록: {darkpool_data.size:,}주 ({darkpool_data.price:.2f}달러)",
                details={
                    "size": darkpool_data.size,
                    "price": darkpool_data.price,
                    "notional": darkpool_data.size * darkpool_data.price,
                    "pct_of_adv": round(darkpool_data.size / avg_daily_volume * 100, 1),
                    "venue": darkpool_data.venue
                },
                detected_at=datetime.utcnow()
            )

        return None
```

### 5.4 복합 이상 탐지

여러 신호가 동시에 발생할 때 더 높은 확신도로 알림을 생성한다.

```python
class CompositeAnomalyDetector:
    """복합 이상 탐지기

    개별 탐지기의 결과를 종합하여 복합 알림을 생성한다.
    여러 이상 신호가 동시에 감지되면 더 높은 심각도를 부여한다.
    """

    COMPOSITE_RULES = [
        {
            "name": "institutional_accumulation",
            "description": "기관 매집 의심",
            "required_signals": ["volume_surge", "darkpool_large"],
            "optional_signals": ["options_unusual"],
            "min_required": 2,
            "severity_boost": 1  # 심각도 한 단계 상승
        },
        {
            "name": "earnings_leak",
            "description": "실적 유출 의심",
            "required_signals": ["volume_surge", "options_unusual", "price_spike"],
            "optional_signals": ["darkpool_large"],
            "min_required": 3,
            "severity_boost": 2
        },
        {
            "name": "sector_rotation",
            "description": "섹터 로테이션 감지",
            "required_signals": ["volume_surge"],  # 같은 섹터 3종목 이상
            "min_symbols_in_sector": 3,
            "severity_boost": 1
        }
    ]

    async def evaluate(self, symbol: str, individual_alerts: list[AnomalyAlert]) -> Optional[AnomalyAlert]:
        """개별 알림들을 종합하여 복합 알림 생성"""
        signal_types = {a.anomaly_type.value for a in individual_alerts}

        for rule in self.COMPOSITE_RULES:
            matched = signal_types.intersection(set(rule["required_signals"]))
            if len(matched) >= rule["min_required"]:
                return AnomalyAlert(
                    symbol=symbol,
                    anomaly_type=AnomalyType.COMPOSITE,
                    severity=self._boost_severity(
                        max(a.severity for a in individual_alerts),
                        rule["severity_boost"]
                    ),
                    score=max(a.score for a in individual_alerts),
                    description=f"{symbol}: {rule['description']} ({', '.join(matched)})",
                    details={
                        "rule": rule["name"],
                        "triggered_signals": list(matched),
                        "individual_alerts": [a.to_dict() for a in individual_alerts]
                    },
                    detected_at=datetime.utcnow()
                )

        return None
```

---

## 6. 파이프라인 4 — 크로스 에셋 상관관계 엔진

### 6.1 개요

주식, 채권, 원자재, 외환, 암호화폐 등 다양한 자산 간의 상관관계를 실시간으로 계산하고, 시장 레짐(regime) 변화를 감지한다. 투자자가 포트폴리오 분산 효과를 파악하고, 시장 환경 변화에 선제적으로 대응할 수 있도록 돕는다.

### 6.2 상관관계 계산

```python
# stoa-ml/services/correlation/engine.py

import numpy as np
import pandas as pd
from scipy.stats import pearsonr, spearmanr

class CorrelationEngine:
    """크로스 에셋 상관관계 엔진

    롤링 상관관계를 계산하고 레짐 변화를 감지한다.
    """

    ASSET_UNIVERSE = {
        "equities": ["SPY", "QQQ", "IWM", "DIA", "VGK", "EEM"],
        "bonds": ["TLT", "IEF", "SHY", "HYG", "LQD", "TIP"],
        "commodities": ["GLD", "SLV", "USO", "UNG", "DBA", "DBC"],
        "fx": ["UUP", "FXE", "FXY", "FXB", "FXA"],
        "crypto": ["BTC-USD", "ETH-USD"],
        "volatility": ["VIX", "VVIX"]
    }

    ROLLING_WINDOWS = [5, 21, 63, 126, 252]  # 1주, 1개월, 3개월, 6개월, 1년 (영업일 기준)

    async def compute_correlation_matrix(
        self,
        assets: list[str],
        window: int = 21,
        method: str = "pearson"
    ) -> CorrelationMatrix:
        """롤링 상관관계 매트릭스 계산

        Parameters:
            assets: 자산 심볼 목록
            window: 롤링 윈도우 (영업일)
            method: 상관관계 계산 방법 ("pearson" 또는 "spearman")

        Returns:
            CorrelationMatrix: 상관관계 매트릭스, 변화율, 레짐 정보
        """
        # QuestDB에서 일봉 수익률 데이터 조회
        returns_data = await self._fetch_returns(assets, window * 2)

        # pandas DataFrame으로 변환
        df = pd.DataFrame(returns_data).pivot(
            index='date', columns='symbol', values='daily_return'
        )

        # 롤링 상관관계 계산
        current_corr = df.tail(window).corr(method=method)
        previous_corr = df.iloc[-(window*2):-window].corr(method=method)

        # 변화율 계산
        change = current_corr - previous_corr

        # 레짐 감지
        regime = await self._detect_regime(df, window)

        return CorrelationMatrix(
            assets=assets,
            window=window,
            matrix=current_corr.values.tolist(),
            change_matrix=change.values.tolist(),
            regime=regime,
            computed_at=datetime.utcnow()
        )

    async def _detect_regime(self, returns_df: pd.DataFrame, window: int) -> MarketRegime:
        """시장 레짐 감지

        상관관계 패턴의 변화를 분석하여 현재 시장이
        어떤 레짐에 있는지 판별한다.

        레짐 유형:
        - risk_on: 위험 자산 선호 (주식 상승, 채권 하락, VIX 낮음)
        - risk_off: 안전 자산 선호 (주식 하락, 채권 상승, VIX 높음)
        - correlation_breakdown: 상관관계 붕괴 (비정상 패턴)
        - high_correlation: 모든 자산 동조화 (위기 신호)
        """
        # 평균 상관관계 계산
        corr_matrix = returns_df.tail(window).corr()
        avg_corr = self._avg_off_diagonal(corr_matrix)

        # 주식-채권 상관관계
        equity_bond_corr = returns_df[['SPY', 'TLT']].tail(window).corr().iloc[0, 1]

        # VIX 수준
        vix_level = await self._get_current_vix()

        # 레짐 판별 로직
        if avg_corr > 0.7:
            regime_type = "high_correlation"
            description = "자산 간 상관관계가 비정상적으로 높음. 시장 스트레스 가능성."
        elif equity_bond_corr > 0.3 and vix_level > 25:
            regime_type = "risk_off"
            description = "안전자산 선호 국면. 주식-채권 동반 하락 또는 강한 안전자산 랠리."
        elif equity_bond_corr < -0.3 and vix_level < 20:
            regime_type = "risk_on"
            description = "위험자산 선호 국면. 정상적 자산 배분 환경."
        else:
            regime_type = "transitional"
            description = "레짐 전환 중. 불확실성 높음."

        return MarketRegime(
            regime_type=regime_type,
            description=description,
            avg_correlation=round(avg_corr, 3),
            equity_bond_correlation=round(equity_bond_corr, 3),
            vix_level=vix_level,
            confidence=self._regime_confidence(avg_corr, equity_bond_corr, vix_level)
        )
```

### 6.3 레짐 감지 상태 머신

```
                    ┌──────────────┐
                    │   Risk On    │
                    │ (위험 선호)   │
                    └──────┬───────┘
                           │
        VIX 상승,          │          VIX 하락,
        상관관계 상승       │          상관관계 정상화
                           │
                    ┌──────▼───────┐
                    │ Transitional │
                    │  (전환 중)    │
                    └──────┬───────┘
                           │
        상관관계 극대화,    │          정상화
        VIX 급등           │
                           │
                    ┌──────▼───────┐
                    │  Risk Off    │
                    │ (안전 선호)   │
                    └──────┬───────┘
                           │
        모든 자산 동조화    │
                           │
                    ┌──────▼───────┐
                    │   Crisis     │
                    │ (위기 국면)   │
                    └──────────────┘
```

---

## 7. 파이프라인 5 — 어닝 영향 예측

### 7.1 개요

기업 실적 발표 전에 역사적 데이터, 옵션 내재 변동성, 시장 컨센서스 등을 종합하여 실적 발표 후 주가 변동 방향과 크기를 예측한다.

### 7.2 데이터 소스

| 데이터 | 출처 | 활용 |
|--------|------|------|
| 과거 실적 이력 | Polygon.io | 서프라이즈 패턴 분석 |
| 옵션 내재 변동성 | CBOE, Polygon | 예상 변동 폭 산출 |
| 애널리스트 예상 | 외부 API | 컨센서스 대비 변동 예측 |
| 관련 기업 실적 | 자체 DB | 동종 업계 패턴 |
| 뉴스 감성 | 파이프라인 1 | 시장 기대치 반영 |
| 거래량/다크풀 | 파이프라인 3 | 사전 매집 신호 |

### 7.3 예측 모델

```python
# stoa-ml/services/earnings/predictor.py

import numpy as np
from sklearn.ensemble import GradientBoostingClassifier
from dataclasses import dataclass

@dataclass
class EarningsPrediction:
    symbol: str
    report_date: str
    predicted_direction: str       # "beat", "miss", "inline"
    direction_confidence: float    # 0.0 ~ 1.0
    expected_move_pct: float       # 옵션 내재 예상 변동(%)
    predicted_move_pct: float      # AI 예측 변동(%)
    historical_pattern: dict       # 과거 패턴 요약
    risk_factors: list[str]
    ai_summary: str

class EarningsPredictor:
    """어닝 영향 예측 모델

    역사적 실적 패턴, 옵션 데이터, 뉴스 감성 등을
    종합하여 실적 발표 후 주가 영향을 예측한다.
    """

    def __init__(self, config: EarningsConfig):
        self.model = self._load_model()  # 사전 학습된 GBM 모델
        self.claude_client = anthropic.Anthropic(api_key=config.anthropic_api_key)

    async def predict(self, symbol: str, report_date: str) -> EarningsPrediction:
        """어닝 영향 예측

        1. 피처 수집 (과거 실적, 옵션, 뉴스 등)
        2. ML 모델 추론 (방향 예측)
        3. 옵션 내재 변동 폭 계산
        4. Claude로 종합 분석 생성
        """
        # 1단계: 피처 수집
        features = await self._collect_features(symbol, report_date)

        # 2단계: ML 모델 추론
        direction_probs = self.model.predict_proba([features.to_vector()])[0]
        direction_idx = np.argmax(direction_probs)
        directions = ["miss", "inline", "beat"]
        predicted_direction = directions[direction_idx]
        direction_confidence = float(direction_probs[direction_idx])

        # 3단계: 옵션 내재 예상 변동 폭
        expected_move = await self._calculate_implied_move(symbol, report_date)

        # 4단계: AI 예측 변동 폭
        predicted_move = self._predict_move_size(features, predicted_direction)

        # 5단계: Claude 종합 분석
        ai_summary = await self._generate_summary(
            symbol, features, predicted_direction, direction_confidence,
            expected_move, predicted_move
        )

        return EarningsPrediction(
            symbol=symbol,
            report_date=report_date,
            predicted_direction=predicted_direction,
            direction_confidence=direction_confidence,
            expected_move_pct=expected_move,
            predicted_move_pct=predicted_move,
            historical_pattern=features.historical_summary,
            risk_factors=self._identify_risks(features),
            ai_summary=ai_summary
        )

    async def _calculate_implied_move(self, symbol: str, report_date: str) -> float:
        """옵션 스트래들 가격에서 내재 예상 변동 폭을 계산

        어닝 발표일에 가장 가까운 만기의 ATM 스트래들 가격을
        현재 주가로 나누어 예상 변동 퍼센트를 산출한다.
        """
        # ATM 스트래들 가격 조회
        straddle_price = await self._get_atm_straddle(symbol, report_date)
        current_price = await self._get_current_price(symbol)

        implied_move = (straddle_price / current_price) * 100 * 0.85
        # 0.85 계수: 스트래들은 양방향이므로 실제 예상 변동은 약간 할인

        return round(implied_move, 2)

    async def _collect_features(self, symbol: str, report_date: str) -> EarningsFeatures:
        """예측에 필요한 모든 피처를 수집

        피처 목록:
        - 최근 4분기 서프라이즈 이력 (EPS, Revenue)
        - 어닝 당일 과거 주가 변동 이력
        - 현재 옵션 내재 변동성 vs 실현 변동성
        - 발표 전 5일간 누적 수익률
        - 발표 전 5일간 거래량 변화율
        - 뉴스 감성 점수 (최근 7일 평균)
        - 동종 업계 최근 실적 결과
        - 매크로 지표 (VIX, 금리, 달러)
        """
        results = await asyncio.gather(
            self._get_earnings_history(symbol),
            self._get_price_reaction_history(symbol),
            self._get_volatility_metrics(symbol),
            self._get_pre_earnings_momentum(symbol),
            self._get_news_sentiment_avg(symbol, days=7),
            self._get_peer_earnings_results(symbol),
            self._get_macro_indicators()
        )

        return EarningsFeatures(
            earnings_history=results[0],
            price_reactions=results[1],
            volatility_metrics=results[2],
            pre_earnings_momentum=results[3],
            news_sentiment=results[4],
            peer_results=results[5],
            macro=results[6]
        )
```

### 7.4 어닝 예측 결과 예시

```json
{
  "symbol": "AAPL",
  "report_date": "2026-01-30",
  "predicted_direction": "beat",
  "direction_confidence": 0.72,
  "expected_move_pct": 4.2,
  "predicted_move_pct": 3.5,
  "historical_pattern": {
    "last_4_quarters": ["beat", "beat", "inline", "beat"],
    "avg_surprise_pct": 5.3,
    "avg_post_earnings_move": 3.8,
    "beat_rate_8q": 0.875
  },
  "risk_factors": [
    "중국 시장 매출 불확실성",
    "서비스 부문 성장 둔화 가능성",
    "높은 사전 기대치 (컨센서스 이미 상향)"
  ],
  "ai_summary": "Apple은 최근 8분기 중 7분기 실적을 상회했으며, iPhone 16 시리즈의 강한 수요가 이번 분기 실적을 견인할 것으로 예상됩니다. 옵션 시장은 ±4.2%의 변동을 내재하고 있으나, AI 모델은 beat 시 +3.5% 상승을 예측합니다. 다만, 이미 높아진 시장 기대치와 중국 시장 불확실성이 리스크 요인입니다."
}
```

---

## 8. 파이프라인 6 — AI 일일 다이제스트

### 8.1 개요

사용자의 워치리스트와 포트폴리오를 기반으로 개인화된 일일 시장 분석을 생성한다. 장전 브리핑(Pre-market)과 장마감 요약(After-hours)을 제공한다.

### 8.2 다이제스트 유형

| 다이제스트 | 생성 시점 | 내용 |
|-----------|----------|------|
| 장전 브리핑 | 매일 08:00 ET | 야간 이벤트, 선물 동향, 오늘의 핵심 이슈, 실적 발표 일정 |
| 장마감 요약 | 매일 16:30 ET | 당일 시장 리캡, 워치리스트 종목 성과, AI 인사이트, 주요 뉴스 |
| 주간 리포트 | 매주 금요일 17:00 ET | 주간 시장 요약, 포트폴리오 성과, 다음 주 전망 |

### 8.3 다이제스트 생성 파이프라인

```
┌──────────────────────────────────────────────────────────────┐
│              AI 일일 다이제스트 생성 파이프라인                │
│                                                              │
│  1단계: 데이터 수집                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │사용자     │ │시장 데이터│ │뉴스 감성 │ │이상 탐지     │   │
│  │워치리스트 │ │(QuestDB) │ │(Pipeline1│ │(Pipeline 3)  │   │
│  │& 포트폴리│ │          │ │  결과)   │ │  결과)       │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘   │
│       │            │            │               │            │
│       └────────────┴────────────┴───────────────┘            │
│                           │                                  │
│  2단계: 컨텍스트 구성      │                                  │
│  ┌────────────────────────▼──────────────────────────────┐  │
│  │  사용자별 관심 종목 필터링 + 매크로 데이터 결합         │  │
│  │  - 워치리스트 종목 성과                                 │  │
│  │  - 포트폴리오 영향도                                    │  │
│  │  - 섹터별 주요 이벤트                                   │  │
│  │  - 매크로 환경 (금리, VIX, 원자재)                      │  │
│  └────────────────────────┬──────────────────────────────┘  │
│                           │                                  │
│  3단계: Claude 생성        │                                  │
│  ┌────────────────────────▼──────────────────────────────┐  │
│  │  Claude 4.5 Sonnet → 개인화된 다이제스트 생성           │  │
│  │  - 핵심 요약 (3-5문장)                                  │  │
│  │  - 종목별 인사이트                                      │  │
│  │  - 주목할 이벤트/리스크                                 │  │
│  │  - 실행 가능한 제안 (알림 설정, 워치 추가 등)           │  │
│  └────────────────────────┬──────────────────────────────┘  │
│                           │                                  │
│  4단계: 전달               │                                  │
│  ┌────────────────────────▼──────────────────────────────┐  │
│  │  푸시 알림 + 인앱 표시 + (선택) 이메일                  │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 8.4 개인화 프롬프트

```python
# stoa-ml/services/digest/generator.py

class DigestGenerator:
    """AI 일일 다이제스트 생성기"""

    PRE_MARKET_PROMPT = """당신은 개인 투자 어시스턴트입니다.
사용자의 관심 종목과 포트폴리오를 기반으로 장전 브리핑을 작성하세요.

작성 원칙:
1. 사용자가 관심을 가질 만한 정보만 포함 (워치리스트/포트폴리오 기반)
2. 실행 가능한 인사이트 제공 (단순 사실 나열 금지)
3. 리스크와 기회를 균형 있게 제시
4. 간결하되 핵심을 놓치지 않을 것
5. 투자 조언이 아님을 명시

톤: 전문적이면서 친근한 한국어. 불필요한 기술 용어 최소화."""

    AFTER_HOURS_PROMPT = """당신은 개인 투자 어시스턴트입니다.
오늘 하루 시장을 요약하고, 사용자의 종목 관점에서 분석하세요.

포함 항목:
1. 오늘의 시장 한 줄 요약
2. 사용자 워치리스트 종목 성과 및 핵심 이슈
3. 포트폴리오 일일 손익 요약 (해당되는 경우)
4. 장후 발표된 실적 결과 (해당되는 경우)
5. 내일 주목할 이벤트
6. AI가 감지한 이상 신호 (해당되는 경우)

톤: 하루를 마무리하는 간결한 리뷰. 핵심만 빠르게."""

    async def generate_pre_market(self, user_id: str) -> Digest:
        """장전 브리핑 생성"""
        # 사용자 프로필 및 관심사 조회
        user = await self.db.get_user_profile(user_id)
        watchlist = await self.db.get_watchlist(user_id)
        portfolio = await self.db.get_portfolio(user_id)

        # 관련 데이터 수집
        context = await self._build_pre_market_context(watchlist, portfolio)

        # Claude 다이제스트 생성
        response = await self.claude.messages.create(
            model="claude-sonnet-4-5-20250514",
            max_tokens=2048,
            system=self.PRE_MARKET_PROMPT,
            messages=[{
                "role": "user",
                "content": self._format_pre_market_input(user, context)
            }]
        )

        digest = Digest(
            user_id=user_id,
            type="pre_market",
            content=response.content[0].text,
            tickers=[t.symbol for t in watchlist],
            generated_at=datetime.utcnow()
        )

        # 저장 및 전달
        await self.db.save_digest(digest)
        await self.notification_service.send(user_id, digest)

        return digest

    async def _build_pre_market_context(
        self,
        watchlist: list[WatchlistItem],
        portfolio: Optional[Portfolio]
    ) -> PreMarketContext:
        """장전 브리핑에 필요한 컨텍스트 데이터 수집

        1. 야간 선물 변동 (S&P 500, Nasdaq, Dow)
        2. 아시아/유럽 시장 동향
        3. 워치리스트 종목 프리마켓 동향
        4. 오늘 예정된 실적 발표
        5. 오늘 예정된 경제 지표 발표
        6. 어젯밤 주요 뉴스 (감성 분석 포함)
        7. 이상 탐지 알림 (미확인)
        """
        futures, asia_europe, pre_market, earnings, econ_calendar, overnight_news, anomalies = \
            await asyncio.gather(
                self._get_futures_data(),
                self._get_global_markets(),
                self._get_pre_market_movers(watchlist),
                self._get_today_earnings(watchlist),
                self._get_economic_calendar(),
                self._get_overnight_news(watchlist),
                self._get_pending_anomalies(watchlist)
            )

        return PreMarketContext(
            futures=futures,
            global_markets=asia_europe,
            watchlist_pre_market=pre_market,
            earnings_today=earnings,
            economic_calendar=econ_calendar,
            overnight_news=overnight_news,
            anomalies=anomalies
        )
```

### 8.5 다이제스트 예시 (장전 브리핑)

```markdown
## 장전 브리핑 — 2026년 2월 17일 (화)

### 시장 한 줄 요약
선물 시장은 소폭 상승 출발 예상. Nvidia 실적 기대감이 기술주를 견인하는 가운데,
금일 PPI 발표에 시장 주목.

### 워치리스트 종목 현황

**NVDA** +2.3% (프리마켓)
> 내일 장후 실적 발표 예정. 옵션 시장은 ±8.5% 변동을 내재.
> AI 모델 예측: Beat 확률 74%. 데이터센터 매출 성장이 핵심.

**AAPL** +0.5% (프리마켓)
> 특이사항 없음. Apple Intelligence 관련 긍정 뉴스 감성(7.2/10).

**TSLA** -1.2% (프리마켓)
> 유럽 판매 데이터 부진. 뉴스 감성 부정적(3.8/10).
> ⚠️ 어제 대규모 풋 옵션 스윕 감지 (이상 탐지 알림)

### 오늘의 일정
- 08:30 ET: PPI (생산자물가지수) 발표
- 10:00 ET: 주택착공건수
- 실적 발표: 장전 HD, WMT | 장후 PANW

### AI 인사이트
PPI가 예상(0.3%)을 상회할 경우, 금리 인하 기대 후퇴로 기술주 약세 가능.
NVDA 실적 발표 전 변동성 확대에 주의하세요.

---
*이 분석은 AI가 생성한 것으로, 투자 조언이 아닙니다.*
```

---

## 9. 파이프라인 7 — 피처 엔지니어링

### 9.1 개요

모든 AI/ML 모델이 공통으로 사용하는 피처(feature)를 계산하고 관리하는 파이프라인이다. 기술적 지표 계산, 시장 레짐 분류, 섹터 로테이션 분석 등을 포괄한다.

### 9.2 기술적 지표 계산

```python
# stoa-ml/services/features/technical.py

import pandas as pd
import numpy as np
from ta import trend, momentum, volatility, volume

class TechnicalIndicatorEngine:
    """기술적 지표 계산 엔진

    주가 및 거래량 데이터를 기반으로 다양한 기술적 지표를 계산한다.
    결과는 QuestDB에 저장되어 실시간 조회 및 ML 모델 학습에 활용된다.
    """

    INDICATOR_CONFIG = {
        # 추세 지표
        "sma_20": {"category": "trend", "params": {"window": 20}},
        "sma_50": {"category": "trend", "params": {"window": 50}},
        "sma_200": {"category": "trend", "params": {"window": 200}},
        "ema_12": {"category": "trend", "params": {"window": 12}},
        "ema_26": {"category": "trend", "params": {"window": 26}},
        "macd": {"category": "trend", "params": {"fast": 12, "slow": 26, "signal": 9}},
        "adx": {"category": "trend", "params": {"window": 14}},

        # 모멘텀 지표
        "rsi_14": {"category": "momentum", "params": {"window": 14}},
        "stoch_k": {"category": "momentum", "params": {"window": 14, "smooth": 3}},
        "stoch_d": {"category": "momentum", "params": {"window": 14, "smooth": 3}},
        "williams_r": {"category": "momentum", "params": {"window": 14}},
        "cci": {"category": "momentum", "params": {"window": 20}},

        # 변동성 지표
        "bb_upper": {"category": "volatility", "params": {"window": 20, "std": 2}},
        "bb_lower": {"category": "volatility", "params": {"window": 20, "std": 2}},
        "bb_width": {"category": "volatility", "params": {"window": 20, "std": 2}},
        "atr_14": {"category": "volatility", "params": {"window": 14}},
        "historical_vol_20": {"category": "volatility", "params": {"window": 20}},

        # 거래량 지표
        "obv": {"category": "volume", "params": {}},
        "vwap": {"category": "volume", "params": {}},
        "ad_line": {"category": "volume", "params": {}},
        "mfi": {"category": "volume", "params": {"window": 14}},
    }

    async def compute_all(self, symbol: str) -> dict:
        """모든 기술적 지표를 한 번에 계산

        QuestDB에서 원본 OHLCV 데이터를 조회한 후
        모든 지표를 계산하여 반환한다.
        """
        # 최근 300일 데이터 조회 (200일 이동평균에 필요)
        ohlcv = await self.questdb.query(f"""
            SELECT timestamp, open, high, low, close, volume
            FROM market_data
            WHERE symbol = '{symbol}'
            ORDER BY timestamp DESC
            LIMIT 300
        """)

        df = pd.DataFrame(ohlcv).sort_values('timestamp')

        indicators = {}

        # 추세 지표
        indicators['sma_20'] = trend.sma_indicator(df['close'], window=20).iloc[-1]
        indicators['sma_50'] = trend.sma_indicator(df['close'], window=50).iloc[-1]
        indicators['sma_200'] = trend.sma_indicator(df['close'], window=200).iloc[-1]
        indicators['ema_12'] = trend.ema_indicator(df['close'], window=12).iloc[-1]
        indicators['ema_26'] = trend.ema_indicator(df['close'], window=26).iloc[-1]

        macd_obj = trend.MACD(df['close'], window_fast=12, window_slow=26, window_sign=9)
        indicators['macd'] = macd_obj.macd().iloc[-1]
        indicators['macd_signal'] = macd_obj.macd_signal().iloc[-1]
        indicators['macd_histogram'] = macd_obj.macd_diff().iloc[-1]

        adx_obj = trend.ADXIndicator(df['high'], df['low'], df['close'], window=14)
        indicators['adx'] = adx_obj.adx().iloc[-1]

        # 모멘텀 지표
        indicators['rsi_14'] = momentum.rsi(df['close'], window=14).iloc[-1]

        stoch = momentum.StochasticOscillator(df['high'], df['low'], df['close'])
        indicators['stoch_k'] = stoch.stoch().iloc[-1]
        indicators['stoch_d'] = stoch.stoch_signal().iloc[-1]

        indicators['williams_r'] = momentum.williams_r(df['high'], df['low'], df['close']).iloc[-1]
        indicators['cci'] = trend.cci(df['high'], df['low'], df['close']).iloc[-1]

        # 변동성 지표
        bb = volatility.BollingerBands(df['close'], window=20, window_dev=2)
        indicators['bb_upper'] = bb.bollinger_hband().iloc[-1]
        indicators['bb_lower'] = bb.bollinger_lband().iloc[-1]
        indicators['bb_width'] = bb.bollinger_wband().iloc[-1]

        atr = volatility.AverageTrueRange(df['high'], df['low'], df['close'], window=14)
        indicators['atr_14'] = atr.average_true_range().iloc[-1]

        # 실현 변동성 (연율화)
        returns = df['close'].pct_change().dropna()
        indicators['hist_vol_20'] = returns.tail(20).std() * np.sqrt(252) * 100

        # 거래량 지표
        indicators['obv'] = volume.on_balance_volume(df['close'], df['volume']).iloc[-1]
        indicators['mfi'] = volume.money_flow_index(
            df['high'], df['low'], df['close'], df['volume'], window=14
        ).iloc[-1]

        return indicators
```

### 9.3 시장 레짐 분류

```python
# stoa-ml/services/features/regime.py

class MarketRegimeClassifier:
    """시장 레짐 분류기

    현재 시장 환경을 다음 4가지 레짐 중 하나로 분류한다:
    1. Bull Quiet (강세 + 저변동성)
    2. Bull Volatile (강세 + 고변동성)
    3. Bear Quiet (약세 + 저변동성)
    4. Bear Volatile (약세 + 고변동성)
    """

    async def classify(self) -> RegimeClassification:
        """현재 시장 레짐 판별

        사용하는 지표:
        - SPY 200일 이동평균 대비 위치 (추세)
        - VIX 수준 (변동성)
        - 시장 폭(Market Breadth) - 200일 이평선 위 종목 비율
        - 하이일드 스프레드 (신용 리스크)
        """
        spy_data = await self._get_spy_data()
        vix = await self._get_vix()
        breadth = await self._get_market_breadth()
        hy_spread = await self._get_hy_spread()

        # 추세 판별
        spy_above_200ma = spy_data['close'] > spy_data['sma_200']
        breadth_healthy = breadth > 0.5  # 50% 이상 종목이 200일선 위

        is_bull = spy_above_200ma and breadth_healthy

        # 변동성 판별
        is_volatile = vix > 20 or hy_spread > 4.0

        # 레짐 결정
        if is_bull and not is_volatile:
            regime = "bull_quiet"
            description = "강세장, 저변동성. 추세 추종 전략 유리."
        elif is_bull and is_volatile:
            regime = "bull_volatile"
            description = "강세장이나 변동성 높음. 포지션 사이즈 축소 권장."
        elif not is_bull and not is_volatile:
            regime = "bear_quiet"
            description = "약세장, 저변동성. 완만한 하락 또는 횡보."
        else:
            regime = "bear_volatile"
            description = "약세장, 고변동성. 위기 국면 가능. 방어적 포지션 권장."

        return RegimeClassification(
            regime=regime,
            description=description,
            indicators={
                "spy_vs_200ma": round((spy_data['close'] / spy_data['sma_200'] - 1) * 100, 2),
                "vix": vix,
                "breadth": round(breadth * 100, 1),
                "hy_spread": hy_spread
            },
            confidence=self._calculate_confidence(spy_data, vix, breadth, hy_spread),
            classified_at=datetime.utcnow()
        )
```

### 9.4 섹터 로테이션 분석

```python
class SectorRotationAnalyzer:
    """섹터 로테이션 분석기

    11개 GICS 섹터의 상대 강도를 추적하고
    자금 흐름 패턴을 분석한다.
    """

    SECTORS = {
        "XLK": "기술",
        "XLF": "금융",
        "XLV": "헬스케어",
        "XLY": "임의소비재",
        "XLP": "필수소비재",
        "XLE": "에너지",
        "XLI": "산업재",
        "XLB": "소재",
        "XLRE": "부동산",
        "XLC": "커뮤니케이션",
        "XLU": "유틸리티"
    }

    async def analyze_rotation(self) -> SectorRotation:
        """섹터 로테이션 분석

        1. 각 섹터의 SPY 대비 상대 강도 (1주, 1개월, 3개월)
        2. 자금 유입/유출 추정 (거래량 가중)
        3. 로테이션 방향: 공격적 → 방어적 또는 그 반대
        """
        relative_strengths = {}

        for etf, sector_name in self.SECTORS.items():
            rs = await self._calculate_relative_strength(etf, "SPY")
            relative_strengths[sector_name] = {
                "symbol": etf,
                "rs_1w": rs["1w"],
                "rs_1m": rs["1m"],
                "rs_3m": rs["3m"],
                "momentum": "improving" if rs["1w"] > rs["1m"] else "deteriorating"
            }

        # 공격적/방어적 섹터 분류
        offensive = ["기술", "금융", "임의소비재", "산업재", "커뮤니케이션"]
        defensive = ["유틸리티", "필수소비재", "헬스케어", "부동산"]

        offensive_avg = np.mean([
            relative_strengths[s]["rs_1m"] for s in offensive
        ])
        defensive_avg = np.mean([
            relative_strengths[s]["rs_1m"] for s in defensive
        ])

        rotation_direction = "offensive" if offensive_avg > defensive_avg else "defensive"

        return SectorRotation(
            sectors=relative_strengths,
            rotation_direction=rotation_direction,
            offensive_vs_defensive=round(offensive_avg - defensive_avg, 3),
            top_sectors=sorted(
                relative_strengths.items(),
                key=lambda x: x[1]["rs_1m"], reverse=True
            )[:3],
            bottom_sectors=sorted(
                relative_strengths.items(),
                key=lambda x: x[1]["rs_1m"]
            )[:3],
            analyzed_at=datetime.utcnow()
        )
```

---

## 10. 임베딩 & 벡터 검색

### 10.1 개요

금융 텍스트(뉴스, 리서치, SEC 파일링 등)를 벡터 임베딩으로 변환하여 시맨틱 검색을 제공한다. 사용자가 자연어로 질문하면 의미적으로 가장 관련 있는 콘텐츠를 찾아준다.

### 10.2 기술 스택

| 컴포넌트 | 기술 | 역할 |
|----------|------|------|
| 임베딩 모델 | Voyage AI (`voyage-finance-2`) | 금융 특화 텍스트 임베딩 |
| 벡터 DB | PostgreSQL + pgvector | 임베딩 벡터 저장 및 검색 |
| 인덱스 | HNSW (Hierarchical Navigable Small World) | 고속 근사 최근접 이웃 검색 |
| 차원 | 1024 | Voyage Finance 2 출력 차원 |

### 10.3 임베딩 파이프라인

```python
# stoa-ml/services/embedding/service.py

import voyageai
from typing import Optional

class EmbeddingService:
    """텍스트 임베딩 서비스

    Voyage AI의 금융 특화 모델을 사용하여
    텍스트를 1024차원 벡터로 변환한다.
    """

    def __init__(self, config: EmbeddingConfig):
        self.client = voyageai.Client(api_key=config.voyage_api_key)
        self.model = "voyage-finance-2"
        self.db = PostgresClient(config.database_url)
        self.cache = ValkeyCacheClient(config.valkey_url)

    async def embed_text(self, text: str, input_type: str = "document") -> list[float]:
        """텍스트를 벡터로 변환

        Args:
            text: 임베딩할 텍스트
            input_type: "document" (저장용) 또는 "query" (검색용)

        Returns:
            1024차원 float 벡터
        """
        # 캐시 확인
        cache_key = f"emb:{hashlib.md5(text.encode()).hexdigest()}"
        cached = await self.cache.get(cache_key)
        if cached:
            return json.loads(cached)

        result = self.client.embed(
            texts=[text],
            model=self.model,
            input_type=input_type,
            truncation=True  # 긴 텍스트 자동 절단
        )

        embedding = result.embeddings[0]

        # 캐시 저장 (24시간)
        await self.cache.set(cache_key, json.dumps(embedding), ttl=86400)

        return embedding

    async def embed_and_store(
        self,
        content_id: str,
        content_type: str,   # "news", "research", "filing"
        title: str,
        text: str,
        metadata: dict
    ):
        """텍스트를 임베딩하고 pgvector에 저장"""
        embedding = await self.embed_text(text, input_type="document")

        await self.db.execute("""
            INSERT INTO content_embeddings (
                content_id, content_type, title, embedding, metadata, created_at
            ) VALUES ($1, $2, $3, $4::vector, $5, NOW())
            ON CONFLICT (content_id) DO UPDATE SET
                embedding = EXCLUDED.embedding,
                metadata = EXCLUDED.metadata,
                updated_at = NOW()
        """, content_id, content_type, title, embedding, json.dumps(metadata))

    async def semantic_search(
        self,
        query: str,
        content_type: Optional[str] = None,
        limit: int = 10,
        min_similarity: float = 0.7
    ) -> list[SearchResult]:
        """시맨틱 검색 수행

        쿼리 텍스트와 의미적으로 유사한 콘텐츠를 검색한다.
        HNSW 인덱스를 사용하여 밀리초 단위 응답을 보장한다.
        """
        query_embedding = await self.embed_text(query, input_type="query")

        type_filter = "AND content_type = $3" if content_type else ""

        results = await self.db.query(f"""
            SELECT
                content_id,
                content_type,
                title,
                metadata,
                1 - (embedding <=> $1::vector) AS similarity
            FROM content_embeddings
            WHERE 1 - (embedding <=> $1::vector) > $2
            {type_filter}
            ORDER BY embedding <=> $1::vector
            LIMIT {limit}
        """, query_embedding, min_similarity,
            *([content_type] if content_type else [])
        )

        return [SearchResult(
            content_id=r['content_id'],
            content_type=r['content_type'],
            title=r['title'],
            similarity=r['similarity'],
            metadata=json.loads(r['metadata'])
        ) for r in results]
```

### 10.4 pgvector 스키마 및 인덱스

```sql
-- PostgreSQL pgvector 확장 활성화
CREATE EXTENSION IF NOT EXISTS vector;

-- 콘텐츠 임베딩 테이블
CREATE TABLE content_embeddings (
    id              BIGSERIAL PRIMARY KEY,
    content_id      VARCHAR(255) UNIQUE NOT NULL,
    content_type    VARCHAR(50) NOT NULL,   -- 'news', 'research', 'filing', 'earnings_call'
    title           TEXT NOT NULL,
    embedding       vector(1024) NOT NULL,  -- Voyage Finance 2 출력 차원
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- HNSW 인덱스 생성 (코사인 거리)
-- m: 그래프에서 각 노드의 최대 연결 수 (높을수록 정확, 메모리 증가)
-- ef_construction: 인덱스 빌드 시 탐색 폭 (높을수록 정확, 빌드 시간 증가)
CREATE INDEX idx_embeddings_hnsw
    ON content_embeddings
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);

-- 콘텐츠 타입별 필터링을 위한 복합 인덱스
CREATE INDEX idx_embeddings_type ON content_embeddings (content_type);
CREATE INDEX idx_embeddings_created ON content_embeddings (created_at DESC);

-- 검색 성능 튜닝
SET hnsw.ef_search = 40;  -- 검색 시 탐색 폭 (높을수록 정확, 느림)
```

### 10.5 검색 활용 사례

| 쿼리 예시 | 검색 유형 | 활용 |
|-----------|----------|------|
| "반도체 수급 관련 뉴스" | 뉴스 시맨틱 검색 | 관련 뉴스 표시 |
| "Apple의 AI 전략" | 리서치 검색 | 관련 분석 리포트 표시 |
| "금리 인하 영향 받는 섹터" | 복합 검색 | 관련 뉴스 + 리서치 + 과거 패턴 |
| "FDA 승인 관련 바이오텍" | 종목 탐색 | SEC 파일링 + 뉴스 검색 |

---

## 11. Temporal.io 워크플로우

### 11.1 개요

Temporal.io는 분산 시스템에서 장시간 실행되는 워크플로우를 안정적으로 관리하는 오케스트레이션 플랫폼이다. Stoa에서는 ML 파이프라인의 복잡한 처리 흐름, 재시도 로직, 스케줄링을 Temporal로 관리한다.

### 11.2 워크플로우 정의

```python
# stoa-ml/workflows/news_sentiment.py

from temporalio import workflow, activity
from datetime import timedelta

@workflow.defn
class NewsSentimentWorkflow:
    """뉴스 감성 분석 워크플로우

    새 뉴스 기사가 수신되면:
    1. 기사 전처리 (중복 제거, 정규화)
    2. 관련 종목 추출
    3. Claude 감성 분석
    4. 임베딩 생성 및 저장
    5. 결과 발행 (Kafka, WebSocket)
    6. 알림 트리거 확인
    """

    @workflow.run
    async def run(self, article_input: ArticleInput) -> SentimentResult:
        # 1단계: 전처리
        processed = await workflow.execute_activity(
            preprocess_article,
            article_input,
            start_to_close_timeout=timedelta(seconds=10),
            retry_policy=RetryPolicy(maximum_attempts=3)
        )

        if processed.is_duplicate:
            return processed.existing_result

        # 2단계: 관련 종목 추출
        tickers = await workflow.execute_activity(
            extract_related_tickers,
            processed,
            start_to_close_timeout=timedelta(seconds=5)
        )

        # 3단계: Claude 감성 분석
        sentiment = await workflow.execute_activity(
            analyze_sentiment_with_claude,
            AnalysisInput(article=processed, tickers=tickers),
            start_to_close_timeout=timedelta(seconds=30),
            retry_policy=RetryPolicy(
                maximum_attempts=3,
                initial_interval=timedelta(seconds=2),
                backoff_coefficient=2.0,
                non_retryable_error_types=["InvalidContentError"]
            )
        )

        # 4단계: 임베딩 생성 (병렬)
        # 5단계: 결과 발행 (병렬)
        embedding_handle = workflow.execute_activity(
            generate_and_store_embedding,
            EmbeddingInput(
                content_id=processed.article_id,
                title=processed.title,
                text=processed.content
            ),
            start_to_close_timeout=timedelta(seconds=15)
        )

        publish_handle = workflow.execute_activity(
            publish_sentiment_result,
            sentiment,
            start_to_close_timeout=timedelta(seconds=5)
        )

        await embedding_handle
        await publish_handle

        # 6단계: 알림 트리거 확인
        await workflow.execute_activity(
            check_alert_triggers,
            AlertCheckInput(
                tickers=tickers,
                sentiment=sentiment
            ),
            start_to_close_timeout=timedelta(seconds=10)
        )

        return sentiment


@workflow.defn
class DailyDigestWorkflow:
    """일일 다이제스트 생성 워크플로우 (스케줄링)

    Temporal의 스케줄 기능을 사용하여
    매일 정해진 시간에 자동 실행된다.
    """

    @workflow.run
    async def run(self, digest_type: str) -> DigestBatchResult:
        # 활성 사용자 목록 조회
        active_users = await workflow.execute_activity(
            get_active_users,
            digest_type,
            start_to_close_timeout=timedelta(minutes=1)
        )

        # 공통 시장 데이터 수집 (한 번만)
        market_context = await workflow.execute_activity(
            collect_market_context,
            digest_type,
            start_to_close_timeout=timedelta(minutes=2)
        )

        # 사용자별 다이제스트 생성 (배치 처리)
        results = []
        batch_size = 10

        for i in range(0, len(active_users), batch_size):
            batch = active_users[i:i + batch_size]
            batch_results = await asyncio.gather(*[
                workflow.execute_activity(
                    generate_user_digest,
                    UserDigestInput(
                        user_id=user.id,
                        digest_type=digest_type,
                        market_context=market_context
                    ),
                    start_to_close_timeout=timedelta(minutes=1)
                )
                for user in batch
            ])
            results.extend(batch_results)

        return DigestBatchResult(
            digest_type=digest_type,
            total_users=len(active_users),
            successful=sum(1 for r in results if r.success),
            failed=sum(1 for r in results if not r.success),
            generated_at=datetime.utcnow()
        )
```

### 11.3 스케줄 구성

```python
# Temporal 스케줄 등록
from temporalio.client import Client, Schedule, ScheduleSpec, ScheduleCalendarSpec

async def register_schedules(client: Client):
    """Temporal 스케줄 등록"""

    # 장전 브리핑: 매일 08:00 ET (13:00 UTC)
    await client.create_schedule(
        "pre-market-digest",
        Schedule(
            action=ScheduleActionStartWorkflow(
                DailyDigestWorkflow.run,
                args=["pre_market"],
                task_queue="digest-queue"
            ),
            spec=ScheduleSpec(
                calendars=[ScheduleCalendarSpec(
                    hour=[13],
                    minute=[0],
                    day_of_week=[1, 2, 3, 4, 5]  # 월-금
                )]
            )
        )
    )

    # 장마감 요약: 매일 16:30 ET (21:30 UTC)
    await client.create_schedule(
        "after-hours-digest",
        Schedule(
            action=ScheduleActionStartWorkflow(
                DailyDigestWorkflow.run,
                args=["after_hours"],
                task_queue="digest-queue"
            ),
            spec=ScheduleSpec(
                calendars=[ScheduleCalendarSpec(
                    hour=[21],
                    minute=[30],
                    day_of_week=[1, 2, 3, 4, 5]
                )]
            )
        )
    )

    # 피처 엔지니어링: 매일 06:00 ET (11:00 UTC) — 장 시작 전 계산
    await client.create_schedule(
        "feature-engineering",
        Schedule(
            action=ScheduleActionStartWorkflow(
                FeatureEngineeringWorkflow.run,
                task_queue="feature-eng-queue"
            ),
            spec=ScheduleSpec(
                calendars=[ScheduleCalendarSpec(
                    hour=[11],
                    minute=[0],
                    day_of_week=[1, 2, 3, 4, 5]
                )]
            )
        )
    )
```

---

## 12. 인프라 및 배포

### 12.1 Python ML 서비스 컨테이너

```dockerfile
# stoa-ml/Dockerfile
FROM python:3.12-slim AS base

# 시스템 의존성
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# 의존성 설치 (캐시 레이어)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ─────────── 개발 타겟 ───────────
FROM base AS dev
RUN pip install --no-cache-dir debugpy watchfiles
COPY . .
CMD ["python", "-m", "watchfiles", "python -m stoa_ml.server", "/app"]

# ─────────── 프로덕션 타겟 ───────────
FROM base AS production
COPY . .

# 비root 사용자
RUN addgroup --system stoa && adduser --system --group stoa
USER stoa

# 헬스체크
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD python -c "import grpc; ch = grpc.insecure_channel('localhost:50051'); grpc.channel_ready_future(ch).result(timeout=3)"

EXPOSE 50051

CMD ["python", "-m", "stoa_ml.server"]
```

### 12.2 gRPC 서버 구현

```python
# stoa-ml/stoa_ml/server.py

import asyncio
import grpc
from concurrent import futures

from stoa_ml.generated import ml_service_pb2_grpc
from stoa_ml.services.sentiment import NewsSentimentService
from stoa_ml.services.fomc import FOMCTranscriptionService, FOMCAnalyzer
from stoa_ml.services.anomaly import AnomalyDetectionService
from stoa_ml.services.correlation import CorrelationEngine
from stoa_ml.services.earnings import EarningsPredictor
from stoa_ml.services.digest import DigestGenerator
from stoa_ml.services.embedding import EmbeddingService

class MLServicer(ml_service_pb2_grpc.MLServiceServicer):
    """gRPC ML 서비스 구현체"""

    def __init__(self, config):
        self.sentiment = NewsSentimentService(config)
        self.fomc = FOMCAnalyzer(config)
        self.anomaly = AnomalyDetectionService(config)
        self.correlation = CorrelationEngine(config)
        self.earnings = EarningsPredictor(config)
        self.digest = DigestGenerator(config)
        self.embedding = EmbeddingService(config)

    async def AnalyzeNewsSentiment(self, request, context):
        """뉴스 감성 분석 gRPC 핸들러"""
        try:
            result = await self.sentiment.analyze(
                NewsArticle.from_proto(request)
            )
            return result.to_proto()
        except Exception as e:
            context.set_code(grpc.StatusCode.INTERNAL)
            context.set_details(str(e))
            return ml_service_pb2.SentimentResponse()

    async def AnalyzeFOMCTranscript(self, request, context):
        """FOMC 분석 (서버 스트리밍)"""
        try:
            analysis = await self.fomc.analyze_statement(
                text=request.transcript_chunk,
                speaker=request.speaker,
                context=await self._get_fomc_context()
            )
            yield analysis.to_proto()
        except Exception as e:
            context.set_code(grpc.StatusCode.INTERNAL)
            context.set_details(str(e))

    # ... (다른 핸들러들은 유사한 패턴)


async def serve():
    """gRPC 서버 시작"""
    config = load_config()

    server = grpc.aio.server(
        futures.ThreadPoolExecutor(max_workers=10),
        options=[
            ('grpc.max_send_message_length', 50 * 1024 * 1024),
            ('grpc.max_receive_message_length', 50 * 1024 * 1024),
            ('grpc.keepalive_time_ms', 30000),
            ('grpc.keepalive_timeout_ms', 10000),
        ]
    )

    ml_service_pb2_grpc.add_MLServiceServicer_to_server(
        MLServicer(config), server
    )

    # 리플렉션 서비스 (개발 편의)
    from grpc_reflection.v1alpha import reflection
    reflection.enable_server_reflection(
        [ml_service_pb2.DESCRIPTOR.services_by_name['MLService'].full_name],
        server
    )

    port = config.grpc_port or 50051
    server.add_insecure_port(f'[::]:{port}')

    print(f"ML 서비스가 포트 {port}에서 시작되었습니다.")
    await server.start()
    await server.wait_for_termination()


if __name__ == '__main__':
    asyncio.run(serve())
```

### 12.3 의존성 관리

```
# stoa-ml/requirements.txt

# gRPC
grpcio==1.68.1
grpcio-tools==1.68.1
grpcio-reflection==1.68.1
protobuf==5.29.2

# AI/ML 핵심
anthropic==0.42.0
voyageai==0.3.2
deepgram-sdk==3.9.0

# 데이터 과학
numpy==2.2.1
pandas==2.2.3
scipy==1.15.0
scikit-learn==1.6.1

# 기술적 분석
ta==0.11.0

# PyTorch (이상 탐지, 커스텀 모델)
torch==2.5.1
torchvision==0.20.1

# 데이터베이스
asyncpg==0.30.0
psycopg[binary]==3.2.4
pgvector==0.3.6

# Temporal
temporalio==1.9.0

# 유틸리티
pydantic==2.10.4
python-dotenv==1.0.1
structlog==24.4.0
orjson==3.10.14
```

### 12.4 ECS 태스크 정의 (ML 서비스)

```json
{
  "family": "stoa-ml",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "2048",
  "memory": "4096",
  "executionRoleArn": "${execution_role_arn}",
  "taskRoleArn": "${task_role_arn}",
  "containerDefinitions": [
    {
      "name": "stoa-ml",
      "image": "${ecr_repo}:${image_tag}",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 50051,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {"name": "ENV", "value": "${environment}"},
        {"name": "GRPC_PORT", "value": "50051"},
        {"name": "LOG_LEVEL", "value": "info"}
      ],
      "secrets": [
        {"name": "DATABASE_URL", "valueFrom": "/stoa/${environment}/database/url"},
        {"name": "ANTHROPIC_API_KEY", "valueFrom": "/stoa/${environment}/ai/anthropic-key"},
        {"name": "VOYAGE_API_KEY", "valueFrom": "/stoa/${environment}/ai/voyage-key"},
        {"name": "DEEPGRAM_API_KEY", "valueFrom": "/stoa/${environment}/ai/deepgram-key"}
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/stoa-ml-${environment}",
          "awslogs-region": "${region}",
          "awslogs-stream-prefix": "stoa-ml"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "python -c \"import grpc; ch = grpc.insecure_channel('localhost:50051'); grpc.channel_ready_future(ch).result(timeout=3)\""],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 60
      }
    }
  ]
}
```

### 12.5 모델 버전 관리

ML 모델의 버전을 체계적으로 관리하기 위해 다음 규칙을 따른다.

```
s3://stoa-ml-models-{env}/
├── sentiment/
│   ├── v1.0.0/
│   │   ├── model.pt
│   │   ├── config.json
│   │   └── metrics.json
│   └── v1.1.0/
│       ├── model.pt
│       ├── config.json
│       └── metrics.json
├── anomaly/
│   └── v1.0.0/
│       ├── volume_detector.pkl
│       ├── options_detector.pkl
│       └── composite_weights.json
├── earnings/
│   └── v1.0.0/
│       ├── gbm_model.pkl
│       ├── feature_config.json
│       └── backtest_results.json
└── manifests/
    └── current.json   # 현재 활성 모델 버전 매핑
```

```json
// manifests/current.json
{
  "sentiment": {
    "version": "v1.1.0",
    "deployed_at": "2026-02-15T10:00:00Z",
    "metrics": {
      "accuracy": 0.82,
      "f1_score": 0.79
    }
  },
  "anomaly": {
    "version": "v1.0.0",
    "deployed_at": "2026-02-01T10:00:00Z",
    "metrics": {
      "precision": 0.85,
      "recall": 0.92
    }
  },
  "earnings": {
    "version": "v1.0.0",
    "deployed_at": "2026-02-10T10:00:00Z",
    "metrics": {
      "direction_accuracy": 0.68,
      "backtest_sharpe": 1.2
    }
  }
}
```

---

> **문서 버전:** 1.0
> **작성자:** Stoa ML/AI 팀
> **검토자:** CTO, ML 리드
> **다음 검토 예정일:** 2026-03-17

# Unity Cross Platform Gomoku

> Unity로 Cross Platform 오목게임을 개발. 유저 1:1 대결 and 인공지능 대결.

### 프로젝트 파트 분배

|개발자|담당 파트|개발환경 및 언어|  |
|:------:|:---:|:---:|:--:|
|강예성|AI인공지능|TensorFlow, Python|팀장|
|박희준|클라이언트|Unity, C#|
|김경민|백앤드|Flask, Python|
|김지현|프론트|React, JavaScript|

### 게임 규칙

게임 규칙은 **Renju**룰을 따른다.

**Renju**룰은 아래와 같다.

1. 흑은 삼삼, 사사, 장목(육목, 칠목 등) 금지

2. 백은 장목도 승리조건으로 인정한다.

3. 처음 3수는 26주형중 하나를 고른다. 처음 수(흑)는 천원(바둑), 두 번째 수(백)는 천원을 중심으로 한 3x3 정사각형, 세 번째 수(흑)는 천원을 중심으로 5x5정사각형에 두는 배치를 주형이라고 하며 모두 26가지이다.

<img src='https://github.com/Marvic1130/gomoku/assets/63188145/6ccdff41-f9e8-4127-b4aa-b1b0b9b17144' width=300>
<img src='https://github.com/Marvic1130/gomoku/assets/63188145/0516d793-79bd-4481-8cd1-b98f18b17520' width=300>

***

## 게임 개발 구조도

<img width="674" alt="스크린샷 2023-09-26 오후 7 33 47" src="https://github.com/Marvic1130/gomoku/assets/63188145/479fedfa-d051-45cf-a4ca-23231c3b1d5f">


## 프로젝트 기획 및 개발 계획

### 프로젝트 기획

#### Game Client

#### Back_End

#### Front-End(Web)

#### Machine Learning

* 오목 AI 개발에 적합한 강화학습 모델 선정
* 오목 AI 개발을 위한 환경 세팅

### 개발 계획

#### Game Client

#### Back_End

#### Front-End(Web)

#### Machine Learning

* 강화학습 모델 구현

* 서버에서 플레이 데이터가 들어오면, 학습 모델로 예측한 최적의 수를 백엔드를 통해 Game Client 전송

### 테스트

#### Game Client

#### Back_End

#### Front-End(Web)

#### Machine Learning

* 학습 로그를 분석하여 레이어 및 환경변수 최적화

* 에피소드 수 조절(오버피팅&언더피팅 방지, 최적화의 연장선)

* 일정 에피소드 수 마다 학습모델 저장(게임 AI 난이도 설정)

* 실제 게임 플레이로 게임 난이도 테스트

***

## 게임 구조 설명

### 1. Socket io ~~~
세부 설명


---
description: >-
  다날투자파트너스의 fiela.ai 실증(PoC)을 위한 전용 사용 가이드입니다.
  심사역의 신규 검토 / 사후관리 / LP 보고 업무 전반에서 활용할 수 있습니다.
---

# 피엘라 사용 가이드 — 다날투자파트너스 전용

{% hint style="info" %}
본 가이드는 다날투자파트너스의 [fiela.ai](https://report.dev.finex.ceo/portfolio/manage) 실증(PoC)을 위해 제작된 전용 문서입니다.

* **실증 기간:** 2026.05.06 ~ 2026.06.30
* **본 운영 시점:** 2026년 7월 Q2 포트폴리오 경영보고
{% endhint %}

재무제표를 업로드하거나 포트폴리오사가 직접 입력하면, **fiela.ai가 20초 안에 수익성·성장성·안정성을 AI로 자동 분석**합니다. 심사역님의 **신규 검토 / 사후관리 / LP 보고 세 가지 업무** 모두에서 활용 가능합니다.

***

## 실증 개요 한눈에 보기

{% expandable title="실증 개요 요약 보기" %}
| 항목 | 내용 |
| --- | --- |
| 솔루션 | [fiela.ai](http://fiela.ai/) (FINEX VC 모듈) |
| 접속 URL | [https://report.dev.finex.ceo](https://report.dev.finex.ceo/) |
| 실증 기간 | 2026.05.06 ~ 2026.06.30 |
| 메인 테스터 | 김현재 심사역님 |
| 본 운영 시점 | 2026년 7월 Q2 포트폴리오 경영보고 |
| 핫라인 | FINEX × 다날투자파트너스 실증 핫라인 (카카오톡) |
| 응답 정책 | 평일 09\~19시 / 2시간 내 1차 응답 |
{% endexpandable %}

***

## 1. 로그인 및 접속

### 1-1. 로그인

{% stepper %}
{% step %}
### 접속 URL 입력
브라우저에서 `https://report.dev.finex.ceo` 에 접속합니다.
{% endstep %}

{% step %}
### 계정 정보 입력
메일로 전달받은 **이메일**과 **비밀번호**를 입력하여 로그인합니다.
{% endstep %}

{% step %}
### 포트폴리오 관리 진입
좌측 메뉴 `포트폴리오 관리`로 진입하여 본격 작업을 시작합니다.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
다날투자파트너스 전용 워크스페이스로 분리 운영되어, 외부 접근은 차단되어 있습니다.
{% endhint %}

***

## 2. 펀드 / LP 세팅 및 관리

{% hint style="success" %}
**실증 1주차 권장 작업입니다.** 1\~2개 펀드, LP 3\~5개, 관리기업 3\~5개로 시작 권장합니다. 데이터 정확성보다 **흐름 검증**이 목적입니다.
{% endhint %}

### 2-1. 펀드 등록

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → 펀드데이터 관리 → + 펀드 추가`
{% endhint %}

**입력 항목**

<figure><img src=".gitbook/assets/fiela-01-fund-add.png" alt="펀드 등록 입력 화면"><figcaption><p>펀드 등록 시 입력 항목</p></figcaption></figure>

{% hint style="info" %}
관리기업 추가는 초대된 기업이 있을 경우 활성화됩니다.
{% endhint %}

저장 시 **펀드별 상세 관리 페이지**(주목적·투자여력 추가/수정/조회 가능)가 자동 생성됩니다.

### 2-1-1. 펀드 상세 설정

{% hint style="info" %}
**📍 경로:** `펀드데이터 관리 → 개별 펀드 클릭 → +주목적 추가 / +투자여력 추가`
{% endhint %}

**주목적** 및 **투자여력**을 원할 때 자유롭게 수정할 수 있습니다.

<figure><img src=".gitbook/assets/fiela-02-fund-detail-purpose.png" alt="펀드 주목적 추가 화면"><figcaption><p>펀드 주목적 추가</p></figcaption></figure>

<figure><img src=".gitbook/assets/fiela-03-fund-detail-capacity.png" alt="펀드 투자여력 추가 화면"><figcaption><p>펀드 투자여력 추가</p></figcaption></figure>

### 2-2. LP 등록

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → LP 데이터 관리 → + 펀드 추가`
{% endhint %}

펀드가 등록될 경우, **자동으로 각 펀드에 해당하는 LP 페이지가 활성화**됩니다.

### 2-2-1. LP 상세 설정

{% hint style="info" %}
**📍 경로:** `펀드 관리 → 개별 펀드 클릭 → +주목적 추가 / +투자여력 추가`
{% endhint %}

* 주목적 및 투자여력을 원할 때 자유롭게 수정할 수 있습니다.
* **LP 데이터 및 추가 출자금 칼럼**도 자유롭게 수정할 수 있습니다.

<figure><img src=".gitbook/assets/fiela-04-lp-data-1.png" alt="LP 데이터 관리 화면"><figcaption><p>LP 데이터 관리</p></figcaption></figure>

<figure><img src=".gitbook/assets/fiela-05-lp-data-2.png" alt="LP 추가 출자금 입력"><figcaption><p>LP 추가 출자금 칼럼 관리</p></figcaption></figure>

***

## 3. 포트폴리오(관리) 회사 등록

### 3-0. 포트폴리오사 초대 (이메일 주소)

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → 기업별관리 → + 관리기업 추가`
{% endhint %}

**초대 시 입력 항목**

<figure><img src=".gitbook/assets/fiela-06-company-invite.png" alt="포트폴리오사 초대 입력 화면"><figcaption><p>포트폴리오사 초대 시 입력 항목</p></figcaption></figure>

{% hint style="success" %}
초대된 포트폴리오사는 **재무제표 및 필요 업데이트 정보를 입력하는 관리페이지**가 생성됩니다.
{% endhint %}

### 3-1. 포트폴리오사 별 펀드 설정

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → 펀드데이터 관리 → 관리회사 설정`
{% endhint %}

초대 승인이 완료된 관리회사 리스트를 확인하여 **해당하는 펀드에 설정**합니다.

<figure><img src=".gitbook/assets/fiela-07-fund-company-setup.png" alt="펀드별 관리회사 설정"><figcaption><p>펀드별 관리회사 설정</p></figcaption></figure>

***

## 4. 분기별 보고 및 업데이트 요청

### 4-1. 업데이트 요청하기

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → 기업별관리 → 업데이트 전체 요청`
{% endhint %}

해당 요청이 진행되는 즉시 각 포트폴리오에게 **이메일 기반 업데이트 요청**이 자동으로 전달됩니다.

{% hint style="warning" %}
해당 요청이 완료되어야 **포트폴리오사 개별 관리페이지가 생성**됩니다.
{% endhint %}

<figure><img src=".gitbook/assets/fiela-08-update-request.png" alt="업데이트 전체 요청 화면"><figcaption><p>업데이트 전체 요청</p></figcaption></figure>

### 4-2. 포트폴리오사 개별 관리 페이지

{% hint style="info" %}
**📍 경로:** `기업별관리 → 생성된 기업명 클릭 → 다날투자파트너스 업데이트 요청별 관리페이지 생성`
{% endhint %}

<figure><img src=".gitbook/assets/fiela-09-portfolio-mgmt-1.png" alt="포트폴리오사 개별 관리 페이지 1"><figcaption><p>포트폴리오사 개별 관리 페이지 - 상단</p></figcaption></figure>

<figure><img src=".gitbook/assets/fiela-10-portfolio-mgmt-2.png" alt="포트폴리오사 개별 관리 페이지 2"><figcaption><p>포트폴리오사 개별 관리 페이지 - 상세</p></figcaption></figure>

#### 포트폴리오사가 업데이트하는 내용

* 회사현황
* 주주현황
* 재무분석 (재무제표 업로드)

{% hint style="warning" %}
**✍️ 다투파에서 업데이트하는 내용 (필수 입력사항)**

* 기업개요 및 투자포인트
* 투자관리 현황
* 주목적
* \[업데이트 요청일자 기준] 관리현황
{% endhint %}

#### 추출 지원 파일

* 원본 재무제표 다운로드
* 엑셀 (자체 관리 양식)

#### 버전(변경이력) 관리

어떤 사용자(심사역)가 내용변경/추가/삭제를 진행했는지 확인 가능합니다.

### 4-3. 업데이트 승인 프로세스

{% hint style="info" %}
**📍 경로:** `기업별관리 → 생성된 기업명 클릭 → 승인하기 버튼 클릭`
{% endhint %}

각 포트폴리오별 요청한 업데이트 내용 검수 및 필수 정보가 모두 확인되었다면 **승인**을 진행합니다.

해당 승인이 완료되는 즉시 **기업통합현황 메뉴**에 승인된 포트폴리오사 내용이 반영됩니다.

{% hint style="success" %}
해당 템플릿은 기존 다투파 사후관리 시 사용하신 **실제 엑셀 스프레드시트 양식 기준**으로 제작되었습니다.
{% endhint %}

***

## 5. 포트폴리오사 업데이트 통합 조회

### 5-1. 승인된 기업별 현황 통합 템플릿

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → 기업통합현황 → 현 시점 승인완료된 기업 전체조회`
{% endhint %}

업데이트 승인된 내용을 모두 통합하여 확인하는 페이지입니다.

<figure><img src=".gitbook/assets/fiela-11-integrated-view.png" alt="기업통합현황 화면"><figcaption><p>기업통합현황 - 승인된 기업 전체 조회</p></figcaption></figure>

* 기존 다날투자파트너스 내 통합관리 **엑셀 스프레드시트 형식 기준**으로 생성됩니다.
* **엑셀 추출**이 가능하며, 일괄 확인 후 업데이트 이슈가 없다면 **승인 버튼**을 클릭합니다.

***

## 6. 펀드 업데이트 통합 조회

### 6-1. 승인된 펀드별 현황 통합 템플릿

{% hint style="info" %}
**📍 경로:** `좌측 메뉴 → 펀드통합현황 → 현 시점 승인된 펀드 전체조회`
{% endhint %}

업데이트 승인된 내용을 모두 통합하여 확인하는 페이지입니다.

* 기존 다날투자파트너스 내 통합관리 **엑셀 스프레드시트 형식 기준**으로 생성됩니다.
* **엑셀 추출**이 가능하며, 일괄 확인 후 업데이트 이슈가 없다면 **승인 버튼**을 클릭합니다.

***

## 포트폴리오(관리) 기업용 가이드

포트폴리오 기업에서 초대 승인 후 아래 **3-STEP**으로 업데이트를 진행합니다.

{% hint style="warning" %}
**실증 테스트 진행 시, 테스트 기업 2\~3개 생성 후 기업 입장에서 직접 업데이트를 진행해보시기 바랍니다.**
{% endhint %}

{% stepper %}
{% step %}
### Step 1. 재무제표 업로드 및 AI 자동분석

3가지 방식으로 재무제표 업데이트가 가능합니다.

1. **공시자료 DART 조회**
2. **홈택스 조회**
3. **직접 업로드 하기**
{% endstep %}

{% step %}
### Step 2. 기업현황 입력

회사 일반정보, 사업현황 등을 입력합니다.
{% endstep %}

{% step %}
### Step 3. 주주현황 입력

주주 구성 및 지분 정보를 입력합니다.
{% endstep %}
{% endstepper %}

### Step 1. 재무제표 업로드 화면

<figure><img src=".gitbook/assets/fiela-12-financial-upload.png" alt="재무제표 업로드 및 AI 자동분석"><figcaption><p>재무제표 업로드 - DART/홈택스/직접 업로드 3가지 방식</p></figcaption></figure>

### Step 2. 기업현황 입력 화면

<figure><img src=".gitbook/assets/fiela-13-company-info.png" alt="기업현황 입력"><figcaption><p>기업현황 입력</p></figcaption></figure>

### Step 3. 주주현황 입력 화면

<figure><img src=".gitbook/assets/fiela-14-shareholders.png" alt="주주현황 입력"><figcaption><p>주주현황 입력</p></figcaption></figure>

### 업데이트 (요청받은 보고) 진행하기

기업현황 및 주주현황 입력 후 **\[업데이트 하기]** 클릭 시, 즉시 다날투자파트너스의 포트폴리오사 개별 관리 페이지에 업데이트 및 반영됩니다.

<figure><img src=".gitbook/assets/fiela-15-update-screen.png" alt="업데이트 진행 화면"><figcaption><p>업데이트 하기 — 즉시 반영</p></figcaption></figure>

{% hint style="success" %}
업데이트가 완료되면 다투파 심사역의 **개별 관리 페이지에 즉시 반영**됩니다.
{% endhint %}

***

## 문의 / 핫라인

{% hint style="info" %}
실증 기간 중 문의는 **FINEX × 다날투자파트너스 실증 핫라인 (카카오톡)** 으로 부탁드립니다.

* **응답 정책:** 평일 09\~19시 / 2시간 내 1차 응답
{% endhint %}

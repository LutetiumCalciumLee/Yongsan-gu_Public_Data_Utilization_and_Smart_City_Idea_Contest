<details>
  <summary><b>ENG</b> (English Version)</summary>

## 2025 Yongsan-gu Smart City Ideas Competition Using Public Data

**Proposal** — Using CCTV footage to prioritize locations for additional pet waste bag dispensers

- **Period** — March 2025
- **Organizer** — Yongsan-gu District Office, Seoul
- **Eligibility** — Yongsan-gu residents, people working in the district, and students and staff at schools in the district
- **Affiliation** — Student at the Seoul Jungsu Campus of Korea Polytechnics

### Background

I reviewed public data on pet registrations, existing pet waste bag dispensers, and CCTV locations in Yongsan-gu. The number of dispenser locations appeared limited relative to the number of registered pets. I proposed using existing CCTV cameras near parks and walking paths along the Han River to identify where additional dispensers could be most useful.

### Proposed Video Analysis

Counting every animal seen on camera could overestimate dog-walking activity by including stray cats and dogs roaming alone. I proposed using **object detection and tracking** to count likely dog-walking events.

1. **Detect and track** — Detect people and dogs as separate object classes and track their movement across consecutive video frames.
2. **Filter and count** — Count a likely dog-walking event only when a person and a dog stay within a set distance of each other in the camera view and move in the same direction.
3. **Prioritize locations** — Compare dog-walking counts by path segment with existing dispenser locations. Prioritize segments with frequent dog-walking activity and limited access to dispensers.

The goal was to make waste bags easier to find along popular dog-walking routes and help keep parks and riverside paths clean.

### References

- [Competition announcement](https://gcontest.co.kr/front/m/comp/view/22758)
- [Yongsan-gu pet registration records](https://www.data.go.kr/data/15100357/fileData.do)
- [Yongsan-gu pet waste bag dispenser locations](https://www.data.go.kr/data/15142291/fileData.do)
- [National CCTV dataset](https://www.data.go.kr/data/15013094/standard.do)
  
</details>

<details open>
  <summary><b>KOR</b> (한국어 버전)</summary>

## 2025 용산구 공공데이터 활용 스마트도시 아이디어 공모전

- **제안 주제** — CCTV 영상 분석을 통한 반려동물 배변봉투함 추가 설치 구역 선정
- **참여 기간** — 2025년 3월
- **주관** — 서울특별시 용산구
- **참가 자격** — 용산구 주민, 용산구 소재 직장 근무자, 용산구 소재 학교의 학생 및 교직원
- **참여 당시 소속** — 한국폴리텍대학 서울정수캠퍼스 재학생

### 제안 배경

- 공공데이터포털의 용산구 반려동물 등록 현황, 배변봉투함 설치 위치, CCTV 설치 위치 검토
- 등록된 반려동물 수에 비해 제한적인 배변봉투함 설치 지점
- 공원과 한강변 산책로 주변의 기존 CCTV 영상을 활용한 반려견 산책 빈도 파악 방안 제안
- 길고양이나 혼자 돌아다니는 유기견까지 집계할 경우 발생할 수 있는 반려견 산책 빈도의 과대 추정

### 영상 분석 및 설치 구역 선정 방안

1. **객체 탐지** — CCTV 영상에서 사람과 개를 서로 다른 객체로 탐지
2. **객체 추적** — 연속된 영상 프레임에서 탐지된 사람과 개의 이동 경로 추적
3. **산책 사례 집계** — 화면에서 사람과 개가 일정 거리 이내에 머물며 같은 방향으로 이동하는 경우만 반려견 산책 사례로 추정해 집계
4. **설치 우선순위 선정** — 구간별 산책 빈도와 기존 배변봉투함 위치를 비교해, 산책이 잦고 인근에 봉투함이 부족한 구간을 우선 후보로 선정

### 기대 효과

- 반려견 산책이 잦은 구간의 배변봉투 접근성 향상
- 공원과 한강변 산책로의 청결 유지

### 참고 자료

- [용산구 공모전 안내](https://gcontest.co.kr/front/m/comp/view/22758)
- [용산구 반려동물 등록 현황](https://www.data.go.kr/data/15100357/fileData.do)
- [용산구 배변봉투함 위치 현황](https://www.data.go.kr/data/15142291/fileData.do)
- [전국 CCTV 표준데이터](https://www.data.go.kr/data/15013094/standard.do)
  
</details>

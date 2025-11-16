# 전세계 후기 구석기 형식 분류 데이터
# Worldwide Late Paleolithic Typological Classification Data

## 프로젝트 개요 / Project Overview

이 프로젝트는 전세계 후기 구석기 시대(약 50,000-10,000년 전)의 석기 형식 분류 데이터를 체계적으로 수집하고 정리하는 것을 목적으로 합니다.

This project aims to systematically collect and organize typological classification data for Late Paleolithic (Upper Paleolithic) stone tools from around the world (approximately 50,000-10,000 years ago).

## 시간적 범위 / Temporal Scope

- **시작**: 약 50,000 BP (Before Present)
- **종료**: 약 10,000 BP
- **Start**: Approximately 50,000 BP
- **End**: Approximately 10,000 BP

## 지리적 범위 / Geographic Scope

1. **유럽 (Europe)**: 서유럽, 중부유럽, 동유럽
2. **아시아 (Asia)**: 서아시아, 중앙아시아, 동아시아, 동남아시아, 시베리아
3. **아프리카 (Africa)**: 북아프리카, 동아프리카, 남아프리카
4. **아메리카 (Americas)**: 북아메리카, 중앙아메리카, 남아메리카
5. **오세아니아 (Oceania)**: 오스트레일리아, 멜라네시아

## 주요 문화 복합체 / Major Cultural Complexes

### 유럽 (Europe)
- **오리냑 문화 (Aurignacian)**: 43,000-26,000 BP
- **그라베트 문화 (Gravettian)**: 33,000-22,000 BP
- **솔류트레 문화 (Solutrean)**: 22,000-17,000 BP
- **막달레니안 문화 (Magdalenian)**: 17,000-12,000 BP
- **아지리안 문화 (Azilian)**: 14,000-9,000 BP

### 아시아 (Asia)
- **초기 후기구석기 (Initial Upper Paleolithic)**: 50,000-40,000 BP
- **세석기 문화 (Microblade traditions)**: 30,000-10,000 BP
- **쵸쿠티엔 상층 (Upper Cave, Zhoukoudian)**: 30,000-10,000 BP

### 아프리카 (Africa)
- **후기 석기시대 (Later Stone Age - LSA)**: 50,000-present
- **아테리안 (Aterian)**: 145,000-20,000 BP
- **울나 문화 (Iberomaurusian)**: 25,000-10,000 BP

## 석기 형식 분류 체계 / Lithic Typological Systems

### 주요 분류 체계 / Major Classification Systems

1. **Bordes 분류법 (Bordes Typology)**
   - 주로 유럽 중·후기 구석기 시대
   - 92개 석기 유형

2. **Sonneville-Bordes & Perrot 분류법**
   - 후기 구석기 시대 전용
   - 약 90개 유형

3. **Movius 분류법 (East Asian contexts)**
   - 동아시아 구석기 문화

## 데이터 구조 / Data Structure

```
data/
├── europe/           # 유럽 데이터
├── asia/            # 아시아 데이터
├── africa/          # 아프리카 데이터
├── americas/        # 아메리카 데이터
└── oceania/         # 오세아니아 데이터

schemas/             # 데이터 스키마 정의
references/          # 참고문헌 및 자료
```

## 석기 유형 카테고리 / Lithic Type Categories

### 1. 몸돌 석기류 (Core Tools)
- 주먹도끼 (Handaxes)
- 주먹찌르개 (Picks)
- 긁개형 몸돌 (Scrapers on cores)

### 2. 격지 석기류 (Flake Tools)
- 긁개 (Scrapers)
  - 끝긁개 (End scrapers)
  - 옆긁개 (Side scrapers)
  - 원형긁개 (Circular scrapers)
- 밀개 (Push planes)
- 새기개 (Burins)
  - 모서리새기개 (Angle burins)
  - 면새기개 (Flat-faced burins)
- 찌르개 (Borers/Perforators)

### 3. 격지날 석기류 (Blade Tools)
- 격지날 (Blades)
- 잔격지날 (Bladelets)
- 세석기 (Microliths)
  - 사다리꼴형 (Trapezes)
  - 삼각형 (Triangles)
  - 초승달형 (Lunates)

### 4. 돌날 석기류 (Blade-based Tools)
- 돌날끝긁개 (Blade end scrapers)
- 돌날새기개 (Blade burins)
- 뒤밀개 (Backed blades)

### 5. 투사 무기류 (Projectile Points)
- 창끝 (Spear points)
- 화살촉 (Arrow points)
- 나뭇잎형 촉 (Leaf points)
- 슴베찌르개 (Shouldered points)

### 6. 복합 도구류 (Composite Tools)
- 자루달린 석기 (Hafted tools)
- 골각기와 결합된 석기 (Stone-bone composite tools)

## 기술적 속성 / Technological Attributes

- **타격 기법 (Percussion techniques)**: 직접타격, 간접타격, 눌림떼기
- **격지 생산 (Flake production)**: Levallois, 돌날떼기, 세석날떼기
- **재질 (Raw materials)**: 규암, 석영, 흑요석, 처트, 규질암
- **크기 측정 (Size measurements)**: 길이, 너비, 두께, 무게
- **형태 지수 (Morphological indices)**: 길이/너비 비율, 평탄도 지수

## 데이터 항목 / Data Fields

각 석기 자료는 다음 정보를 포함합니다:

- **유적명** (Site name)
- **위치** (Location): 국가, 지역, 좌표
- **연대** (Dating): BP, 측정방법
- **문화층** (Cultural layer)
- **석기 유형** (Tool type)
- **크기** (Dimensions): 길이, 너비, 두께
- **재질** (Raw material)
- **제작 기법** (Manufacturing technique)
- **참고문헌** (References)

## 참고문헌 / References

1. Bordes, F. (1961). Typologie du Paléolithique ancien et moyen. Bordeaux: Delmas.
2. Sonneville-Bordes, D. de, & Perrot, J. (1954-1956). Lexique typologique du Paléolithique supérieur. Bulletin de la Société préhistorique française.
3. Bar-Yosef, O., & Kuhn, S. L. (1999). The big deal about blades: Laminar technologies and human evolution. American Anthropologist, 101(2), 322-338.
4. Shea, J. J. (2013). Stone Tools in the Paleolithic and Neolithic Near East: A Guide. Cambridge University Press.
5. Inizan, M. L., et al. (1999). Technology and Terminology of Knapped Stone. CREP.

## 라이선스 / License

이 데이터는 학술 및 교육 목적으로 사용될 수 있습니다.
This data collection is intended for academic and educational purposes.

## 기여 방법 / How to Contribute

데이터 추가 및 수정은 Pull Request를 통해 제출해 주시기 바랍니다.
Please submit data additions and corrections via Pull Request.

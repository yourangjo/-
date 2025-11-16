# 기여 가이드 / Contributing Guide

## 데이터 제공 방법 / How to Contribute Data

이 프로젝트에 후기 구석기 형식 분류 데이터를 제공하는 방법에 대한 안내입니다.
This guide explains how to contribute Late Paleolithic typological classification data to this project.

## 기여 전 확인사항 / Before Contributing

1. **데이터 품질** / **Data Quality**
   - 발굴 보고서나 출판된 논문을 기반으로 한 검증된 데이터여야 합니다
   - Data should be based on excavation reports or published papers

2. **참고문헌** / **References**
   - 모든 데이터는 적절한 참고문헌을 포함해야 합니다
   - All data must include appropriate references

3. **저작권** / **Copyright**
   - 제공하는 데이터에 대한 적절한 권한이 있어야 합니다
   - You must have appropriate rights to the data you're contributing

## 단계별 기여 방법 / Step-by-Step Contribution Process

### 1. 저장소 Fork 및 Clone / Fork and Clone Repository

```bash
# Fork this repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
cd REPO-NAME
```

### 2. 새 브랜치 생성 / Create New Branch

```bash
git checkout -b add-data-SITENAME
# Example: git checkout -b add-data-lascaux
```

### 3. 데이터 파일 작성 / Create Data File

#### 템플릿 사용 / Using the Template

1. `data/TEMPLATE.json` 파일을 복사합니다 / Copy the `data/TEMPLATE.json` file
2. 적절한 지역 폴더에 붙여넣습니다 / Paste it in the appropriate regional folder:
   - `data/europe/` - 유럽 / Europe
   - `data/asia/` - 아시아 / Asia
   - `data/africa/` - 아프리카 / Africa
   - `data/americas/` - 아메리카 / Americas
   - `data/oceania/` - 오세아니아 / Oceania

3. 파일명을 변경합니다 / Rename the file:
   - 형식: `[period]_[location].json`
   - 예시: `aurignacian_lascaux.json`, `clovis_gault.json`

#### 데이터 입력 / Entering Data

다음 정보를 정확히 입력하세요 / Accurately enter the following information:

**필수 항목 / Required Fields:**

- `site_info.site_name` - 유적명 / Site name
- `site_info.location.country` - 국가 / Country
- `site_info.location.region` - 지역 / Region
- `site_info.chronology.period` - 문화기 / Cultural period
- `artifact_id` - 석기 고유 번호 / Unique artifact ID
- `typology.primary_category` - 주요 분류 / Primary category
- `typology.specific_type` - 세부 형식 / Specific type

**권장 항목 / Recommended Fields:**

- `location.coordinates` - 좌표 / Coordinates
- `chronology.dating` - 연대 측정 정보 / Dating information
- `metrics` - 크기 측정값 / Measurements
- `raw_material` - 석재 정보 / Raw material information
- `references` - 참고문헌 / References

### 4. 데이터 검증 / Validate Data

JSON 형식이 올바른지 확인하세요 / Ensure JSON format is correct:

```bash
# Python을 사용한 검증 / Validation using Python
python3 -m json.tool data/europe/your_file.json
```

스키마에 맞는지 확인 / Check against schema (optional):

```bash
# JSON schema validator가 설치되어 있다면
# If you have a JSON schema validator installed
jsonschema -i data/europe/your_file.json schemas/typology_schema.json
```

### 5. 참고문헌 추가 / Add References

`references/bibliography.md` 파일에 새로운 참고문헌을 추가하세요.
Add new references to the `references/bibliography.md` file.

### 6. 커밋 및 푸시 / Commit and Push

```bash
git add data/europe/your_file.json
git add references/bibliography.md
git commit -m "Add typological data from [Site Name]"
git push origin add-data-SITENAME
```

### 7. Pull Request 생성 / Create Pull Request

1. GitHub에서 Pull Request를 생성합니다 / Create a Pull Request on GitHub
2. 다음 정보를 포함하세요 / Include the following information:
   - 추가한 유적 및 자료의 간단한 설명 / Brief description of the site and materials added
   - 데이터 출처 (발굴 보고서, 논문 등) / Data source (excavation report, paper, etc.)
   - 특별히 주목할 사항 / Any special notes

## 데이터 형식 가이드 / Data Format Guidelines

### 석기 형식 분류 / Lithic Typology

다음 분류 체계 중 하나를 사용하세요 / Use one of the following classification systems:

1. **Bordes 분류법** (중·후기 구석기)
   - 유럽 중기 및 후기 구석기에 적합
   - Suitable for European Middle and Upper Paleolithic

2. **Sonneville-Bordes & Perrot 분류법** (후기 구석기)
   - 유럽 후기 구석기 전용
   - Specifically for European Upper Paleolithic

3. **Movius 분류법** (동아시아)
   - 동아시아 구석기 문화에 적합
   - Suitable for East Asian Paleolithic cultures

4. **Custom** (기타 지역)
   - 위 분류법이 적용되지 않는 경우
   - When the above systems don't apply

### 측정 단위 / Measurement Units

- 길이, 너비, 두께: 밀리미터 (mm) / Length, width, thickness: millimeters (mm)
- 무게: 그램 (g) / Weight: grams (g)
- 각도: 도 (°) / Angles: degrees (°)

### 좌표 / Coordinates

- 위도: -90 ~ 90 / Latitude: -90 to 90
- 경도: -180 ~ 180 / Longitude: -180 to 180
- 소수점 4자리 권장 / Four decimal places recommended

### 연대 / Dating

- BP (Before Present) 사용, 1950년 기준
- Use BP (Before Present), referenced to 1950
- 예시 / Example: 15000 BP = 13050 BCE

## 데이터 품질 체크리스트 / Data Quality Checklist

제출 전 다음 사항을 확인하세요 / Check the following before submission:

- [ ] JSON 형식이 유효함 / Valid JSON format
- [ ] 모든 필수 항목이 채워짐 / All required fields filled
- [ ] 측정값이 합리적 범위 내 / Measurements within reasonable range
- [ ] 참고문헌이 포함됨 / References included
- [ ] 석기 유형 분류가 적절함 / Appropriate lithic type classification
- [ ] 파일명이 명명 규칙을 따름 / Filename follows naming convention
- [ ] 지리적 정보가 정확함 / Geographic information accurate

## 예시 / Examples

프로젝트의 기존 데이터 파일들을 참고하세요:
Refer to existing data files in the project:

- `data/europe/aurignacian_france.json` - 유럽 오리냑 문화 / European Aurignacian
- `data/asia/upper_cave_china.json` - 동아시아 후기 구석기 / East Asian Late Paleolithic
- `data/americas/clovis_blackwater_draw.json` - 북미 클로비스 문화 / North American Clovis

## 질문 및 문의 / Questions

데이터 입력에 관한 질문이 있으시면 Issue를 생성해 주세요.
If you have questions about data entry, please create an Issue.

## 라이선스 / License

기여한 데이터는 프로젝트의 라이선스를 따르며, 학술 및 교육 목적으로 사용됩니다.
Contributed data follows the project's license and will be used for academic and educational purposes.

## 감사의 글 / Acknowledgments

모든 기여자는 프로젝트 문서에 명시됩니다.
All contributors will be acknowledged in the project documentation.

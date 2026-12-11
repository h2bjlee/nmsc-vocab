# 용어집 1.1.0(별칭 2026.1) 판 이후 바뀐 용어 — 공개 변경 피드

> 국가기상위성센터 기상위성 용어집 (초안)의 공개 변경 피드 — **공식(official) 뜻의 줄만** 싣는다(임시·검토 전 뜻은 뺀다). 생성물 — 손으로 고치지 말 것. 기계 판독 표 `changes-since-1.1.0-public.tsv`.
> 공식 항목(`gl:gNNNN`)의 변경은 `glossary.ttl` 의 `dct:modified`·`skos:changeNote` 에도 실린다. 사용 노트의 주어(NMSC 위성 어휘 개념·외부 IRI)의 변경은 이 피드에만 있다 — 그 자원 자체가 바뀐 것이 아니라 NMSC 사용 노트가 바뀐 것이다.

<p lang="en">Public change feed of the NMSC Meteorological Satellite Glossary (draft): changes since glossary edition 1.1.0 (alias 2026.1) (fixed 2026-11-17), <strong>official senses only</strong> (provisional, unreviewed senses are omitted). Generated; do not edit by hand. Machine-readable table: <code>changes-since-1.1.0-public.tsv</code>. Changes to glossary entries gl:gNNNN also appear in glossary.ttl as dct:modified and skos:changeNote; changes to usage-note subjects (NMSC satellite vocabulary concepts, external IRIs) appear only here - they record changes to the NMSC usage notes, not to those resources. Glossary edition 1.1.0+2026-12-09; no edition planned. Text columns are in Korean.</p>

| 항목 | 값 |
| --- | --- |
| 기준이 되는 판 | 1.1.0(별칭 2026.1) 임시 판(interim) — 고정일 2026-11-17, NMSC 위성 어휘 0.22.0 |
| 지금 용어집 판 표시 (`owl:versionInfo`) | `1.1.0+2026-12-09` |
| 다음 판 | 예정 없음 |
| 변경 줄 | 24 (create 0 · update 24 · merge 0 · deprecate 0 · replace 0) |
| 바뀐 식별자 | 15 |
| 기계 판독 표 | `changes-since-1.1.0-public.tsv` |

식별자: 발급 번호가 있는 뜻(④)은 `gNNNN`, 번호가 없는 뜻(① 어휘 개념 · ② 외부 IRI)은 정제본 뜻 열쇠(sense_id). 지금 상태·자리는 생성 시점 값이다.

## 2026-11-17

| 식별자 | 뜻 | 동작 | 바뀐 칸 | 대상 | 지금 | 요약 | 사유 | 근거 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `Active sensor` | Active sensor | update | anchor |  | 공식 · https://gcmd.earthdata.nasa.gov/kms/concept/c8fe757b-b530-4d67-a553-e4903f4430a5 | 자리 판정 대기 → ② GCMD Instruments Active Remote Sensing | 규칙 (가) — GCMD 기기 분류 범주를 일반 유형 용어의 정본으로 인정, 정의가 용어집 능동센서와 같다 | 어휘 관리자 결정(2026-11-17) |
| `EDAC` | EDAC | update | anchor |  | 공식 · https://sanaregistry.org/r/abbreviations/records/417 | 자리 판정 대기 → ② SANA Abbreviations EDAC(417) | 규칙 (나) — SANA 풀이와 낱말 하나 다른 표기(풀이 끝 Code)를 같은 대상으로 | 어휘 관리자 결정(2026-11-17) |
| `FDIR` | FDIR | update | anchor |  | 공식 · https://sanaregistry.org/r/abbreviations/records/490 | 자리 판정 대기 → ② SANA Abbreviations FDIR(490) | 규칙 (나) — SANA 풀이와 낱말 하나 다른 표기(Failure/Fault)를 같은 대상으로 | 어휘 관리자 결정(2026-11-17) |
| `G/T` | G/T | update | anchor |  | 공식 · https://sanaregistry.org/r/abbreviations/records/547 | 자리 판정 대기 → ② SANA Abbreviations G/T(547) | 규칙 (나) — SANA 풀이(Antenna gain to system noise temperature ratio)와 낱말 차이만 있는 같은 성능지수 | 어휘 관리자 결정(2026-11-17) |
| `MJD` | MJD | update | anchor |  | 공식 · https://sanaregistry.org/r/abbreviations/records/867 | 자리 판정 대기 → ② SANA Abbreviations MJD(867) | 규칙 (나) — SANA 풀이와 낱말 하나 다른 표기(Day/Date)를 같은 대상으로 | 어휘 관리자 결정(2026-11-17) |

## 2026-12-09

| 식별자 | 뜻 | 동작 | 바뀐 칸 | 대상 | 지금 | 요약 | 사유 | 근거 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `g0026` | CAeM | update | english |  | 공식 · gl:g0026 | 영문 풀이 끝의 상위 기구명 WMO 를 뺌("Commission for Aeronautical Meteorology WMO" → "Commission for Aeronautical Meteorology") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0027` | CAgM | update | english |  | 공식 · gl:g0027 | 영문 풀이 끝의 상위 기구명 WMO 를 뺌("Commission for Agricultural Meteorology WMO" → "Commission for Agricultural Meteorology") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0029` | CAS | update | english |  | 공식 · gl:g0029 | 영문 풀이 끝의 상위 기구명 WMO 를 뺌("Commission for Atmospheric Sciences WMO" → "Commission for Atmospheric Sciences") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0030` | CBS | update | english |  | 공식 · gl:g0030 | 영문 풀이 끝의 상위 기구명 WMO 를 뺌("Commission for Basic Systems WMO" → "Commission for Basic Systems") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0031` | CCl | update | korean |  | 공식 · gl:g0031 | 한글명 앞의 상위 기구명 WMO 를 뺌("WMO 기후위원회" → "기후위원회") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0034` | CHy | update | korean |  | 공식 · gl:g0034 | 한글명 앞의 상위 기구명 WMO 를 뺌("WMO 수문위원회" → "수문위원회") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0035` | CIMO | update | korean |  | 공식 · gl:g0035 | 한글명 앞의 상위 기구명 WMO 를 뺌("WMO 기상측기및관측법위원회" → "기상측기및관측법위원회") | WMO 기술위원회 이름 표기 일관성 — 상위 기구는 설명에 둔다 | 어휘 관리자 결정(2026-12-09) |
| `g0026` | CAeM | update | description |  | 공식 · gl:g0026 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0027` | CAgM | update | description |  | 공식 · gl:g0027 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0030` | CBS | update | description |  | 공식 · gl:g0030 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0031` | CCl | update | description |  | 공식 · gl:g0031 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0035` | CIMO | update | description |  | 공식 · gl:g0035 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0029` | CAS | update | description |  | 공식 · gl:g0029 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 — Research Board(결의 8) | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0034` | CHy | update | description |  | 공식 · gl:g0034 | 설명에 2019년 해산 결정(Cg-18 결의 7, 전환 시한 2020년 4월)을 더함 — Hydrological Assembly·Hydrological Coordination Panel(결의 24) | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0038` | CMM | update | description |  | 공식 · gl:g0038 | 설명에 JCOMM 으로 바뀐 사실(Cg-XIII 결의 14)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `JCOMM` | JCOMM | update | description |  | 공식 · https://gcmd.earthdata.nasa.gov/kms/concept/3812ca76-937b-4ed2-8e2a-30e4858b710a | 설명에 2019년 해산 결정(Cg-18 결의 7)과 기능 이관(결의 9 — GOOS·INFCOM·SERCOM, Joint WMO-IOC Collaborative Board)을 더함 | WMO 기구 개편(2019, Cg-18)을 원본(WMO-No. 1236 결의 7·8·9·24)으로 확인해 설명에 반영 | 어휘 관리자 결정(2026-12-09) |
| `g0032` | Cg | update | english |  | 공식 · gl:g0032 | 영문 풀이 WMO Congress → World Meteorological Congress(WMO 정식 이름) | 원문 정식 이름 우선 — 공동 기구·기구 이름이 정식 명칭 안에 있으면 그대로 둔다 | 어휘 관리자 결정(2026-12-09) |
| `JCOMM` | JCOMM | update | english |  | 공식 · https://gcmd.earthdata.nasa.gov/kms/concept/3812ca76-937b-4ed2-8e2a-30e4858b710a | 영문 풀이를 WMO 정식 이름 Joint WMO-IOC Technical Commission for Oceanography and Marine Meteorology 로 | 원문 정식 이름 우선 — 공동 기구·기구 이름이 정식 명칭 안에 있으면 그대로 둔다 | 어휘 관리자 결정(2026-12-09) |
| `JCOMM` | JCOMM | update | korean |  | 공식 · https://gcmd.earthdata.nasa.gov/kms/concept/3812ca76-937b-4ed2-8e2a-30e4858b710a | 한글명을 기상청 표기 "해양학 및 해양기상 WMO/IOC 합동위원회"로 | 원문 정식 이름 우선 — 공동 기구·기구 이름이 정식 명칭 안에 있으면 그대로 둔다 | 어휘 관리자 결정(2026-12-09) |

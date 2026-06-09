# Galaxy Transform Animation — Design Spec

**Date:** 2026-06-09  
**Project:** Secret Shadow  
**Feature:** 정답 판정 시 이미지 파편 → 황금 은하수 파티클 → 글자 조립 애니메이션

---

## 배경 및 목표

기존 정답 연출은 문제 이미지가 물리 기반 폭발(유리 파편이 중력에 의해 화면 아래로 낙하)로 처리된다. 아이들 눈높이에서 다소 무서운 느낌을 줄 수 있어, 동일한 "파편화" 모티프를 유지하면서도 마법적이고 교육적인 연출로 교체한다.

**목표:** 파편 → 황금 은하수 파티클로 변신 → 각 알파벳 블록으로 자석처럼 수렴 → 글자 순서대로 조립

**교육적 의도:** 소리와 뜻이 문자로 고착화되는 오소그래픽 매핑(Orthographic Mapping)의 시각적 절정 연출

---

## 애니메이션 시퀀스 (4 Phase)

### Phase 1 — 유리 해체 (0ms ~ 350ms)
- 각 파편 타일: 짧은 jitter tween(좌우 흔들림) + scale 0 + alpha 0 으로 페이드아웃
- 물리 엔진(`createShardPhysics`) 호출 제거 → 폭발 없이 조용히 해체
- `playWordExplosionBurst` 의 화면 shake는 강도를 낮춰 유지 (청각 피드백 보존)

### Phase 2 — 파티클 탄생 (100ms ~ 500ms)
- 각 파편 위치에서 `bigStar.webp`를 소형(scale 0.18) 황금빛(tint 0xFFD700) 이미지 오브젝트 3개 생성
- 파편 페이드아웃과 겹치는 타이밍에 spawn, 잠깐 산란(반경 30px, duration 180ms)
- 파편이 파티클로 "변신"하는 시각 연속성 확보

### Phase 3 — 자석 수렴 (500ms ~ 1100ms)
- 전체 파편(SHARD_ROWS × SHARD_COLS)을 글자 수로 균등 분배 → 글자별 파티클 그룹
- 각 그룹은 해당 글자 블록의 `blockPositions[i]`, `WORD_BLOCK_Y` 좌표로 수렴
- easing: `Cubic.easeIn` (천천히 출발 → 빠르게 빨려 들어감 = 자석 효과)
- 글자 인덱스 순서로 stagger: 그룹 i는 `i × 160ms` 지연 후 출발
- 수렴 duration: 420ms

### Phase 4 — 글자 조립 (글자별 순서)
- 한 글자의 파티클 전체 도착 → 파티클 alpha 0 페이드아웃
- 즉시 해당 글자 컨테이너에 `animateWordBlockPop` 실행
- 결과: s → t → a → r → f → i → s → h 순서로 블록이 하나씩 팡 조립

---

## 코드 변경 범위

### 제거
| 대상 | 처리 |
|---|---|
| `createShardPhysics()` 호출 | `startGalaxyTransform()` 으로 교체 |
| `createShardPhysics` 메서드 내부 | 삭제 또는 미사용 처리 |
| `shardFloor`, `shardPhysicsGravityBackup` 관련 코드 | 삭제 |

### 수정
| 대상 | 변경 내용 |
|---|---|
| `showWordLetterBlocks()` | `manualReveal: true` 옵션 추가 — 컨테이너 생성만 하고 `animateWordBlockPop` 자동 실행 안 함 |
| line 1388~1390 호출부 | `showWordLetterBlocks({ manualReveal: true })` 후 `startGalaxyTransform()` 호출로 교체 |

### 추가
```
startGalaxyTransform(wordShards, blockPositions, wordBlockContainers, onComplete)
  dissolveShards(shards)
  spawnGoldenParticles(shardX, shardY, letterIndex) → particle[]
  animateConvergence(particleGroups, blockPositions, containers, onComplete)
```

---

## 새 상수 (game.js 상단 상수 블록에 추가)

```js
const GALAXY_PARTICLES_PER_SHARD = 3
const GALAXY_PARTICLE_SCALE = 0.18
const GALAXY_PARTICLE_TINT = 0xFFD700
const GALAXY_PARTICLE_DEPTH = 50
const GALAXY_SCATTER_RADIUS = 30
const GALAXY_SCATTER_DURATION = 180
const GALAXY_DISSOLVE_DURATION = 300
const GALAXY_CONVERGE_DURATION = 420
const GALAXY_LETTER_STAGGER_MS = 160
const GALAXY_PARTICLE_FADE_DURATION = 120
```

---

## 기존 흐름 연결 (무변경)

Galaxy transform 의 `onComplete` 콜백은 기존 `createShardPhysics` 의 `onComplete` 와 동일한 지점에 연결된다. 이후 BigStar sweep → `scheduleSuccessImageReveal` → 코인 비 → 성공 화면 흐름은 전혀 변경되지 않는다.

---

## 타이밍 다이어그램

```
0ms     100ms    350ms    500ms         900ms      1100ms
|        |        |        |              |           |
[Phase1: 파편 jitter+fadeout]
         [Phase2: 파티클 spawn+scatter]
                  [Phase3: 자석 수렴 — 글자별 stagger]
                                    [Phase4: 블록 조립 순서]
                                                [onComplete → BigStar sweep]
```

---

## 검토 체크리스트

- [x] 기존 `onComplete` 콜백 연결점 유지
- [x] `showWordLetterBlocks` 변경 최소화 (옵션 하나 추가)
- [x] 물리 엔진 의존 코드 완전 제거 (shardFloor, gravity backup)
- [x] 기존 에셋 재활용 (`bigStar.webp`) — 신규 에셋 불필요
- [x] 글자 수 가변 대응 (균등 분배 로직으로 단어 길이 무관)

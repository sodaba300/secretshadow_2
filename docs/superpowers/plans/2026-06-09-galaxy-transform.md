# Galaxy Transform Animation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 정답 판정 시 이미지 파편이 황금빛 파티클로 변신하여 알파벳 블록으로 순서대로 조립되는 애니메이션으로 교체한다.

**Architecture:** `shatterWordImage()`의 `createShardPhysics` 호출을 `startGalaxyTransform`으로 교체한다. `showWordLetterBlocks`에 `manualReveal` 옵션을 추가해 컨테이너만 생성하고, galaxy transform이 파티클 도착 타이밍에 맞춰 글자별로 `animateWordBlockPop`을 직접 호출한다. 기존 BigStar sweep, 코인, 성공화면 흐름은 무변경.

**Tech Stack:** Phaser 4, JavaScript ES6, Phaser Tweens API (`this.tweens.add`), 기존 `bigStar.webp` 에셋 재활용

---

## 파일 구조

| 파일 | 변경 내용 |
|---|---|
| `src/pages/game.js` | 상수 추가, 메서드 3개 추가, 메서드 2개 수정, 물리 코드 제거 |

---

## 검증 방법 (테스트 프레임워크 없음)

각 태스크 완료 후 `npm run dev` → 브라우저에서 **One-Clap 버튼**(우하단 보라색 디버그 버튼)을 눌러 정답 연출을 확인한다.

---

## Task 1: GALAXY 상수 추가

**Files:**
- Modify: `src/pages/game.js:209` (SHARD 상수 블록 직후에 삽입)

- [ ] **Step 1: 상수 블록을 `SHARD_EXPLOSION_SHAKE_INTENSITY` 상수 바로 다음 줄에 추가**

`src/pages/game.js` 의 `const SHARD_EXPLOSION_SHAKE_INTENSITY = 0.01` 줄 바로 뒤에 아래를 삽입한다:

```js
const GALAXY_PARTICLES_PER_SHARD = 3
const GALAXY_PARTICLE_SCALE = 0.18
const GALAXY_PARTICLE_TINT = 0xffd700
const GALAXY_PARTICLE_DEPTH = 50
const GALAXY_SCATTER_RADIUS = 30
const GALAXY_SCATTER_DURATION = 180
const GALAXY_DISSOLVE_DURATION = 300
const GALAXY_CONVERGE_DURATION = 420
const GALAXY_LETTER_STAGGER_MS = 160
const GALAXY_PARTICLE_FADE_DURATION = 120
```

- [ ] **Step 2: 브라우저에서 `npm run dev` — 콘솔 에러 없음 확인**

```
npm run dev
```

브라우저 열어 콘솔(F12) 에 에러 없으면 통과.

- [ ] **Step 3: 커밋**

```bash
git add src/pages/game.js
git commit -m "feat: add GALAXY_* constants for particle transform animation"
```

---

## Task 2: `showWordLetterBlocks`에 `manualReveal` 옵션 추가

**Files:**
- Modify: `src/pages/game.js:2133` (`showWordLetterBlocks` 메서드)

현재 `showWordLetterBlocks`는 컨테이너 생성 즉시 `animateWordBlockPop`을 호출해 자동으로 블록을 팝인한다. `manualReveal: true`일 때는 컨테이너만 생성하고 반환한다.

- [ ] **Step 1: 메서드 시그니처에 `manualReveal` 파라미터 추가**

`showWordLetterBlocks({` 의 파라미터 블록을 아래로 교체한다:

```js
showWordLetterBlocks({
  revealSuccessImage = true,
  withStarSweep = true,
  playWordSoundAfterReveal = false,
  onRoundComplete = null,
  manualReveal = false,
} = {}) {
```

- [ ] **Step 2: `animateWordBlockPop` 호출을 조건부로 변경**

`this.animateWordBlockPop(container, index * WORD_BLOCK_STAGGER_MS)` 줄을 아래로 교체한다:

```js
if (!manualReveal) {
  this.animateWordBlockPop(container, index * WORD_BLOCK_STAGGER_MS)
}
```

- [ ] **Step 3: `blockPositions` 반환**

`showWordLetterBlocks` 메서드 끝 (마지막 `}` 직전) 에 아래를 추가한다:

```js
return blockPositions
```

- [ ] **Step 4: 브라우저 확인 — 기존 동작 무변경**

`npm run dev` → One-Clap 버튼 → 글자 블록이 기존처럼 stagger pop-in 되어야 한다 (`manualReveal` 기본값 `false` 이므로 동작 무변경).

- [ ] **Step 5: 커밋**

```bash
git add src/pages/game.js
git commit -m "feat: add manualReveal option to showWordLetterBlocks"
```

---

## Task 3: `dissolveShards` 메서드 추가

**Files:**
- Modify: `src/pages/game.js` — `createShardPhysics` 메서드 직전에 삽입

각 파편이 짧게 좌우 jitter 후 scale+alpha 0으로 사라진다. 각 파편 위치에서 `GALAXY_PARTICLES_PER_SHARD`개의 황금 파티클을 spawn해 반환한다.

- [ ] **Step 1: `dissolveShards` 메서드 추가**

`createShardPhysics(shards, onComplete) {` 줄 바로 앞에 아래 메서드를 삽입한다:

```js
dissolveShards(shards) {
  const allParticles = []

  shards.forEach(({ sprite, col, row }) => {
    const stagger = (col + row) * 12
    const originX = sprite.x
    const originY = sprite.y

    this.tweens.add({
      targets: sprite,
      x: originX + Phaser.Math.Between(-6, 6),
      y: originY + Phaser.Math.Between(-4, 4),
      scaleX: 0,
      scaleY: 0,
      alpha: 0,
      duration: GALAXY_DISSOLVE_DURATION,
      delay: stagger,
      ease: 'Quad.in',
      onComplete: () => sprite.destroy(),
    })

    for (let i = 0; i < GALAXY_PARTICLES_PER_SHARD; i++) {
      const particle = this.add
        .image(originX, originY, BIG_STAR_KEY)
        .setOrigin(0.5)
        .setScale(GALAXY_PARTICLE_SCALE)
        .setTint(GALAXY_PARTICLE_TINT)
        .setDepth(GALAXY_PARTICLE_DEPTH)
        .setAlpha(0)

      const scatterX = originX + Phaser.Math.Between(-GALAXY_SCATTER_RADIUS, GALAXY_SCATTER_RADIUS)
      const scatterY = originY + Phaser.Math.Between(-GALAXY_SCATTER_RADIUS, GALAXY_SCATTER_RADIUS)

      this.tweens.add({
        targets: particle,
        x: scatterX,
        y: scatterY,
        alpha: 1,
        duration: GALAXY_SCATTER_DURATION,
        delay: stagger + Phaser.Math.Between(0, 60),
        ease: 'Quad.out',
      })

      allParticles.push({ particle, col, row })
    }
  })

  return allParticles
}
```

- [ ] **Step 2: 브라우저 확인 — 메서드 추가만, 아직 호출 안 됨**

`npm run dev` → 콘솔 에러 없으면 통과.

- [ ] **Step 3: 커밋**

```bash
git add src/pages/game.js
git commit -m "feat: add dissolveShards — jitter fade + golden particle spawn"
```

---

## Task 4: `animateConvergence` 메서드 추가

**Files:**
- Modify: `src/pages/game.js` — `dissolveShards` 메서드 직후에 삽입

파티클을 글자 인덱스별로 그룹화하고, 순서대로 글자 블록 위치로 수렴시킨다. 각 그룹의 모든 파티클이 도착하면 해당 글자 컨테이너를 `animateWordBlockPop`으로 팝인한다.

- [ ] **Step 1: `animateConvergence` 메서드 추가**

`dissolveShards` 메서드 닫는 `}` 바로 다음에 아래를 삽입한다:

```js
animateConvergence(allParticles, blockPositions, wordBlockContainers, onComplete) {
  const letterCount = blockPositions.length
  if (letterCount === 0) {
    onComplete?.()
    return
  }

  const totalShards = SHARD_ROWS * SHARD_COLS
  const groups = Array.from({ length: letterCount }, () => [])

  allParticles.forEach(({ particle, col, row }) => {
    const shardIndex = row * SHARD_COLS + col
    const letterIndex = Math.floor((shardIndex / totalShards) * letterCount)
    const clampedIndex = Math.min(letterIndex, letterCount - 1)
    groups[clampedIndex].push(particle)
  })

  let completedGroups = 0

  groups.forEach((particles, letterIndex) => {
    const targetX = blockPositions[letterIndex]
    const targetY = WORD_BLOCK_Y
    const groupDelay = letterIndex * GALAXY_LETTER_STAGGER_MS + GALAXY_SCATTER_DURATION + 80
    let arrivedCount = 0
    const groupSize = particles.length

    particles.forEach((particle, pIndex) => {
      const particleDelay = groupDelay + pIndex * 8

      this.tweens.add({
        targets: particle,
        x: targetX,
        y: targetY,
        duration: GALAXY_CONVERGE_DURATION,
        delay: particleDelay,
        ease: 'Cubic.in',
        onComplete: () => {
          this.tweens.add({
            targets: particle,
            alpha: 0,
            duration: GALAXY_PARTICLE_FADE_DURATION,
            ease: 'Quad.out',
            onComplete: () => particle.destroy(),
          })

          arrivedCount++
          if (arrivedCount === groupSize) {
            const container = wordBlockContainers[letterIndex]
            if (container) {
              this.animateWordBlockPop(container, 0)
            }

            completedGroups++
            if (completedGroups === letterCount) {
              const lastGroupDelay = (letterCount - 1) * GALAXY_LETTER_STAGGER_MS
              const totalDuration = GALAXY_CONVERGE_DURATION + GALAXY_PARTICLE_FADE_DURATION + lastGroupDelay
              this.time.delayedCall(totalDuration, () => onComplete?.())
            }
          }
        },
      })
    })
  })
}
```

- [ ] **Step 2: 브라우저 확인 — 콘솔 에러 없음**

`npm run dev` → 콘솔 에러 없으면 통과.

- [ ] **Step 3: 커밋**

```bash
git add src/pages/game.js
git commit -m "feat: add animateConvergence — particles fly to letter blocks sequentially"
```

---

## Task 5: `startGalaxyTransform` 오케스트레이터 추가

**Files:**
- Modify: `src/pages/game.js` — `animateConvergence` 직후에 삽입

`dissolveShards` → `animateConvergence` 를 순서대로 연결하는 진입점.

- [ ] **Step 1: `startGalaxyTransform` 메서드 추가**

`animateConvergence` 닫는 `}` 바로 다음에 삽입:

```js
startGalaxyTransform(wordShards, blockPositions, wordBlockContainers, onComplete) {
  if (wordShards.length === 0) {
    onComplete?.()
    return
  }

  const allParticles = this.dissolveShards(wordShards)
  this.animateConvergence(allParticles, blockPositions, wordBlockContainers, onComplete)
}
```

- [ ] **Step 2: 브라우저 확인 — 콘솔 에러 없음**

`npm run dev` → 콘솔 에러 없음.

- [ ] **Step 3: 커밋**

```bash
git add src/pages/game.js
git commit -m "feat: add startGalaxyTransform orchestrator"
```

---

## Task 6: `shatterWordImage` 호출부 교체

**Files:**
- Modify: `src/pages/game.js:1388` (`shatterWordImage` 내부 호출부)

`playWordExplosionBurst`, `showWordLetterBlocks`, `createShardPhysics` 세 줄을 galaxy transform 흐름으로 교체한다.

- [ ] **Step 1: `shatterWordImage` 의 마지막 3줄 교체**

현재 코드:
```js
this.playWordExplosionBurst()
this.showWordLetterBlocks()
this.createShardPhysics(this.wordShards, onComplete)
```

아래로 교체:
```js
this.playWordExplosionBurst()
const blockPositions = this.showWordLetterBlocks({ manualReveal: true, revealSuccessImage: false })
this.startGalaxyTransform(
  this.wordShards,
  blockPositions ?? [],
  this.wordBlockContainers,
  () => {
    this.scheduleSuccessImageReveal(0)
    onComplete?.()
  },
)
```

- [ ] **Step 2: 브라우저에서 전체 연출 확인**

`npm run dev` → One-Clap 버튼 클릭 → 아래 순서로 동작해야 한다:
1. 이미지 파편이 jitter 후 fade out
2. 황금빛 파티클이 산란 후 글자 위치로 빨려 들어감
3. s → t → a → r → f → i → s → h 순서로 블록 팝인
4. 성공 이미지 → 코인 비 → 성공 화면

- [ ] **Step 3: 커밋**

```bash
git add src/pages/game.js
git commit -m "feat: replace shard physics explosion with galaxy transform animation"
```

---

## Task 7: 사용되지 않는 물리 코드 제거

**Files:**
- Modify: `src/pages/game.js`

`createShardPhysics`, `restoreShardPhysicsGravity` 메서드 및 관련 상수/상태를 제거한다.

- [ ] **Step 1: `createShardPhysics` 메서드 전체 삭제**

`createShardPhysics(shards, onComplete) {` 부터 해당 메서드의 닫는 `}` 까지 삭제.

- [ ] **Step 2: `restoreShardPhysicsGravity` 메서드 전체 삭제**

```js
restoreShardPhysicsGravity() {
  if (this.shardPhysicsGravityBackup != null) {
    this.physics.world.gravity.y = this.shardPhysicsGravityBackup
    this.shardPhysicsGravityBackup = null
  }
}
```

삭제.

- [ ] **Step 3: `cleanupWordShards` 에서 `restoreShardPhysicsGravity` 호출 제거**

`cleanupWordShards` 내부의 `this.restoreShardPhysicsGravity()` 호출 줄과 `this.shardFloorShakeCooldown = false` 줄을 삭제한다.

- [ ] **Step 4: 초기화 블록에서 물리 관련 상태 제거**

`create` 내 초기화 블록에서 아래 3줄을 삭제한다:
```js
this.shardFloor = null
this.shardPhysicsGravityBackup = null
this.shardFloorShakeCooldown = false
```

- [ ] **Step 5: 물리 관련 SHARD 상수 삭제**

아래 상수들을 삭제한다 (galaxy transform에서 사용하지 않음):
```js
const SHARD_FLOOR_Y = 720
const SHARD_FLOOR_HEIGHT = 32
const SHARD_FLOOR_DEPTH = 14
const SHARD_PHYSICS_SETTLE_MS = 4800
const SHARD_PHYSICS_GRAVITY_Y = 5000
const SHARD_MASS_MIN = 6
const SHARD_MASS_MAX = 14
const SHARD_BOUNCE_X = 0.15
const SHARD_BOUNCE_Y = 0.15
const SHARD_FLOOR_FRICTION = 1
const SHARD_DRAG_X = 180
const SHARD_DRAG_Y = 0
const SHARD_ANGULAR_DRAG = 250
const SHARD_EXPLOSION_MIN_SPEED = 280
const SHARD_EXPLOSION_MAX_SPEED = 520
const SHARD_EXPLOSION_UPWARD_MAX = -40
const SHARD_EXPLOSION_DOWN_BOOST_MIN = 260
const SHARD_EXPLOSION_DOWN_BOOST_MAX = 420
const SHARD_FLOOR_SPIN_MIN = 150
const SHARD_FLOOR_SPIN_MAX = 300
const SHARD_FLOOR_IMPACT_DUST_COUNT = 4
const SHARD_FLOOR_IMPACT_SHAKE_MS = 60
const SHARD_FLOOR_IMPACT_SHAKE_INTENSITY = 0.0025
```

또한 `getShardExplosionVelocity` 함수도 삭제한다.

- [ ] **Step 6: 브라우저 확인 — 동작 무변경**

`npm run dev` → One-Clap 버튼 → Task 6와 동일한 연출 확인. 콘솔 에러 없음.

- [ ] **Step 7: 커밋**

```bash
git add src/pages/game.js
git commit -m "refactor: remove unused shard physics code and constants"
```

---

## Task 8: `onComplete` 타이밍 정밀 조정

**Files:**
- Modify: `src/pages/game.js` — `animateConvergence` 내부

현재 `onComplete`는 마지막 그룹 파티클 도착 즉시 호출된다. `GALAXY_PARTICLE_FADE_DURATION` 만큼 대기 후 호출하도록 수정해 블록 팝인과 성공 이미지 전환이 자연스럽게 이어지도록 한다.

- [ ] **Step 1: `onComplete` 호출 타이밍 수정**

`animateConvergence` 내 아래 블록:
```js
completedGroups++
if (completedGroups === letterCount) {
  const lastGroupDelay = (letterCount - 1) * GALAXY_LETTER_STAGGER_MS
  const totalDuration = GALAXY_CONVERGE_DURATION + GALAXY_PARTICLE_FADE_DURATION + lastGroupDelay
  this.time.delayedCall(totalDuration, () => onComplete?.())
}
```

아래로 교체:
```js
completedGroups++
if (completedGroups === letterCount) {
  this.time.delayedCall(GALAXY_PARTICLE_FADE_DURATION + 80, () => onComplete?.())
}
```

- [ ] **Step 2: 브라우저에서 전체 흐름 확인**

One-Clap → 글자 조립 완료 → 약 200ms 뒤 성공 이미지 페이드인 → 코인 비 → 성공 화면. 각 단계 사이 어색한 끊김 없어야 한다.

- [ ] **Step 3: 커밋**

```bash
git add src/pages/game.js
git commit -m "fix: smooth onComplete timing after last letter block assembly"
```

---

## 자체 검토

### Spec 커버리지

| 스펙 요구사항 | 구현 태스크 |
|---|---|
| Phase 1 유리 해체 (jitter + fadeout) | Task 3 `dissolveShards` |
| Phase 2 황금 파티클 탄생 + 산란 | Task 3 `dissolveShards` |
| Phase 3 자석 수렴 (Cubic.easeIn, stagger) | Task 4 `animateConvergence` |
| Phase 4 글자별 순서 조립 | Task 4 `animateConvergence` |
| `manualReveal` 옵션 | Task 2 |
| `showWordLetterBlocks` → `blockPositions` 반환 | Task 2 |
| `startGalaxyTransform` 오케스트레이터 | Task 5 |
| `shatterWordImage` 호출부 교체 | Task 6 |
| 물리 코드 제거 | Task 7 |
| `onComplete` 연결 (기존 흐름 유지) | Task 6, 8 |

### 타입 일관성

- `blockPositions`: Task 2에서 `number[]` 반환 → Task 6에서 `blockPositions ?? []` 로 수신 — 일관됨
- `wordBlockContainers`: `this.wordBlockContainers` — Task 6에서 직접 전달, Task 4에서 인덱스 접근 — 일관됨
- `animateWordBlockPop(container, 0)` — Task 4에서 `delay=0`으로 호출, 시그니처 일치
- `GALAXY_SCATTER_DURATION`, `GALAXY_CONVERGE_DURATION` 등 모든 상수 — Task 1에서 정의, Task 3·4에서 사용 — 일관됨

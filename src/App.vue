<template>
  <div class="min-h-full flex items-center justify-center p-6">
    <div class="w-full max-w-3xl">
      <div class="flex items-baseline justify-between gap-4 mb-4">
        <div>
          <h1 class="text-3xl sm:text-4xl font-black tracking-tight text-yellow-300">
            Huguette's Destination Quest
          </h1>

          <p class="text-slate-300 text-sm sm:text-base">
            Reach your destination. Avoid obstacles. Collect energy boosts to survive.
          </p>
        </div>

        <div class="text-right font-mono">
          <div class="text-lg sm:text-xl">
            Score: {{ score }}

            <span class="text-sm text-slate-400 ml-2">
              Level: {{ currentLevel }} · Term: {{ currentTerm }}
            </span>
          </div>

          <div class="text-xs sm:text-sm text-slate-300">
            Target left: {{ booksLeft }}

            <span class="ml-2 text-slate-400">
              Time: {{ formattedTime }}
            </span>

            <span
              v-if="bestTimeMs !== null"
              class="ml-2 text-slate-400"
            >
              Best: {{ formatMs(bestTimeMs) }}
            </span>

            <span
              v-if="hideTicksLeft > 0"
              class="ml-2 text-cyan-300"
            >
              Hide: {{ hideSecondsLeft }}s
            </span>
          </div>
        </div>
      </div>

      <div
        class="mx-auto w-fit bg-slate-950/60 border border-slate-700 rounded-xl p-3 shadow-lg shadow-black/30"
      >
        <div class="relative rounded-lg overflow-hidden">
          <div
            :style="{
              display: 'grid',
              gridTemplateColumns: `repeat(${cols}, ${cellPx}px)`
            }"
          >
            <div
              v-for="(cell, index) in flatBoard"
              :key="index"
              class="relative flex items-center justify-center select-none"
              :style="{
                width: `${cellPx}px`,
                height: `${cellPx}px`
              }"
              :class="cellClass(cell)"
            >
              <div
                v-if="cell === CELL.BOOK"
                class="w-1.5 h-1.5 bg-yellow-300 rounded-full"
              ></div>

              <div
                v-else-if="cell === CELL.POWER"
                class="w-3 h-3 bg-cyan-300 rounded-full"
              ></div>
            </div>
          </div>

          <!-- Student -->
          <div
            class="absolute top-0 left-0 z-10 transition-transform duration-200 ease-linear flex items-center justify-center text-[18px]"
            :style="{
              width: `${cellPx}px`,
              height: `${cellPx}px`,
              transform: `translate(${student.x * cellPx}px, ${student.y * cellPx}px)`
            }"
          >
            <span
              class="inline-flex items-center justify-center rounded-full"
              :class="hideTicksLeft > 0 ? 'ring-2 ring-cyan-300/80' : ''"
            >
              🚶‍♂️
            </span>
          </div>

          <!-- Teachers -->
          <div
            v-for="(t, i) in teachers"
            :key="i"
            class="absolute top-0 left-0 z-10 transition-transform duration-200 ease-linear flex items-center justify-center text-[18px]"
            :style="{
              width: `${cellPx}px`,
              height: `${cellPx}px`,
              transform: `translate(${t.x * cellPx}px, ${t.y * cellPx}px)`
            }"
          >
            <span
              v-if="hideTicksLeft > 0"
              class="animate-pulse opacity-80"
            >
              ⚠️
            </span>

            <span v-else>☠️</span>
          </div>
        </div>
      </div>

      <!-- Mobile Controls -->
      <div class="grid grid-cols-3 gap-2 w-48 mx-auto mt-5 sm:hidden">
        <div class="col-start-2">
          <button
            class="bg-slate-800/70 active:bg-slate-700 p-3 rounded-lg w-full text-2xl border border-slate-600"
            @click="setNextDirFromCode('ArrowUp')"
          >
            ⬆️
          </button>
        </div>

        <div class="col-start-1 row-start-2">
          <button
            class="bg-slate-800/70 active:bg-slate-700 p-3 rounded-lg w-full text-2xl border border-slate-600"
            @click="setNextDirFromCode('ArrowLeft')"
          >
            ⬅️
          </button>
        </div>

        <div class="col-start-3 row-start-2">
          <button
            class="bg-slate-800/70 active:bg-slate-700 p-3 rounded-lg w-full text-2xl border border-slate-600"
            @click="setNextDirFromCode('ArrowRight')"
          >
            ➡️
          </button>
        </div>

        <div class="col-start-2 row-start-3">
          <button
            class="bg-slate-800/70 active:bg-slate-700 p-3 rounded-lg w-full text-2xl border border-slate-600"
            @click="setNextDirFromCode('ArrowDown')"
          >
            ⬇️
          </button>
        </div>
      </div>

      <div class="mt-5 flex flex-wrap items-center gap-3">
        <div
          v-if="gameOver"
          class="px-3 py-2 rounded-lg bg-red-500/10 border border-red-400/30 text-red-200"
        >
          Game over: an obstacle blocked your path.
        </div>

        <div
          v-else-if="gameWon"
          class="px-3 py-2 rounded-lg bg-emerald-500/10 border border-emerald-400/30 text-emerald-200"
        >
          <span v-if="isFinalStage">
            Success: you reached the final destination in
            {{ currentLevel }} Term {{ currentTerm }}!

            <span class="ml-2 text-emerald-100">
              Total: {{ formattedTime }}
            </span>
          </span>

          <span v-else>
            Destination cleared: complete all checkpoints to continue.
          </span>
        </div>

        <div class="text-slate-300 text-sm">
          Controls: Arrow Keys or WASD
        </div>

        <button
          v-if="gameWon"
          class="ml-auto px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-semibold"
          @click="nextTerm"
        >
          Next Term ➡️
        </button>

        <button
          v-else
          class="ml-auto px-4 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-100 font-semibold"
          @click="fullRestart"
        >
          Restart
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import {
  computed,
  onMounted,
  onUnmounted,
  ref
} from "vue";

const CELL = Object.freeze({
  EMPTY: 0,
  WALL: 1,
  BOOK: 2,
  POWER: 3,
});

const cellPx = 26;

const level = [
  "###############",
  "#S....#....o..#",
  "#.###.#.###.###",
  "#.....#.....T.#",
  "###.#####.###.#",
  "#...#...#.....#",
  "#.#.#.#.#.###.#",
  "..#...#...#....",
  "#.###.###.#.#.#",
  "#.....#.....#.#",
  "#.###.#.###.#.#",
  "#..o..#....T..#",
  "###.###.###.###",
  "#.....#.......#",
  "###############",
];

const rows = level.length;
const cols = level[0].length;

const board = ref([]);

const levels = ["stage1", "stage2", "stage3"];

const currentLevelIndex = ref(0);

const currentLevel = computed(
  () => levels[currentLevelIndex.value]
);

const score = ref(0);

const currentTerm = ref(1);

const gameOver = ref(false);

const gameWon = ref(false);

const hideTicksLeft = ref(0);

const runStartMs = ref(0);

const runEndMs = ref(0);

const nowMs = ref(Date.now());

const bestTimeMs = ref(null);

const student = ref({
  x: 1,
  y: 1
});

const studentDir = ref({
  dx: 0,
  dy: 0
});

const nextStudentDir = ref({
  dx: 0,
  dy: 0
});

const teachers = ref([]);

const teacherSpawns = ref([]);

let timerLoopId = null;
let studentLoopId = null;
let teacherLoopId = null;

const flatBoard = computed(() =>
  board.value.flat()
);

const booksLeft = computed(() =>
  flatBoard.value.filter(
    (c) => c === CELL.BOOK
  ).length
);

const hideSecondsLeft = computed(() =>
  Math.ceil(hideTicksLeft.value / 10)
);

const isFinalStage = computed(() =>
  currentLevelIndex.value === levels.length - 1 &&
  currentTerm.value === 3
);

function formatMs(ms) {
  const totalSeconds = Math.floor(ms / 1000);

  const minutes = Math.floor(totalSeconds / 60);

  const seconds = totalSeconds % 60;

  return `${minutes}:${String(seconds).padStart(2, "0")}`;
}

const totalTimeMs = computed(() => {
  if (!runStartMs.value) return 0;

  const end = runEndMs.value
    ? runEndMs.value
    : nowMs.value;

  return end - runStartMs.value;
});

const formattedTime = computed(() =>
  formatMs(totalTimeMs.value)
);

function loadBestTime() {
  try {
    const raw = localStorage.getItem(
      "campusChaseBestMs"
    );

    if (!raw) return;

    bestTimeMs.value = Number(raw);
  } catch {}
}

function saveBestTime(ms) {
  try {
    localStorage.setItem(
      "campusChaseBestMs",
      String(ms)
    );
  } catch {}
}

function parseLevel() {
  const nextBoard = [];
  const nextTeachers = [];
  const nextSpawns = [];

  let start = {
    x: 1,
    y: 1
  };

  for (let y = 0; y < rows; y++) {
    const row = [];

    for (let x = 0; x < cols; x++) {
      const ch = level[y][x];

      if (ch === "#") row.push(CELL.WALL);
      else if (ch === ".") row.push(CELL.BOOK);
      else if (ch === "o") row.push(CELL.POWER);
      else row.push(CELL.EMPTY);

      if (ch === "S") {
        start = { x, y };
      }

      if (ch === "T") {
        nextTeachers.push({ x, y });
        nextSpawns.push({ x, y });
      }
    }

    nextBoard.push(row);
  }

  board.value = nextBoard;

  student.value = start;

  teachers.value = nextTeachers;

  teacherSpawns.value = nextSpawns;

  gameOver.value = false;

  gameWon.value = false;

  hideTicksLeft.value = 0;

  studentDir.value = {
    dx: 0,
    dy: 0
  };

  nextStudentDir.value = {
    dx: 0,
    dy: 0
  };
}

function cellClass(cell) {
  if (cell === CELL.WALL) {
    return "bg-emerald-800/55 border border-emerald-700/40";
  }

  return "bg-slate-900/40 border border-slate-800/60";
}

function normalizePosition(x, y) {
  if (x < 0) {
    return { x: cols - 1, y };
  }

  if (x >= cols) {
    return { x: 0, y };
  }

  return { x, y };
}

function isWall(x, y) {
  if (y < 0 || y >= rows) {
    return true;
  }

  if (x < 0 || x >= cols) {
    const wrapped = normalizePosition(x, y);

    return board.value[wrapped.y][wrapped.x] === CELL.WALL;
  }

  return board.value[y][x] === CELL.WALL;
}

function maybeEat() {
  const { x, y } = student.value;

  const here = board.value[y][x];

  if (here === CELL.BOOK) {
    board.value[y][x] = CELL.EMPTY;

    score.value += 10;

    playSfx('book');
  }

  else if (here === CELL.POWER) {
    board.value[y][x] = CELL.EMPTY;

    score.value += 50;

    hideTicksLeft.value = 60;

    playSfx('power');
  }

  if (booksLeft.value === 0) {
    gameWon.value = true;

    stopLoops();

    playSfx('win');

    if (isFinalStage.value) {
      runEndMs.value = Date.now();

      const total = totalTimeMs.value;

      if (
        bestTimeMs.value === null ||
        total < bestTimeMs.value
      ) {
        bestTimeMs.value = total;

        saveBestTime(total);
      }
    }
  }
}

function endGame() {
  gameOver.value = true;

  stopLoops();

  playSfx('hit');
}

function checkCollision() {
  const hit = teachers.value.find(
    (t) =>
      t.x === student.value.x &&
      t.y === student.value.y
  );

  if (!hit) return;

  if (hideTicksLeft.value > 0) {
    const i = teachers.value.indexOf(hit);

    const spawn = teacherSpawns.value[i];

    hit.x = spawn.x;
    hit.y = spawn.y;

    score.value += 200;

    return;
  }

  endGame();
}

function setNextDirFromCode(code) {
  let dx = 0;
  let dy = 0;

  // Arrow Keys + WASD
  if (code === "ArrowUp" || code === "KeyW") {
    dy = -1;
  }

  if (code === "ArrowDown" || code === "KeyS") {
    dy = 1;
  }

  if (code === "ArrowLeft" || code === "KeyA") {
    dx = -1;
  }

  if (code === "ArrowRight" || code === "KeyD") {
    dx = 1;
  }

  nextStudentDir.value = { dx, dy };
}

function handleKeydown(e) {
  if (gameOver.value || gameWon.value) return;

  const code = e.code || e.key;

  const allowedKeys = [
    "ArrowUp",
    "ArrowDown",
    "ArrowLeft",
    "ArrowRight",
    "KeyW",
    "KeyA",
    "KeyS",
    "KeyD",
  ];

  if (!allowedKeys.includes(code)) {
    return;
  }

  e.preventDefault();

  setNextDirFromCode(code);
}

function moveStudent() {
  if (gameOver.value || gameWon.value) {
    return;
  }

  const buffered =
    nextStudentDir.value.dx !== 0 ||
    nextStudentDir.value.dy !== 0;

  if (buffered) {
    const tx =
      student.value.x + nextStudentDir.value.dx;

    const ty =
      student.value.y + nextStudentDir.value.dy;

    if (!isWall(tx, ty)) {
      studentDir.value = nextStudentDir.value;
    }
  }

  const moving =
    studentDir.value.dx !== 0 ||
    studentDir.value.dy !== 0;

  if (!moving) return;

  const nx =
    student.value.x + studentDir.value.dx;

  const ny =
    student.value.y + studentDir.value.dy;

  if (isWall(nx, ny)) return;

  const npos = normalizePosition(nx, ny);

  student.value = {
    x: npos.x,
    y: npos.y
  };

  maybeEat();

  checkCollision();
}

function manhattan(ax, ay, bx, by) {
  return (
    Math.abs(ax - bx) +
    Math.abs(ay - by)
  );
}

function shuffle(array) {
  for (let i = array.length - 1; i > 0; i--) {
    const j = Math.floor(
      Math.random() * (i + 1)
    );

    [array[i], array[j]] = [
      array[j],
      array[i]
    ];
  }

  return array;
}

function moveTeachers() {
  if (gameOver.value || gameWon.value) {
    return;
  }

  const dirs = shuffle([
    { dx: 0, dy: -1 },
    { dx: 0, dy: 1 },
    { dx: -1, dy: 0 },
    { dx: 1, dy: 0 },
  ]);

  for (const t of teachers.value) {
    const options = dirs
      .map((d) =>
        normalizePosition(
          t.x + d.dx,
          t.y + d.dy
        )
      )
      .filter((p) => !isWall(p.x, p.y));

    if (options.length === 0) continue;

    const target = student.value;

    let best = options[0];

    let bestScore = manhattan(
      best.x,
      best.y,
      target.x,
      target.y
    );

    for (const p of options) {
      const s = manhattan(
        p.x,
        p.y,
        target.x,
        target.y
      );

      if (s < bestScore) {
        bestScore = s;
        best = p;
      }
    }

    t.x = best.x;
    t.y = best.y;
  }

  checkCollision();
}

function startLoops() {
  stopLoops();

  timerLoopId = setInterval(() => {
    if (hideTicksLeft.value > 0) {
      hideTicksLeft.value -= 1;
    }

    nowMs.value = Date.now();
  }, 100);

  studentLoopId = setInterval(() => {
    moveStudent();
  }, 200);

  teacherLoopId = setInterval(() => {
    moveTeachers();
  }, 250);
}

function stopLoops() {
  clearInterval(timerLoopId);

  clearInterval(studentLoopId);

  clearInterval(teacherLoopId);
}

function nextTerm() {
  if (currentTerm.value < 3) {
    currentTerm.value += 1;
  }

  else if (
    currentLevelIndex.value <
    levels.length - 1
  ) {
    currentLevelIndex.value += 1;

    currentTerm.value = 1;
  }

  parseLevel();

  startLoops();
}

function fullRestart() {
  currentLevelIndex.value = 0;

  currentTerm.value = 1;

  score.value = 0;

  runStartMs.value = Date.now();

  runEndMs.value = 0;

  nowMs.value = runStartMs.value;

  parseLevel();

  startLoops();
}

onMounted(() => {
  window.addEventListener(
    "keydown",
    handleKeydown,
    { passive: false }
  );

  loadBestTime();

  fullRestart();
});

onUnmounted(() => {
  window.removeEventListener(
    "keydown",
    handleKeydown
  );

  stopLoops();
});

const sfxState = {
  ctx: null,
  lastPlayedAtMs: new Map(),
  // Prevent audio spam during fast loops/collisions.
  // (Values are per-sfx-type.)
  cooldownByType: {
    book: 80,
    power: 120,
    win: 400,
    hit: 180,
  },
  volume: 0.9,
};

async function ensureSfxContext() {
  try {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return null;

    if (!sfxState.ctx) {
      sfxState.ctx = new AudioCtx();
    }

    if (sfxState.ctx.state === 'suspended') {
      await sfxState.ctx.resume();
    }

    return sfxState.ctx;
  } catch {
    return null;
  }
}

function playSfx(type) {
  // Works without external assets by generating simple tones via WebAudio.
  // Improved: reuse a single AudioContext + per-type cooldown.
  const nowMsLocal = Date.now();
  const last = sfxState.lastPlayedAtMs.get(type) ?? 0;
  const cooldown = sfxState.cooldownByType[type] ?? 100;

  if (nowMsLocal - last < cooldown) return;
  sfxState.lastPlayedAtMs.set(type, nowMsLocal);

  ensureSfxContext().then((ctx) => {
    if (!ctx) return;

    const o = ctx.createOscillator();
    const g = ctx.createGain();

    const now = ctx.currentTime;

    let freq1 = 440;
    let freq2 = 660;
    let dur = 0.10;
    let shape = 'square';

    if (type === 'book') {
      freq1 = 660;
      freq2 = 880;
      dur = 0.08;
      shape = 'square';
    } else if (type === 'power') {
      freq1 = 440;
      freq2 = 660;
      dur = 0.14;
      shape = 'triangle';
    } else if (type === 'win') {
      freq1 = 523.25; // C5
      freq2 = 783.99; // G5
      dur = 0.18;
      shape = 'sine';
    } else if (type === 'hit') {
      freq1 = 180;
      freq2 = 90;
      dur = 0.12;
      shape = 'square';
    }

    o.type = shape;
    o.frequency.setValueAtTime(freq1, now);

    // Exponential ramp needs positive values.
    const target = Math.max(1, freq2);
    o.frequency.exponentialRampToValueAtTime(target, now + dur);

    const peakGain = 0.06 * sfxState.volume;
    g.gain.setValueAtTime(0.0001, now);
    g.gain.exponentialRampToValueAtTime(peakGain, now + 0.02);
    g.gain.exponentialRampToValueAtTime(0.0001, now + dur);

    o.connect(g);
    g.connect(ctx.destination);

    o.start(now);
    o.stop(now + dur);

    o.onended = () => {
      try {
        o.disconnect();
        g.disconnect();
      } catch {}
    };
  });
}
</script>
<template>
  <q-page class="maze-page bg-grey-9">
    <!-- Camera View -->
    <div class="maze-viewport">
      <div class="maze-world" :style="worldStyle">
        <div class="maze-grid" :style="gridStyle">
          <div
            v-for="(cell, index) in flatMaze"
            :key="index"
            :class="getCellClass(cell)"
          />
        </div>

        <div class="player" :style="playerStyle">
          <q-icon name="person" color="primary" size="sm" />
        </div>
      </div>

      <div class="maze-vignette" :style="vignetteStyle" />
    </div>
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// 1 = Wall, 0 = Path, 2 = Goal
const mazeSize = 100
const getCenteredPathIndex = (size) => {
  const center = Math.floor(size / 2)
  return center % 2 === 0 ? center - 1 : center
}

const createMaze = (size) => {
  const grid = Array.from({ length: size }, () => Array(size).fill(1))
  const directions = [
    [0, -2],
    [2, 0],
    [0, 2],
    [-2, 0],
  ]

  const shuffle = (items) => items.sort(() => Math.random() - 0.5)
  const stack = [[1, 1]]
  grid[1][1] = 0

  while (stack.length) {
    const [x, y] = stack[stack.length - 1]
    const nextCell = shuffle([...directions])
      .map(([dx, dy]) => ({ dx, dy, x: x + dx, y: y + dy }))
      .find(({ x, y }) => x > 0 && x < size - 1 && y > 0 && y < size - 1 && grid[y][x] === 1)

    if (!nextCell) {
      stack.pop()
      continue
    }

    grid[y + nextCell.dy / 2][x + nextCell.dx / 2] = 0
    grid[nextCell.y][nextCell.x] = 0
    stack.push([nextCell.x, nextCell.y])
  }

  const extraRoutes = Math.floor(size * size * 0.04)
  for (let i = 0; i < extraRoutes; i++) {
    const x = Math.floor(Math.random() * (size - 2)) + 1
    const y = Math.floor(Math.random() * (size - 2)) + 1

    if (grid[y][x] !== 1) continue

    const hasHorizontalPath = grid[y]?.[x - 1] === 0 && grid[y]?.[x + 1] === 0
    const hasVerticalPath = grid[y - 1]?.[x] === 0 && grid[y + 1]?.[x] === 0

    if (hasHorizontalPath || hasVerticalPath) {
      grid[y][x] = 0
    }
  }

  const goal = getCenteredPathIndex(size)
  grid[goal][goal] = 2
  return grid
}

const maze = ref(createMaze(mazeSize))

const playerPos = ref({ x: 1, y: 1 })
const viewportSize = ref({ width: 0, height: 0 })
const torchFlicker = ref(0)
const cellSize = 100
const rows = maze.value.length
const cols = maze.value[0].length
const worldWidth = cols * cellSize
const worldHeight = rows * cellSize

const flatMaze = computed(() => maze.value.flat())
const gridStyle = computed(() => ({
  display: 'grid',
  gridTemplateColumns: `repeat(${cols}, ${cellSize}px)`,
  gridTemplateRows: `repeat(${rows}, ${cellSize}px)`
}))

const playerStyle = computed(() => ({
  transform: `translate(${playerPos.value.x * cellSize}px, ${playerPos.value.y * cellSize}px)`
}))

const cameraOffset = computed(() => {
  const playerCenterX = playerPos.value.x * cellSize + cellSize / 2
  const playerCenterY = playerPos.value.y * cellSize + cellSize / 2
  const targetX = viewportSize.value.width / 2 - playerCenterX
  const targetY = viewportSize.value.height / 2 - playerCenterY
  const x = Math.min(0, Math.max(viewportSize.value.width - worldWidth, targetX))
  const y = Math.min(0, Math.max(viewportSize.value.height - worldHeight, targetY))

  return { x, y }
})

const worldStyle = computed(() => {
  return {
    transform: `translate(${cameraOffset.value.x}px, ${cameraOffset.value.y}px)`
  }
})

const vignetteStyle = computed(() => {
  const playerScreenX = cameraOffset.value.x + playerPos.value.x * cellSize + cellSize / 2
  const playerScreenY = cameraOffset.value.y + playerPos.value.y * cellSize + cellSize / 2
  const brightRadius = 38 + torchFlicker.value * 8
  const dimRadius = 95 + torchFlicker.value * 16
  const darkRadius = 220 + torchFlicker.value * 30
  const dimOpacity = 0.72 - torchFlicker.value * 0.08
  const darkOpacity = 0.98 - torchFlicker.value * 0.02

  return {
    background: `radial-gradient(circle at ${playerScreenX}px ${playerScreenY}px, transparent 0 ${brightRadius}px, rgba(0, 0, 0, ${dimOpacity}) ${dimRadius}px, rgba(0, 0, 0, ${darkOpacity}) ${darkRadius}px)`
  }
})

const updateViewportSize = () => {
  viewportSize.value = {
    width: window.innerWidth,
    height: window.innerHeight
  }
}

// Movement Logic
const heldDirections = new Set()
let moveTimer = null
let torchTimer = null
const moveDelay = 180
const directionsByKey = {
  ArrowUp: [0, -1],
  ArrowDown: [0, 1],
  ArrowLeft: [-1, 0],
  ArrowRight: [1, 0]
}

const movePlayer = (dx, dy) => {
  const newX = playerPos.value.x + dx
  const newY = playerPos.value.y + dy

  // Collision detection: Check if the target cell is not a wall (1)
  if (maze.value[newY][newX] !== 1) {
    playerPos.value.x = newX
    playerPos.value.y = newY
  }
}

const moveHeldDirection = () => {
  const key = [...heldDirections].at(-1)
  if (!key) return

  movePlayer(...directionsByKey[key])
}

const startMoving = () => {
  if (moveTimer) return

  moveTimer = window.setInterval(moveHeldDirection, moveDelay)
}

const stopMoving = () => {
  if (heldDirections.size || !moveTimer) return

  window.clearInterval(moveTimer)
  moveTimer = null
}

const startTorchFlicker = () => {
  torchTimer = window.setInterval(() => {
    torchFlicker.value = Math.random()
  }, 110)
}

const stopTorchFlicker = () => {
  if (!torchTimer) return

  window.clearInterval(torchTimer)
  torchTimer = null
}

const handleKeydown = (e) => {
  if (!directionsByKey[e.key]) return

  e.preventDefault()

  if (heldDirections.has(e.key)) return

  heldDirections.add(e.key)
  moveHeldDirection()
  startMoving()
}

const handleKeyup = (e) => {
  if (!directionsByKey[e.key]) return

  heldDirections.delete(e.key)
  stopMoving()
}

const getCellClass = (cell) => {
  return {
    'cell': true,
    'wall': cell === 1,
    'path': cell === 0,
    'goal': cell === 2
  }
}

onMounted(() => {
  updateViewportSize()
  startTorchFlicker()
  window.addEventListener('resize', updateViewportSize)
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('keyup', handleKeyup)
})

onUnmounted(() => {
  heldDirections.clear()
  stopMoving()
  stopTorchFlicker()
  window.removeEventListener('resize', updateViewportSize)
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('keyup', handleKeyup)
})
</script>

<style scoped>
.maze-page {
  height: 100vh;
  overflow: hidden;
}

.maze-viewport {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  border: 4px solid #333;
  background: #050505;
}

.maze-world {
  position: relative;
  width: max-content;
  transition: transform 180ms ease;
}

.maze-grid {
  perspective: 600px; /* Base for 2.5D effects */
}

.cell {
  width: 100px;
  height: 100px;
}

.wall {
  background: #555;
  box-shadow: inset -2px -2px 0px #222, inset 4px 4px 0px #888; /* Fake 2.5D height */
}

.path {
  background: #222;
}

.goal {
  background: gold;
  box-shadow: 0 0 15px gold;
}

.player {
  position: absolute;
  top: 0;
  left: 0;
  width: 100px;
  height: 100px;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: transform 180ms ease;
}

.maze-vignette {
  position: absolute;
  inset: 0;
  pointer-events: none;
  transition: background 90ms ease;
}
</style>

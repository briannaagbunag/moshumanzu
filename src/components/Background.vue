<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const canvas = ref(null)
let animationFrame
let resizeObserver
let motionQuery
let removeAnimationListeners = () => {}

const resizeCanvas = () => {
	if (!canvas.value) return
	const ratio = Math.min(window.devicePixelRatio || 1, 2)
	canvas.value.width = window.innerWidth * ratio
	canvas.value.height = window.innerHeight * ratio
	canvas.value.style.width = `${window.innerWidth}px`
	canvas.value.style.height = `${window.innerHeight}px`
}

onMounted(() => {
	const context = canvas.value.getContext('2d')
	motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
	const flowers = Array.from({ length: 18 }, (_, index) => ({
		x: Math.random(),
		y: Math.random(),
		size: 8 + (index % 4) * 2,
		speed: 0.00006 + Math.random() * 0.00008,
		drift: Math.random() * Math.PI * 2,
		rotation: Math.random() * Math.PI * 2,
		color: index % 3 === 0 ? '#FF4F81' : '#C1123F'
	}))

	resizeCanvas()
	resizeObserver = new ResizeObserver(resizeCanvas)
	resizeObserver.observe(document.body)

	const draw = (time) => {
		animationFrame = undefined
		if (document.hidden || motionQuery.matches) return
		const ratio = Math.min(window.devicePixelRatio || 1, 2)
		const width = window.innerWidth * ratio
		const height = window.innerHeight * ratio
		context.clearRect(0, 0, width, height)
		context.fillStyle = '#160A0D'
		context.fillRect(0, 0, width, height)
		const glowX = width * (.5 + Math.sin(time * .00018) * .25)
		const glowY = height * (.28 + Math.cos(time * .00014) * .12)
		const glow = context.createRadialGradient(glowX, glowY, 0, glowX, glowY, width * .75)
		glow.addColorStop(0, 'rgba(193, 18, 63, .32)')
		glow.addColorStop(1, 'rgba(22, 10, 13, 0)')
		context.fillStyle = glow
		context.fillRect(0, 0, width, height)
		flowers.forEach((flower) => {
			const x = (flower.x + Math.sin(time * flower.speed * 8 + flower.drift) * .035) * width
			const y = ((flower.y - time * flower.speed) % 1 + 1) * height
			const size = flower.size * ratio
			const rotation = flower.rotation + time * flower.speed * 18

			context.save()
			context.translate(x, y)
			context.rotate(rotation)
			context.globalAlpha = .28 + Math.sin(time * .001 + flower.drift) * .14
			context.fillStyle = flower.color

			for (let petal = 0; petal < 5; petal += 1) {
				context.rotate((Math.PI * 2) / 5)
				context.beginPath()
				context.ellipse(0, -size * .55, size * .28, size * .55, 0, 0, Math.PI * 2)
				context.fill()
			}

			context.fillStyle = '#FFF1F4'
			context.beginPath()
			context.moveTo(0, -size * .16)
			context.lineTo(size * .16, 0)
			context.lineTo(0, size * .16)
			context.lineTo(-size * .16, 0)
			context.closePath()
			context.fill()
			context.restore()
		})
		context.globalAlpha = 1
		animationFrame = requestAnimationFrame(draw)
	}
	const startAnimation = () => {
		if (!animationFrame && !document.hidden && !motionQuery.matches) {
			animationFrame = requestAnimationFrame(draw)
		}
	}
	const handleVisibilityChange = () => {
		if (document.hidden) {
			cancelAnimationFrame(animationFrame)
			animationFrame = undefined
		} else {
			startAnimation()
		}
	}

	motionQuery.addEventListener('change', startAnimation)
	document.addEventListener('visibilitychange', handleVisibilityChange)
	removeAnimationListeners = () => {
		motionQuery.removeEventListener('change', startAnimation)
		document.removeEventListener('visibilitychange', handleVisibilityChange)
		removeAnimationListeners = () => {}
	}
	startAnimation()
})

onBeforeUnmount(() => {
	cancelAnimationFrame(animationFrame)
	resizeObserver?.disconnect()
	removeAnimationListeners()
})
</script>

<template>
	<canvas ref="canvas" class="animated-background" aria-hidden="true"></canvas>
</template>

<style scoped>
.animated-background {
	position: fixed;
	inset: 0;
	z-index: 0;
	display: block;
	width: 100%;
	height: 100%;
	pointer-events: none;
}
</style>

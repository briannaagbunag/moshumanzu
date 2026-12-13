<script setup>
import { ref } from 'vue'

defineProps({ profile: { type: Object, required: true } })

const isAvatarAnimating = ref(false)
const isAvatarHovering = ref(false)

const startAvatarAnimation = () => {
	if (isAvatarHovering.value) return
	isAvatarHovering.value = true
	isAvatarAnimating.value = true
}

const stopAvatarAnimation = () => {
	isAvatarHovering.value = false
	isAvatarAnimating.value = false
}

const finishAvatarAnimation = () => {
	isAvatarAnimating.value = false
}
</script>

<template>
	<header class="profile-header">
		<div class="avatar-wrap" :class="{ 'is-animating': isAvatarAnimating }" @mouseenter="startAvatarAnimation" @mouseleave="stopAvatarAnimation"><img :src="profile.image" :alt="profile.name" class="avatar" @animationend="finishAvatarAnimation" /><span class="avatar-shine" aria-hidden="true"></span></div>
		<div class="profile-copy">
			<p class="kicker">CREATOR / DIGITAL DIARY</p>
			<h1><span class="wordmark" :data-text="profile.name">{{ profile.name }}</span></h1>
			<p class="handle">{{ profile.handle }}</p>
			<p class="bio">{{ profile.bio }}</p>
		</div>
		<span class="since">EST. 2020</span>
	</header>
</template>

<style scoped>
.profile-header {
	position: relative;
	display: flex;
	align-items: center;
	gap: 22px;
	padding-bottom: 38px;
	border-bottom: 1px solid var(--accent);
}

.avatar-wrap {
	position: relative;
	flex: 0 0 104px;
}

.avatar {
	position: relative;
	z-index: 1;
	display: block;
	width: 104px;
	height: 104px;
	border: 1px solid var(--highlight);
	border-radius: 50%;
	object-fit: cover;
	padding: 4px;
	transition: transform .35s ease, box-shadow .35s ease, border-color .35s ease;
}

.avatar-wrap:hover .avatar {
	border-color: var(--text);
	box-shadow: 0 0 0 5px rgba(255, 79, 129, .16), 0 10px 24px rgba(193, 18, 63, .35);
}

.avatar-wrap.is-animating .avatar {
	animation: avatar-elastic 1.35s 1 both;
}

.avatar-shine {
	position: absolute;
	inset: 5px;
	overflow: hidden;
	border-radius: 50%;
	pointer-events: none;
}

.avatar-shine::after {
	position: absolute;
	top: -30%;
	left: -75%;
	width: 35%;
	height: 160%;
	background: linear-gradient(90deg, transparent, rgba(255, 241, 244, .85), transparent);
	content: '';
	opacity: 0;
	transform: rotate(25deg);
}

.avatar-wrap.is-animating .avatar-shine::after {
	animation: avatar-shine 1.35s ease-out 1;
}

.kicker,
.handle,
.since {
	color: #e8a9b8;
	font: 500 10px 'DM Mono', monospace;
	letter-spacing: .03em;
}

.kicker {
	margin: 0 0 6px;
	color: var(--highlight);
}

h1 {
	position: relative;
	display: inline-block;
	margin: 0;
	font-size: clamp(36px, 8vw, 64px);
	letter-spacing: .04em;
	line-height: .95;
	transition: transform .35s ease;
	transform-origin: left center;
}

.wordmark {
	position: relative;
	z-index: 1;
	display: inline-block;
	color: var(--text);
}

.wordmark::after {
	position: absolute;
	inset: 0;
	color: transparent;
	content: attr(data-text);
	background: linear-gradient(105deg, transparent 42%, rgba(252, 1, 55, 0.98) 49%, rgba(252, 1, 55, 0.98) 51%, transparent 58%);
	background-size: 280% 100%;
	background-position: 140% 0;
	-webkit-background-clip: text;
	background-clip: text;
	opacity: 0;
	pointer-events: none;
}

.profile-copy:hover .wordmark::after {
	animation: wordmark-streak .85s ease-out 1;
}

.profile-copy:hover h1 {
	transform: scale(1.08);
}

.handle {
	margin: 8px 0 8px;
}

.bio {
	margin: 0;
	color: var(--text);
	font-size: 14px;
}

.since {
	position: absolute;
	top: 4px;
	right: 0;
}

@media (max-width: 520px) {
	.profile-header {
		align-items: flex-start;
		gap: 16px;
	}

	.avatar-wrap,
	.avatar {
		width: 78px;
		height: 78px;
		flex-basis: 78px;
	}

	.since {
		display: none;
	}

	.bio {
		max-width: 190px;
		line-height: 1.45;
	}
}

@keyframes avatar-elastic {
	0% {
		transform: scale(1);
	}

	70% {
		transform: scale(1.08);
	}

	100% {
		transform: scale(1);
	}
}

@keyframes avatar-shine {
	0% {
		left: -75%;
		opacity: 0;
	}

	15% {
		opacity: 1;
	}

	70%,
	100% {
		left: 145%;
		opacity: 0;
	}
}

@keyframes wordmark-streak {
	0% {
		background-position: 140% 0;
		opacity: 0;
	}

	12% {
		opacity: 1;
	}

	88% {
		opacity: 1;
	}

	100% {
		background-position: -40% 0;
		opacity: 0;
	}
}

@media (prefers-reduced-motion: reduce) {
	.avatar,
	h1,
	.wordmark,
	.wordmark::after,
	.avatar-shine::after {
		transition: none;
		animation: none !important;
	}

	.avatar-wrap:hover .avatar,
	.profile-copy:hover h1 {
		transform: none;
	}
}
</style>

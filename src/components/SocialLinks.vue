<script setup>
import { ref } from 'vue'

defineProps({ links: { type: Array, required: true } })

const discordRevealed = ref(false)

// Line icons drawn on a 24×24 grid. They use currentColor, so they pick up the theme colours from CSS.
const icons = {
	Instagram: {
		strokes: [
			'<rect x="3.5" y="3.5" width="17" height="17" rx="5" />',
			'<circle cx="12" cy="12" r="3.8" />'
		],
		fills: ['<circle cx="17.2" cy="6.8" r="1.1" />']
	},
	TikTok: {
		strokes: [
			'<path d="M14 3.5v11a3.5 3.5 0 1 1-3.5-3.5" />',
			'<path d="M14 3.5c.3 2.6 2.2 4.6 5 4.9" />'
		],
		fills: []
	},
	YouTube: {
		strokes: ['<rect x="2.5" y="5.5" width="19" height="13" rx="4" />'],
		fills: ['<path d="M10 9.2v5.6l4.8-2.8z" />']
	},
	Twitch: {
		strokes: [
			'<path d="M5.5 3.5 4 7v12h4.5v2.5L11 19h3.5l6-6V3.5z" />',
			'<path d="M11 7.5v4M15.5 7.5v4" />'
		],
		fills: []
	},
	Discord: {
		strokes: [
			'<path d="M8.6 5.6a15 15 0 0 0-3 .9C3.7 9.3 3 12.6 3.2 16c1.3 1.1 2.7 1.8 4.3 2.3l1-1.6m6.9-11.1a15 15 0 0 1 3 .9c1.9 2.8 2.6 6.1 2.4 9.5-1.3 1.1-2.7 1.8-4.3 2.3l-1-1.6M7.5 16.4c2.9 1.2 6.1 1.2 9 0M8.6 7.6a12 12 0 0 1 6.8 0" />'
		],
		fills: [
			'<circle cx="9.3" cy="12.4" r="1.3" />',
			'<circle cx="14.7" cy="12.4" r="1.3" />'
		]
	}
}

const iconMarkup = (label) => {
	const icon = icons[label]
	if (!icon) return ''
	return `<g fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">${icon.strokes.join('')}</g><g fill="currentColor">${icon.fills.join('')}</g>`
}

const handleLinkClick = (event, link) => {
	if (link.label !== 'Discord') return
	event.preventDefault()
	discordRevealed.value = !discordRevealed.value
}
</script>

<template>
	<nav class="social-links" aria-label="Social links">
		<a v-for="link in links" :key="link.label" :href="link.label === 'Discord' ? undefined : link.url" target="_blank" rel="noopener noreferrer" class="social-link" @click="handleLinkClick($event, link)">
			<svg v-if="icons[link.label]" class="social-icon" viewBox="0 0 24 24" aria-hidden="true" v-html="iconMarkup(link.label)"></svg>
			<span v-else class="social-short">{{ link.short }}</span>
			<Transition name="discord-label" mode="out-in">
				<span v-if="link.label !== 'Discord' || !discordRevealed" key="discord" class="social-label">{{ link.label }}</span>
				<span v-else key="username" class="social-label">moshumanzu</span>
			</Transition>
			<span class="arrow">↗</span>
		</a>
	</nav>
</template>

<style scoped>
.social-links {
	display: flex;
	flex-wrap: wrap;
	gap: 8px;
	padding: 20px 0 4px;
}

.social-link {
	display: inline-flex;
	align-items: center;
	gap: 7px;
	padding: 9px 12px;
	border: 1px solid var(--accent);
	border-radius: 3px;
	color: var(--text);
	font-size: 12px;
	cursor: pointer;
	transition: border-color .2s, color .2s, transform .2s;
}

.social-link:hover {
	border-color: var(--highlight);
	color: var(--text);
	transform: translateY(-2px);
}

.social-icon,
.social-short {
	width: 17px;
	height: 17px;
	flex: 0 0 17px;
}

.social-icon {
	color: var(--highlight);
	transition: color .2s, transform .2s;
}

.social-link:hover .social-icon {
	color: var(--text);
	transform: scale(1.1);
}

.social-short {
	display: grid;
	place-items: center;
	color: var(--highlight);
	font: 500 9px 'DM Mono', monospace;
}

.arrow {
	color: #e8a9b8;
	font-size: 15px;
}

.social-label {
	display: inline-block;
}

.discord-label-enter-active,
.discord-label-leave-active {
	transition: opacity .2s ease, transform .2s ease;
}

.discord-label-enter-from {
	opacity: 0;
	transform: translateY(4px);
}

.discord-label-leave-to {
	opacity: 0;
	transform: translateY(-4px);
}

@media (prefers-reduced-motion: reduce) {
	.social-link,
	.social-icon {
		transition: color .2s, border-color .2s;
	}

	.social-link:hover,
	.social-link:hover .social-icon {
		transform: none;
	}
}
</style>

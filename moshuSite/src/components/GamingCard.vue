<script setup>
defineProps({ game: { type: Object, required: true } })
</script>

<template>
	<article class="gaming-card" :style="{ '--card-image': `url(${game.background})` }">
		<div class="shade"></div><div class="card-content"><span class="card-index">NOW PLAYING</span><h3>{{ game.name }}</h3><dl><template v-for="item in game.information" :key="item[0]"><dt>{{ item[0] }}</dt><dd>{{ item[1] }}</dd></template></dl><a v-if="game.button" class="profile-link" :href="game.button.url" target="_blank" rel="noopener noreferrer">{{ game.button.text }} <span>↗</span></a></div>
	</article>
</template>

<style scoped>
.gaming-card {
	position: relative;
	min-height: 220px;
	overflow: hidden;
	background-image: var(--card-image);
	background-position: center;
	background-size: cover;
}

.shade {
	position: absolute;
	inset: 0;
	background: linear-gradient(0deg, rgba(12,13,13,.96), rgba(12,13,13,.12) 84%);
}

.card-content {
	position: absolute;
	right: 18px;
	bottom: 16px;
	left: 18px;
}

.card-index {
	color: var(--highlight);
	font: 500 9px 'DM Mono', monospace;
}

h3 {
	margin: 5px 0 10px;
	font-size: 21px;
}

dl {
	display: flex;
	gap: 16px;
	margin: 0 0 13px;
}

dt {
	color: #e8a9b8;
	font: 500 9px 'DM Mono', monospace;
	text-transform: uppercase;
}

dd {
	margin: 2px 0 0;
	color: var(--text);
	font-size: 12px;
}

dl > template + template {
	margin-left: 3px;
}

.profile-link {
	display: inline-flex;
	gap: 6px;
	color: var(--highlight);
	font-size: 12px;
}

.profile-link:hover {
	color: var(--text);
}

.profile-link span {
	font-size: 15px;
}
</style>

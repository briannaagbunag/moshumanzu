<script setup>
defineProps({ creator: { type: Object, required: true } })
</script>

<template>
	<article class="creator-card" :style="{ '--card-image': `url(${creator.background})` }">
		<div class="shade"></div><div class="card-content"><span class="card-index">BRAND PARTNER</span><h3>{{ creator.name }}</h3><div class="links"><a v-for="link in creator.links" :key="link.text" :href="link.url" target="_blank" rel="noopener noreferrer">{{ link.text }} <span>↗</span></a></div></div>
	</article>
</template>

<style scoped>
.creator-card {
	position: relative;
	min-height: 198px;
	overflow: hidden;
	background-image: var(--card-image);
	background-position: center;
	background-size: cover;
}

.shade {
	position: absolute;
	inset: 0;
	background: linear-gradient(0deg, rgba(14,14,13,.94), rgba(14,14,13,.08) 80%);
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
	margin: 5px 0 12px;
	font-size: 23px;
}

.links {
	display: grid;
	gap: 5px;
}

.links a {
	display: flex;
	justify-content: space-between;
	color: #e6e0d7;
	font-size: 12px;
}

.links a:hover {
	color: var(--highlight);
}

.links span {
	color: var(--highlight);
	font-size: 15px;
}
</style>

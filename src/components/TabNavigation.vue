<script setup>
defineProps({ activeTab: { type: String, required: true } })
defineEmits(['change'])
</script>

<template>
	<div class="tabs" role="tablist" aria-label="Content categories">
		<button :class="{ active: activeTab === 'beauty' }" role="tab" :aria-selected="activeTab === 'beauty'" @click="$emit('change', 'beauty')"><span>01</span> Beauty</button>
		<button :class="{ active: activeTab === 'gaming' }" role="tab" :aria-selected="activeTab === 'gaming'" @click="$emit('change', 'gaming')"><span>02</span> Gaming</button>
	</div>
</template>

<style scoped>
.tabs {
	display: flex;
	gap: 26px;
	margin-top: 42px;
	border-bottom: 1px solid var(--accent);
}

button {
	position: relative;
	padding: 0 0 13px;
	border: 0;
	background: transparent;
	color: #e8a9b8;
	cursor: pointer;
	font-size: 13px;
}

button span {
	margin-right: 7px;
	color: var(--accent);
	font: 500 10px 'DM Mono', monospace;
}

button.active {
	color: var(--text);
}

button.active::after {
	position: absolute;
	right: 0;
	bottom: -1px;
	left: 0;
	height: 2px;
	background: var(--highlight);
	content: '';
}
</style>

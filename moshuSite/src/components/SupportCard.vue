<script setup>
import { onBeforeUnmount, ref } from 'vue'

defineProps({ image: { type: String, required: true } })

const isQrOpen = ref(false)

const closeQr = () => {
	isQrOpen.value = false
}

const handleKeydown = (event) => {
	if (event.key === 'Escape') closeModal()
}

const openQr = () => {
	isQrOpen.value = true
	document.addEventListener('keydown', handleKeydown)
}

const closeModal = () => {
	closeQr()
	document.removeEventListener('keydown', handleKeydown)
}

onBeforeUnmount(() => {
	document.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
	<section class="support-card">
		<div class="qr-frame"><img :src="image" alt="QR code for supporting MOSHU" /></div>
		<div class="support-copy"><span class="label">NAMAMASKO PO!</span><strong>Send a little love</strong><p>Scan the QR code if you would like to support my work.</p><button type="button" class="qr-button" @click="openQr">Scan QR <span aria-hidden="true">↗</span></button></div>
		<span class="support-mark" aria-hidden="true">♡</span>
	</section>

	<Transition name="qr-modal">
		<div v-if="isQrOpen" class="qr-modal" role="dialog" aria-modal="true" aria-labelledby="qr-title" @click.self="closeModal">
			<div class="qr-dialog">
				<button type="button" class="close-button" aria-label="Close enlarged QR code" @click="closeModal">×</button>
				<span class="label">SUPPORT MOSHU</span>
				<h2 id="qr-title">Scan to send a little love</h2>
				<div class="large-qr-frame"><img :src="image" alt="Enlarged QR code for supporting MOSHU" /></div>
				<p>Thank you for supporting my work.</p>
			</div>
		</div>
	</Transition>
</template>

<style scoped>
.support-card {
	display: flex;
	align-items: center;
	gap: 16px;
	min-height: 106px;
	margin-top: 25px;
	padding: 12px 18px 12px 12px;
	overflow: hidden;
	border: 1px solid var(--accent);
	background: var(--card);
}

.qr-frame {
	flex: 0 0 80px;
	display: grid;
	place-items: center;
	width: 80px;
	height: 80px;
	padding: 5px;
	background: var(--text);
}

.qr-frame img {
	display: block;
	width: 100%;
	height: 100%;
	object-fit: contain;
}

.support-copy {
	display: grid;
	gap: 5px;
}

.label {
	color: var(--highlight);
	font: 500 9px 'DM Mono', monospace;
}

strong {
	font-size: 16px;
}

.support-card p {
	margin: 0;
	color: #e8a9b8;
	font-size: 12px;
	line-height: 1.4;
}

.qr-button {
	width: fit-content;
	margin-top: 4px;
	padding: 6px 9px;
	border: 1px solid var(--highlight);
	background: transparent;
	color: var(--text);
	cursor: pointer;
	font-size: 11px;
}

.qr-button:hover {
	background: var(--highlight);
	color: var(--background);
}

.qr-button span {
	margin-left: 4px;
}

.support-mark {
	margin-left: auto;
	color: var(--highlight);
	font-size: 25px;
}

.qr-modal {
	position: fixed;
	inset: 0;
	z-index: 10;
	display: grid;
	place-items: center;
	padding: 20px;
	background: rgba(22, 10, 13, .88);
}

.qr-dialog {
	position: relative;
	display: grid;
	justify-items: center;
	width: min(100%, 410px);
	padding: 34px 28px 28px;
	border: 1px solid var(--highlight);
	background: var(--card);
	text-align: center;
	box-shadow: 0 18px 60px rgba(0, 0, 0, .45);
}

.close-button {
	position: absolute;
	top: 9px;
	right: 12px;
	border: 0;
	background: transparent;
	color: var(--text);
	cursor: pointer;
	font-size: 27px;
	line-height: 1;
}

.close-button:hover {
	color: var(--highlight);
}

.qr-dialog h2 {
	margin: 8px 0 20px;
	color: var(--text);
	font-size: 22px;
}

.large-qr-frame {
	width: min(72vw, 290px);
	height: min(72vw, 290px);
	padding: 12px;
	background: var(--text);
}

.large-qr-frame img {
	display: block;
	width: 100%;
	height: 100%;
	object-fit: contain;
}

.qr-dialog p {
	margin: 16px 0 0;
	color: #e8a9b8;
	font-size: 12px;
}

.qr-modal-enter-active,
.qr-modal-leave-active {
	transition: opacity .2s ease;
}

.qr-modal-enter-from,
.qr-modal-leave-to {
	opacity: 0;
}

@media (max-width: 440px) {
	.support-card {
		align-items: flex-start;
	}

	.qr-frame {
		flex-basis: 68px;
		width: 68px;
		height: 68px;
	}

	.support-card p {
		max-width: 190px;
	}

	.support-mark {
		display: none;
	}
}
</style>

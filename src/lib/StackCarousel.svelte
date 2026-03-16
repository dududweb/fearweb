<script>
	import { onMount } from 'svelte';
	import { spring } from 'svelte/motion';

	let {
		images = [
			'https://picsum.photos/id/10/800/600',
			'https://picsum.photos/id/20/800/600',
			'https://picsum.photos/id/30/800/600',
			'https://picsum.photos/id/40/800/600',
			'https://picsum.photos/id/50/800/600'
		]
	} = $props();

	// 애니메이션 설정값
	const gap = 60;
	const tilt = 15;
	const depth = 60;

	// 현재 중앙에 올 카드의 인덱스
	let currentIndex = $state(0);

	// 물리 효과 설정
	let springPos = spring(0, {
		stiffness: 0.1,
		damping: 0.6
	});

	// 무한 루프 타이머
	onMount(() => {
		const interval = setInterval(() => {
			currentIndex = (currentIndex + 1) % images.length;
			springPos.set(currentIndex);
		}, 3000); // 3초마다 전환
		return () => clearInterval(interval);
	});

	// 각 카드의 스타일 계산 (Svelte 5 룬 활용)
	function getCardStyle(i, currentPos, total) {
		// 상대적 위치 계산 (중앙으로부터 얼마나 떨어져 있는지)
		let diff = i - currentPos;

		// 무한 루프를 위한 거리 보정
		if (diff > total / 2) diff -= total;
		if (diff < -total / 2) diff += total;

		const translateX = diff * gap;
		const rotateY = diff * -tilt;
		const translateZ = Math.abs(diff) * -depth;
		const zIndex = Math.round(total - Math.abs(diff) * 10);
		const opacity = 1 - Math.abs(diff) * 0.3;

		return `
			transform: translateX(${translateX}px) rotateY(${rotateY}deg) translateZ(${translateZ}px);
			z-index: ${zIndex};
			opacity: ${opacity};
		`;
	}
</script>

<div class="container">
	<div class="wrapper">
		<div class="rotating-cards">
			{#each images as img, i}
				<div class="card-el" style={getCardStyle(i, $springPos, images.length)}>
					<div class="img-inner" style:background-image="url({img})"></div>
				</div>
			{/each}
		</div>
		<div class="txt">
			<h4>Svelte 5 powered card stack rotator</h4>
		</div>
	</div>
</div>

<style>
	.container {
		display: flex;
		justify-content: center;
		align-items: center;
		height: 100vh;
		background: #e6e6e6;
		overflow: hidden;
	}

	.wrapper {
		width: 300px;
		height: 400px;
		perspective: 1000px;
		position: relative;
	}

	.rotating-cards {
		width: 100%;
		height: 100%;
		transform-style: preserve-3d;
		position: relative;
	}

	.card-el {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		border-radius: 20px;
		overflow: hidden;
		box-shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.3);
		transition: opacity 0.3s ease;
		background: #fff;
	}

	.img-inner {
		width: 120%; /* 원본의 offset 효과 */
		height: 120%;
		margin-left: -10%;
		margin-top: -10%;
		background-size: cover;
		background-position: center;
	}

	.txt {
		margin-top: 40px;
		text-align: center;
		font-family: sans-serif;
		color: #666;
	}
</style>

<script>
	const images = Object.values(
		import.meta.glob('$lib/assets/archive/*.{jpg,png,webp,avif}', {
			eager: true,
			import: 'default'
		})
	);

	let items = $state(
		images.map((src, i) => ({
			id: i + 1,
			src,
			name: `ITEM ${String(i + 1).padStart(2, '0')}`
		}))
	);

	let hoveredItem = $state(items[0]);
	let rotation = $state(0);

	let isDragging = $state(false);
	let isHovering = $state(false);

	let startX = 0;

	const radius = 400;
	const angleStep = 360 / items.length;

	function updatePreview() {
		if (isHovering) return;

		let index = Math.round((-rotation % 360) / angleStep);

		if (index < 0) index += items.length;

		hoveredItem = items[index % items.length];
	}

	function handleWheel(e) {
		if (e.cancelable) e.preventDefault();

		rotation -= e.deltaY * 0.02;

		updatePreview();
	}

	function onPointerDown(e) {
		isDragging = true;
		startX = e.clientX;
		e.currentTarget.setPointerCapture(e.pointerId);
	}

	function onPointerMove(e) {
		if (!isDragging) return;

		const delta = e.clientX - startX;

		rotation += delta * 0.1;
		startX = e.clientX;

		updatePreview();
	}

	function onPointerUp() {
		isDragging = false;
	}

	function handleHover(item) {
		isHovering = true;
		hoveredItem = item;
	}

	function handleLeave() {
		isHovering = false;
		updatePreview();
	}
</script>

<main
	class="archive-container"
	onwheel={handleWheel}
	onpointerdown={onPointerDown}
	onpointermove={onPointerMove}
	onpointerup={onPointerUp}
>
	<div class="preview-section">
		<div class="preview-card">
			<img src={hoveredItem.src} alt={hoveredItem.name} />
		</div>
		<div class="preview-info">
			<span class="label">{hoveredItem.name}</span>
		</div>
	</div>

	<section class="stage no-drag">
		<div
			class="carousel-track"
			style="transform: rotateX(-15deg) rotateY({rotation}deg) translateY(100px); transition: {isDragging
				? 'none'
				: 'transform 0.6s cubic-bezier(0.1, 0, 0.3, 1)'};"
		>
			<div class="red-line-circle"></div>
			{#each items as item, i (item.id)}
				<div
					class="card"
					style="transform: rotateY({i * angleStep}deg) translateZ({radius}px) rotateY(90deg);"
				>
					<div class="card-inner" onmouseenter={() => handleHover(item)} onmouseleave={handleLeave}>
						<img src={item.src} alt={item.name} loading="lazy" draggable="false" />
					</div>
				</div>
			{/each}
		</div>
	</section>
</main>

<style>
	.red-line-circle {
		position: absolute;
		top: 50%;
		left: 50%;
		/* 반지름(radius)이 400이면 너비/높이는 800 */
		width: 800px;
		height: 800px;
		border: 5px solid red; /* 빨간 실선 */
		border-radius: 50%;

		/* 카드가 서 있는 평면(바닥면)에 눕히기 위해 X축 90도 회전 */
		/* 카드 높이의 중간에 걸치게끔 TY 값을 조정하세요 */
		transform: translate(-50%, -50%) rotateX(90deg) translateZ(0px);

		pointer-events: none; /* 마우스 이벤트 방해 금지 */
		transform-style: preserve-3d;
	}

	.no-drag {
		-webkit-user-select: none; /* 사파리 브라우저용 */
		-ms-user-select: none; /* 인터넷 익스플로러용 */
		user-select: none; /* 표준 설정 */
	}
	:global(body) {
		margin: 0;
		overflow: hidden;
		touch-action: none;
	}

	.archive-container {
		width: 100vw;
		height: 100vh;
		position: relative;
		cursor: grab;
	}

	.archive-container:active {
		cursor: grabbing;
	}

	.preview-section {
		position: absolute;
		top: 28%;
		left: 50%;
		transform: translateX(-50%);
		z-index: 100;
	}

	.preview-card {
		width: 350px;
		height: 300px;
		/* border-radius: 8px; */
		overflow: hidden;
		object-fit: cover;
		/* box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15); */
	}

	.preview-card img {
		width: 100%;
		height: 100%;
		object-fit: contain;
		pointer-events: none;
	}
	.label {
		font-size: 14px;
		color: #000;
		display: block;
		margin-top: 10px;
	}

	.stage {
		width: 100%;
		height: 80%;
		display: flex;
		justify-content: center;
		align-items: center;
		perspective: 1500px; /* 원근감을 좀 더 깊게 변경 */
	}

	.carousel-track {
		position: relative;
		width: 100px;
		height: 150px;
		transform-style: preserve-3d;
		will-change: transform;
	}

	.card {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		transform-style: preserve-3d;
	}

	.card-inner {
		width: 100%;
		height: 50%;
		object-fit: cover;
		border-radius: 4px;
		overflow: hidden;
		background: #000;
		box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
		transition: transform 0.4s ease;
		cursor: pointer;
	}

	/* 호버 시 카드가 나를 향해 튀어나오는 효과 */
	.card-inner:hover {
		transform: scale(1.2) translateX(-60px); /* 중심축 기준이라 X축 이동이 필요할 수 있음 */
		z-index: 10;
	}

	.card img {
		pointer-events: none;
		width: 100%;
		height: 100%;
		opacity: 0.9;
	}

	.card-inner:hover img {
		opacity: 1;
	}
</style>

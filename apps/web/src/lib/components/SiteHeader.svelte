<script lang="ts">
	let { active = false }: { active?: boolean } = $props();
</script>

<header class="topbar">
	<a class="wordmark" href="/" aria-label="그리뭉 홈">그리뭉</a>
	<nav class="main-nav" aria-label="주 메뉴">
		<a href="/" class:active>프로젝트</a>
	</nav>
	<a class="feedback" href="/contact">의견 보내기</a>
	<a class="launcher" href="/" aria-label="모든 프로젝트 열기">
		<span class="launcher-grid" aria-hidden="true">
			<img src="/icons/top-left-tile.svg" alt="" />
			<img src="/icons/top-right-sparkle.svg" alt="" />
			<img src="/icons/top-left-tile.svg" alt="" />
			<img src="/icons/top-left-tile.svg" alt="" />
		</span>
	</a>
</header>

<style>
	.topbar { height: 70px; flex: 0 0 70px; display: flex; align-items: center; gap: 44px; padding: 0 max(5.56vw, 32px); border-bottom: 1px solid #dfebf3; background: #fff; }
	.wordmark { color: #243e52; font: 30px/1.4 var(--font-brand); white-space: nowrap; }
	.main-nav { flex: 1; display: flex; align-items: center; }
	.main-nav a { color: #647d90; font-size: 14px; font-weight: 500; line-height: 1.5; }
	.main-nav a.active { color: #137eb1; font-weight: 700; }
	.feedback { color: #647d90; font-size: 13px; white-space: nowrap; }
	.feedback:hover, .main-nav a:hover { color: #137eb1; }
	.launcher { width: 44px; height: 40px; flex: 0 0 44px; display: grid; place-items: center; border: 1px solid #dfebf3; border-radius: 12px; background: #f0f7fc; }
	.launcher-grid { width: 24px; height: 24px; display: grid; grid-template-columns: repeat(2, 1fr); grid-template-rows: repeat(2, 1fr); gap: 2px; }
	.launcher-grid img { width: 10px; height: 10px; object-fit: contain; }
	@media (max-width: 760px) { .topbar { height: 62px; flex-basis: 62px; gap: 22px; padding: 0 20px; } .wordmark { font-size: 26px; } .feedback { margin-left: auto; font-size: 12px; } .launcher { width: 40px; height: 38px; flex-basis: 40px; } }
</style>

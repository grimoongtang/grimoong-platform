<script lang="ts">
	import { tick } from 'svelte';
	import { fly } from 'svelte/transition';

	let { active = false }: { active?: boolean } = $props();
	let isServicesOpen = $state(false);
	let closeButton = $state<HTMLButtonElement>();
	let servicesButton = $state<HTMLButtonElement>();
	let servicePopover = $state<HTMLDivElement>();

	const projects = [
		{ name: '지금 우리 한국은', domain: 'now-korea.grimoong.com', category: '뉴스·콘텐츠', icon: '/icons/news.svg', url: 'https://now-korea.grimoong.com' },
		{ name: '이미지 크기조절', domain: 'image-resizer.grimoong.com', category: '이미지·유틸', icon: '/icons/image.svg', url: 'https://image-resizer.grimoong.com' },
		{ name: '동네 한 바퀴', domain: 'mallangdor.grimoong.com', category: '일상·취향', icon: '/icons/map.svg', url: 'https://mallangdor.grimoong.com' }
	];

	async function openServices() {
		isServicesOpen = true;
		await tick();
		closeButton?.focus();
	}

	function closeServices(restoreFocus = true) {
		isServicesOpen = false;
		if (restoreFocus) servicesButton?.focus();
	}

	function toggleServices() {
		if (isServicesOpen) closeServices(false);
		else void openServices();
	}

	function handleKeydown(event: KeyboardEvent) {
		if (isServicesOpen && event.key === 'Escape') closeServices();
	}

	function handleOutsideClick(event: MouseEvent) {
		if (!isServicesOpen || !(event.target instanceof Node)) return;
		if (servicePopover?.contains(event.target) || servicesButton?.contains(event.target)) return;
		closeServices(false);
	}
</script>

<svelte:window onclick={handleOutsideClick} onkeydown={handleKeydown} />

<header class="topbar">
	<a class="wordmark" href="/" aria-label="그리뭉 홈">그리뭉</a>
	<nav class="main-nav" aria-label="주 메뉴">
		<a href="/" class:active>프로젝트</a>
	</nav>
	<a class="feedback" href="/contact">의견 보내기</a>
	<div class="launcher-wrap">
		<button
			bind:this={servicesButton}
			class="launcher"
			type="button"
			aria-label="그리뭉 프로젝트 열기"
			aria-haspopup="dialog"
			aria-expanded={isServicesOpen}
			onclick={toggleServices}
		>
			<span class="launcher-grid" aria-hidden="true">
				<img src="/icons/top-left-tile.svg" alt="" />
				<img src="/icons/top-right-sparkle.svg" alt="" />
				<img src="/icons/top-left-tile.svg" alt="" />
				<img src="/icons/top-left-tile.svg" alt="" />
			</span>
		</button>
		{#if isServicesOpen}
			<div class="service-menu" bind:this={servicePopover}>
				<div
					class="service-dialog"
					role="dialog"
					aria-modal="false"
					aria-labelledby="services-title"
					aria-describedby="services-description"
					transition:fly={{ y: -6, duration: 160, opacity: 0 }}
				>
					<div class="dialog-heading">
						<div>
							<h2 id="services-title">그리뭉의 프로젝트</h2>
							<p id="services-description">관심 있는 프로젝트를 골라 둘러보세요.</p>
						</div>
						<button bind:this={closeButton} class="dialog-close" type="button" aria-label="팝업 닫기" onclick={() => closeServices()}>
							<svg aria-hidden="true" viewBox="0 0 24 24" fill="none"><path d="m6 6 12 12M18 6 6 18" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" /></svg>
						</button>
					</div>
					<div class="dialog-divider"></div>
					<p class="dialog-section-label">모든 프로젝트</p>
					<div class="service-list">
						{#each projects as project (project.domain)}
							<a class="service-card" href={project.url} target="_blank" rel="noreferrer" onclick={() => closeServices(false)}>
								<span class="service-icon" aria-hidden="true"><img src={project.icon} alt="" /></span>
								<span class="service-copy"><strong>{project.name}</strong><span>{project.domain}</span></span>
								<span class="service-category">{project.category}</span>
							</a>
						{/each}
					</div>
				</div>
			</div>
		{/if}
	</div>
</header>

<style>
	.topbar { height: 70px; flex: 0 0 70px; display: flex; align-items: center; gap: 44px; padding: 0 max(5.56vw, 32px); border-bottom: 1px solid #dfebf3; background: #fff; }
	.wordmark { color: #243e52; font: 30px/1.4 var(--font-brand); white-space: nowrap; }
	.main-nav { flex: 1; display: flex; align-items: center; }
	.main-nav a { color: #647d90; font-size: 14px; font-weight: 500; line-height: 1.5; }
	.main-nav a.active { color: #137eb1; font-weight: 700; }
	.feedback { color: #647d90; font-size: 13px; white-space: nowrap; }
	.feedback:hover, .main-nav a:hover { color: #137eb1; }
	.launcher-wrap { position: relative; }
	.launcher { width: 44px; height: 40px; flex: 0 0 44px; display: grid; place-items: center; padding: 0; border: 1px solid #dfebf3; border-radius: 12px; background: #f0f7fc; cursor: pointer; transition: background-color 150ms ease, transform 150ms ease; }
	.launcher:hover { background: #e7f5fe; transform: translateY(-1px); }
	.launcher-grid { width: 24px; height: 24px; display: grid; grid-template-columns: repeat(2, 1fr); grid-template-rows: repeat(2, 1fr); gap: 2px; }
	.launcher-grid img { width: 10px; height: 10px; object-fit: contain; }
	.service-menu { position: absolute; top: calc(100% + 12px); right: 0; z-index: 30; width: min(392px, calc(100vw - 32px)); }
	.service-dialog { width: 100%; padding: 22px 24px 24px; border: 1px solid #dfebf3; border-radius: 18px; background: #fff; box-shadow: 0 16px 40px rgb(36 62 82 / 18%); }
	.dialog-heading { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; }
	.dialog-heading h2 { margin: 0; color: #243e52; font-family: var(--font-brand); font-size: 23px; font-weight: 400; line-height: 32px; }
	.dialog-heading p { margin: 6px 0 0; color: #647d90; font-size: 13px; line-height: 20px; }
	.dialog-close { width: 32px; height: 32px; flex: 0 0 32px; margin-top: -2px; padding: 5px; border: 0; border-radius: 9px; background: #f4f8fb; color: #647d90; cursor: pointer; }
	.dialog-close svg { width: 22px; height: 22px; }
	.dialog-close:hover { background: #e7f5fe; color: #137eb1; }
	.dialog-divider { height: 1px; margin: 20px 0 16px; background: #dfebf3; }
	.dialog-section-label { margin: 0 0 12px; color: #647d90; font-size: 13px; }
	.service-list { display: grid; gap: 9px; }
	.service-card { min-width: 0; min-height: 70px; padding: 12px; border: 1px solid #dceaf3; border-radius: 13px; background: #f8fbfd; display: flex; align-items: center; gap: 11px; transition: border-color 150ms ease, transform 150ms ease, background-color 150ms ease; }
	.service-card:hover { border-color: #a8d6ef; background: #eff8fe; transform: translateY(-1px); }
	.service-icon { width: 38px; height: 38px; flex: 0 0 38px; border-radius: 10px; background: #e0f2fc; color: #137eb1; display: grid; place-items: center; }
	.service-icon img { width: 22px; height: 22px; object-fit: contain; }
	.service-copy { min-width: 0; display: grid; gap: 4px; }
	.service-copy strong { overflow: hidden; color: #243e52; font-size: 13px; text-overflow: ellipsis; white-space: nowrap; }
	.service-copy span { overflow: hidden; color: #647d90; font: 10px/15px var(--font-ui); text-overflow: ellipsis; white-space: nowrap; }
	.service-category { margin-left: auto; padding: 4px 8px; border-radius: 999px; background: #eaf3f8; color: #526b7d; font-size: 10px; white-space: nowrap; }
	@media (max-width: 760px) {
		.topbar { height: 62px; flex-basis: 62px; gap: 22px; padding: 0 20px; }
		.wordmark { font-size: 26px; }
		.feedback { margin-left: auto; font-size: 12px; }
		.launcher { width: 40px; height: 38px; flex-basis: 40px; }
		.service-dialog { padding: 20px; }
	}
	@media (prefers-reduced-motion: reduce) { .launcher, .service-card { transition: none; } }
</style>

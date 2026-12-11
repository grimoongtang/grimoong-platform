<script lang="ts">
	import SiteFooter from '#lib/components/SiteFooter.svelte';
	import SiteHeader from '#lib/components/SiteHeader.svelte';
	type Category = '전체' | '뉴스·콘텐츠' | '일상·취향' | '이미지·유틸';
	type Project = {
		name: string;
		domain: string;
		category: Exclude<Category, '전체'>;
		icon: string;
		tint: string;
		url: string;
	};

	const categories: Category[] = ['전체', '뉴스·콘텐츠', '일상·취향', '이미지·유틸'];
	const projects: Project[] = [
		{
			name: '지금 우리 한국은',
			domain: 'now-korea.grimoong.com',
			category: '뉴스·콘텐츠',
			icon: '/icons/news.svg',
			tint: 'blue',
			url: 'https://now-korea.grimoong.com'
		},
		{
			name: '이미지 크기조절',
			domain: 'image-resizer.grimoong.com',
			category: '이미지·유틸',
			icon: '/icons/image.svg',
			tint: 'purple',
			url: 'https://image-resizer.grimoong.com'
		},
		{
			name: '동네 한 바퀴',
			domain: 'mallangdor.grimoong.com',
			category: '일상·취향',
			icon: '/icons/map.svg',
			tint: 'green',
			url: 'https://mallangdor.grimoong.com'
		}
	];

	let selectedCategory = $state<Category>('전체');
	let searchQuery = $state('');
	let searchInput: HTMLInputElement;
	let filteredProjects = $derived(
		projects.filter((project) => {
			const matchesCategory = selectedCategory === '전체' || project.category === selectedCategory;
			const query = searchQuery.trim().toLocaleLowerCase();
			const matchesQuery = !query || `${project.name} ${project.domain}`.toLocaleLowerCase().includes(query);
			return matchesCategory && matchesQuery;
		})
	);
</script>

<svelte:head>
	<title>그리뭉 — 프로젝트 허브</title>
	<meta name="description" content="개성있는 프로젝트들이 뭉탱이로 있습니다." />
</svelte:head>

<div class="page-shell">
	<SiteHeader active />

	<main>
		<section class="hero" aria-labelledby="hero-title">
			<p class="eyebrow">다양한 관심사, 새로운 발견</p>
			<h1 id="hero-title">개성있는 프로젝트들이<br />뭉탱이로 있습니다</h1>
			<label class="search-box">
				<img src="/icons/search.svg" alt="" />
				<input
					bind:this={searchInput}
					bind:value={searchQuery}
					aria-label="프로젝트 검색"
					placeholder="관심 있는 프로젝트를 찾아보세요"
					onkeydown={(event) => {
						if (event.key === '/') {
							event.preventDefault();
							searchInput.focus();
						}
					}}
				/>
				<kbd>/</kbd>
			</label>
		</section>

		<section class="directory" aria-label="프로젝트 목록">
			<div class="filters" aria-label="프로젝트 분야">
				{#each categories as category}
					<button
						class:chosen={selectedCategory === category}
						aria-pressed={selectedCategory === category}
						onclick={() => (selectedCategory = category)}>{category}</button
					>
				{/each}
			</div>
			<div class="project-grid">
				{#each filteredProjects as project (project.domain)}
					<a class="project-card" href={project.url} target="_blank" rel="noreferrer">
						<div class="thumbnail" class:blue={project.tint === 'blue'} class:purple={project.tint === 'purple'} class:green={project.tint === 'green'}>
							<span class="project-icon"><img src={project.icon} alt="" /></span>
							<span>프로젝트 이미지</span>
						</div>
						<div class="project-info">
							<span class="arrow"><img src="/icons/arrow.svg" alt="" /></span>
							<span class="domain">{project.domain}</span>
						</div>
					</a>
				{:else}
					<p class="empty-state">검색 결과가 없습니다.</p>
				{/each}
			</div>
		</section>
	</main>

	<section class="about" aria-labelledby="about-title">
		<div class="about-copy">
			<p class="about-eyebrow">ABOUT GRIMOONG</p>
			<h2 id="about-title">그리뭉은 어떤 곳인가요?</h2>
			<p class="about-description">
				그리뭉은 서로 다른 관심사로 만든 웹 프로젝트를 한곳에서 소개하는 프로젝트 허브입니다.
				뉴스와 콘텐츠, 일상과 취향, 이미지 도구처럼 각기 다른 주제의 프로젝트를 둘러보고
				필요한 서비스를 찾아갈 수 있습니다.
			</p>
		</div>
		<div class="about-details">
			<article class="about-item">
				<span class="about-number">01</span>
				<div>
					<h3>관심사별 프로젝트</h3>
					<p>뉴스·콘텐츠, 일상·취향, 이미지·유틸 분야의 프로젝트를 모아 소개합니다.</p>
				</div>
			</article>
			<article class="about-item">
				<span class="about-number">02</span>
				<div>
					<h3>각 프로젝트의 고유한 목적</h3>
					<p>프로젝트마다 별도의 사이트에서 운영되며, 제공하는 기능과 안내는 해당 프로젝트 페이지에서 확인할 수 있습니다.</p>
				</div>
			</article>
			<article class="about-item">
				<span class="about-number">03</span>
				<div>
					<h3>운영 및 문의</h3>
					<p>그리뭉이 운영하며, 사이트와 프로젝트에 관한 의견은 <a href="mailto:issue@grimoong.com">issue@grimoong.com</a>으로 보내주세요.</p>
				</div>
			</article>
		</div>
	</section>

	<SiteFooter />
</div>

<style>
	.page-shell { min-height: 100vh; display: flex; flex-direction: column; background: #f7f9fc; }
	.hero { display: flex; flex-direction: column; align-items: center; gap: 20px; padding: 62px 24px 52px; text-align: center; }
	.eyebrow { margin: 0; padding: 6px 14px; border-radius: 20px; background: #dcf0fb; color: #137eb1; font-size: 12px; font-weight: 500; line-height: 18px; }
	h1 { margin: 0; color: #243e52; font-size: 46px; font-weight: 700; line-height: 1.35; letter-spacing: -1.8px; }
	.search-box { width: min(560px, 100%); height: 56px; display: flex; align-items: center; gap: 12px; padding: 0 16px 0 20px; border: 1px solid #d3e3ef; border-radius: 12px; background: #fff; text-align: left; }
	.search-box > img { width: 20px; height: 20px; }
	.search-box input { width: 100%; min-width: 0; padding: 0; border: 0; outline: 0; color: #243e52; background: transparent; font-size: 14px; }
	.search-box input::placeholder { color: #647d90; opacity: 1; }
	.search-box kbd { padding: 1px 7px; border-radius: 5px; color: #647d90; background: #f0f5f9; font: 500 12px/18px var(--font-ui); }
	.directory { display: flex; flex-direction: column; gap: 24px; padding: 0 max(6.94vw, 32px) 64px; }
	.filters { display: flex; flex-wrap: wrap; gap: 8px; }
	.filters button { padding: 10px 18px; border: 0; border-radius: 10px; background: #fff; color: #647d90; font-size: 13px; font-weight: 500; line-height: 20px; cursor: pointer; transition: background-color 140ms ease, color 140ms ease; }
	.filters button.chosen { background: #243e52; color: #fff; }
	.project-grid { width: min(100%, 1080px); align-self: center; display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
	.project-card { overflow: hidden; min-width: 0; border: 1px solid #d8ddea; border-radius: 26px; background: #fafafd; }
	.thumbnail { height: 225px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 10px; color: #647086; font-size: 11px; line-height: 18px; }
	.thumbnail.blue { background: #eaf0f8; }
	.thumbnail.purple { background: #f0ecf8; }
	.thumbnail.green { background: #eaf3ee; }
	.project-icon { width: 50px; height: 50px; display: grid; place-items: center; border-radius: 13px; background: rgba(255, 255, 255, 0.2); }
	.project-icon img { width: 27px; height: 27px; }
	.project-info { height: 44px; display: flex; align-items: center; gap: 12px; padding: 0 20px; background: #fafafd; }
	.arrow { width: 20px; height: 20px; flex: 0 0 20px; display: grid; place-items: center; border-radius: 50%; background: #e9ecf8; }
	.arrow img { width: 18px; height: 18px; }
	.domain { overflow: hidden; color: #626d83; font: 11px/17px var(--font-ui); text-overflow: ellipsis; white-space: nowrap; }
	.empty-state { grid-column: 1 / -1; margin: 0; padding: 64px 0; color: #647d90; text-align: center; }
	.about { display: grid; grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr); gap: 64px; margin: 0 max(6.94vw, 32px) 88px; padding: 48px; border: 1px solid #d8e5ee; border-radius: 24px; background: #fff; }
	.about-copy { align-self: start; }
	.about-eyebrow { margin: 0 0 12px; color: #137eb1; font: 600 11px/18px var(--font-ui); letter-spacing: 1.1px; }
	.about h2 { margin: 0 0 16px; color: #243e52; font-size: 27px; font-weight: 700; line-height: 1.4; letter-spacing: -0.8px; }
	.about-description { margin: 0; color: #647d90; font-size: 14px; line-height: 1.9; word-break: keep-all; }
	.about-details { display: flex; flex-direction: column; }
	.about-item { display: grid; grid-template-columns: 36px 1fr; gap: 14px; padding: 18px 0; border-bottom: 1px solid #e8eef3; }
	.about-item:first-child { padding-top: 0; }
	.about-item:last-child { padding-bottom: 0; border-bottom: 0; }
	.about-number { color: #137eb1; font: 500 12px/22px var(--font-ui); }
	.about-item h3 { margin: 0 0 5px; color: #243e52; font-size: 14px; font-weight: 600; line-height: 1.6; }
	.about-item p { margin: 0; color: #647d90; font-size: 13px; line-height: 1.75; word-break: keep-all; }
	.about-item a { color: #137eb1; text-decoration: underline; text-underline-offset: 3px; }
	@media (max-width: 760px) {
		.hero { gap: 18px; padding: 54px 20px 40px; }
		h1 { font-size: clamp(30px, 7vw, 42px); letter-spacing: -1.2px; }
		.search-box { height: 54px; }
		.directory { gap: 18px; padding: 0 20px 48px; }
		.about { grid-template-columns: 1fr; gap: 30px; margin: 0 20px 56px; padding: 30px 24px; border-radius: 20px; }
		.about h2 { font-size: 24px; }
		.filters { flex-wrap: nowrap; overflow-x: auto; padding-bottom: 2px; }
		.filters button { flex: 0 0 auto; padding: 9px 14px; }
		.project-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
		.thumbnail { height: auto; aspect-ratio: 1.25; }
		.project-card { border-radius: 20px; }
		.project-info { gap: 8px; padding: 0 12px; }
	}
	@media (max-width: 480px) {
		.project-grid { grid-template-columns: 1fr; }
		.thumbnail { aspect-ratio: 1.65; }
	}
</style>

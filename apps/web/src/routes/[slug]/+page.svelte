<script lang="ts">
	import { page } from '$app/state';
	import SiteFooter from '#lib/components/SiteFooter.svelte';
	import SiteHeader from '#lib/components/SiteHeader.svelte';

	type InfoPage = {
		title: string;
		subtitle: string;
		sections: { title: string; paragraphs: string[] }[];
		links?: { label: string; href: string }[];
	};

	const pages: Record<string, InfoPage> = {
		about: {
			title: '그리뭉 소개',
			subtitle: '개성 있는 프로젝트가 모여, 그리뭉.',
			sections: [
				{ title: '다양한 관심사, 새로운 발견', paragraphs: ['그리뭉은 서로 다른 관심사와 아이디어로 만든 웹 프로젝트를 한곳에서 소개하는 프로젝트 허브입니다.', '필요한 일을 조금 더 편리하게 만드는 도구와, 일상 속 새로운 관심사를 발견할 수 있는 서비스를 차근차근 모아가고 있습니다.'] },
				{ title: '각자의 색으로 함께 뭉치는 중', paragraphs: ['각 프로젝트는 고유한 목적과 운영 방식을 가질 수 있습니다. 개별 프로젝트를 이용할 때에는 해당 서비스에 표시된 안내와 개인정보처리방침을 확인해 주세요.', '그리뭉 허브는 프로젝트 소개와 연결을 제공합니다. 프로젝트가 새로 추가되거나 주소가 바뀌면 이 페이지의 목록을 업데이트합니다.'] }
			],
			links: [
				{ label: '지금 우리 한국은', href: 'https://now-korea.grimoong.com' },
				{ label: '이미지 크기조절', href: 'https://image-resizer.grimoong.com' },
				{ label: '동네 한 바퀴', href: 'https://mallangdor.grimoong.com' }
			]
		},
		contact: {
			title: '문의하기',
			subtitle: '프로젝트 제안과 이용 관련 의견을 보내주세요.',
			sections: [
				{ title: '문의와 제안', paragraphs: ['프로젝트 제안, 오류 제보, 사용성 개선 의견을 환영합니다. 문의하실 때 관련 서비스 이름과 사용 중인 브라우저, 문제가 발생한 순서를 적어 주시면 확인에 도움이 됩니다.', '이메일을 보내면 보낸 주소와 메일 내용, 보낸 시각 등이 이메일 서비스 사업자에 전달됩니다. 답변에 필요한 정보만 적어 주세요.'] },
				{ title: '개인정보가 포함된 자료는 보내지 마세요', paragraphs: ['문의에 필요하지 않은 신분증, 결제 정보, 비밀번호, 원본 이미지 등 민감하거나 개인정보가 포함된 파일은 첨부하지 말아 주세요.', '문의 메일의 개인정보 처리에 관한 내용은 개인정보처리방침을 확인해 주세요.'] }
			]
		},
		privacy: {
			title: '개인정보처리방침',
			subtitle: '시행일: 2026년 12월 9일',
			sections: [
				{ title: '1. 개인정보처리자와 문의처', paragraphs: ['개인정보처리자: 그리뭉 프로젝트 허브 운영자', '개인정보 보호 및 처리 관련 문의: issue@grimoong.com. 현재 사이트에서 확인되는 문의 수단은 이메일입니다.'] },
				{ title: '2. 처리하는 정보와 목적', paragraphs: ['이 사이트는 회원가입이나 계정 생성을 제공하지 않으며, 자체 문의 양식도 운영하지 않습니다. 페이지 접속 과정에서 호스팅·전송망이 IP 주소, 접속 시각, 요청 주소, 브라우저·기기 정보, 참조 페이지 및 응답 상태 등의 접속 기록을 자동으로 처리할 수 있습니다. 이는 사이트 제공, 장애 분석, 보안 및 오남용 방지를 위한 것입니다.', '사용자가 issue@grimoong.com 으로 이메일을 보내면 이메일 주소, 메일 내용, 보낸 시각 및 이용자가 직접 기재한 정보가 문의에 답변하고 문제를 처리하기 위해 사용됩니다.', '이 사이트는 프로젝트 목록과 링크를 제공합니다. 연결된 각 프로젝트에서 처리하는 개인정보는 해당 프로젝트의 개인정보처리방침을 따릅니다.'] },
				{ title: '3. 보유 기간과 파기', paragraphs: ['문의 이메일은 문의 처리와 필요한 후속 조치가 끝난 뒤 삭제합니다. 관계 법령에 따라 보존해야 하는 경우에는 해당 법령에서 정한 기간과 범위만 보관합니다.', '접속 기록의 항목과 보유 기간은 실제 배포에 사용하는 호스팅·CDN 사업자와 설정에 따라 달라질 수 있습니다. 현재 저장소에서 배포 사업자와 로그 보유 기간을 확인할 수 없어, 운영자는 실제 배포 설정을 확인해 이 내용을 구체화해야 합니다.'] },
				{ title: '4. 제3자 제공·처리 위탁 및 외부 서비스', paragraphs: ['운영자는 이 사이트를 통해 수집한 개인정보를 제3자에게 판매하거나 별도로 제공하지 않습니다. 현재 소스 코드에는 분석 도구나 광고 스크립트가 없습니다.', '화면 글꼴을 제공하기 위해 Google Fonts를 불러옵니다. 브라우저가 fonts.googleapis.com 또는 fonts.gstatic.com에 요청하는 과정에서 IP 주소, 브라우저 정보, 요청한 글꼴 정보 등이 Google에 전달될 수 있습니다. Google의 개인정보 처리 방식은 Google 정책을 확인해 주세요.', 'Google Fonts의 실제 처리 국가와 보유 기준은 Google 정책 및 요청이 처리되는 경로에 따릅니다. 배포 전 실제 전송 경로와 국외 처리 조건을 확인해 관련 내용을 최신 상태로 유지합니다.'] },
				{ title: '5. 쿠키 등 자동 수집 장치', paragraphs: ['현재 사이트 코드는 쿠키, 로컬 저장소 또는 광고·분석용 식별자를 설정하지 않습니다. 다만 호스팅·전송망과 외부 글꼴 서비스는 서비스 제공에 필요한 기술 정보를 처리할 수 있습니다.', '향후 광고나 분석 기능을 실제로 도입하면 사용 항목, 목적, 보유 기간과 설정·거부 방법을 안내하고 이 방침을 갱신하겠습니다. 자세한 내용은 쿠키 안내를 확인해 주세요.'] },
				{ title: '6. 정보주체의 권리와 안전조치', paragraphs: ['이용자는 자신의 개인정보에 대해 열람, 정정, 삭제 또는 처리정지를 요청할 수 있습니다. issue@grimoong.com 으로 요청해 주세요. 본인 확인이 필요한 경우 필요한 최소한의 확인을 요청할 수 있습니다.', '운영자는 개인정보 처리를 최소화하고, 문의 대응에 필요한 범위에서 보유 정보에 접근하도록 관리하는 등 적용 가능한 안전조치를 취합니다.'] },
				{ title: '7. 방침 변경', paragraphs: ['사이트 기능, 배포 사업자, 외부 서비스 또는 관계 법령이 바뀌면 이 방침과 시행일을 갱신합니다. 중요한 변경은 사이트에 안내하겠습니다.'] }
			]
		},
		terms: {
			title: '이용약관',
			subtitle: '시행일: 2026년 12월 9일',
			sections: [
				{ title: '1. 약관과 사이트 이용', paragraphs: ['이 약관은 그리뭉 프로젝트 허브 운영자가 제공하는 사이트의 이용에 적용됩니다. 이용자는 사이트를 이용하기 전에 약관을 확인해 주세요.', '그리뭉 프로젝트 허브는 프로젝트 정보와 외부 서비스 링크를 소개합니다. 별도 표시가 없는 한 이 허브의 이용료는 없습니다.'] },
				{ title: '2. 프로젝트 및 외부 링크', paragraphs: ['프로젝트 설명과 링크는 이용자가 서비스를 찾아갈 수 있도록 제공됩니다. 각 프로젝트는 기능, 운영 주체, 이용약관과 개인정보처리방침이 서로 다를 수 있으므로, 이용 전에 해당 프로젝트의 안내를 확인해 주세요.', '외부 프로젝트의 서비스 내용, 가용성, 보안, 개인정보 처리 및 이용자와 해당 운영자 사이의 거래나 분쟁은 해당 프로젝트의 약관과 정책에 따릅니다. 그리뭉 허브가 개별 프로젝트의 모든 정보를 보증하지는 않습니다.'] },
				{ title: '3. 이용자의 의무', paragraphs: ['이용자는 사이트를 법령과 이 약관에 맞게 사용해야 합니다. 사이트 운영을 방해하거나 보안 기능을 우회하는 행위, 서비스 또는 다른 사람의 권리를 침해하는 행위, 사이트의 자료를 허락 없이 복제·배포하는 행위를 해서는 안 됩니다.'] },
				{ title: '4. 지식재산권', paragraphs: ['그리뭉 이름, 로고, 사이트 화면, 문구와 소프트웨어의 권리는 별도 표시가 없는 한 그리뭉 또는 정당한 권리자에게 있습니다. 프로젝트별 이름과 자산은 해당 권리자에게 속할 수 있습니다.', '이용자는 법령이나 권리자의 허락 없이 사이트 자료를 상업적으로 복제하거나 배포할 수 없습니다.'] },
				{ title: '5. 사이트 변경과 책임', paragraphs: ['운영자는 사이트 정보를 최신 상태로 유지하기 위해 노력하지만, 프로젝트의 주소나 기능은 예고 없이 변경될 수 있습니다. 점검, 장애, 보안상 필요 또는 운영상 사유가 있으면 사이트의 일부 기능을 수정하거나 중단할 수 있습니다.', '운영자의 고의 또는 과실로 발생한 손해에 대한 책임은 관계 법령에 따릅니다. 이 약관은 법령상 배제할 수 없는 이용자의 권리나 운영자의 책임을 제한하지 않습니다.'] },
				{ title: '6. 약관 변경과 준거법', paragraphs: ['운영자는 사이트 또는 관계 법령의 변경에 따라 이 약관을 수정할 수 있습니다. 변경 내용과 시행일을 이 페이지에 게시합니다.', '이 약관은 대한민국 법령에 따라 해석됩니다. 이용 관련 문의는 issue@grimoong.com 으로 보내 주세요.'] }
			]
		},
		cookies: {
			title: '쿠키 안내',
			subtitle: '시행일: 2026년 12월 9일',
			sections: [
				{ title: '현재 쿠키 사용', paragraphs: ['현재 그리뭉 프로젝트 허브의 앱 코드는 자체 기능을 위해 쿠키, localStorage, sessionStorage 또는 광고·분석용 식별자를 설정하지 않습니다.', '웹 호스팅·전송망이나 브라우저가 안정적인 서비스 제공, 보안, 캐시 등을 위해 기술 정보를 처리하거나 저장할 수 있습니다. 이는 실제 배포 환경 및 각 사업자의 정책에 따릅니다.'] },
				{ title: '외부 글꼴', paragraphs: ['화면 글꼴은 Google Fonts에서 불러옵니다. 브라우저가 글꼴을 요청할 때 IP 주소, 브라우저 정보, 요청한 글꼴 정보 등이 Google에 전달될 수 있습니다. Google의 처리 기준은 Google 개인정보처리방침을 확인해 주세요.', '외부 글꼴 요청을 차단하면 시스템의 대체 글꼴로 표시될 수 있습니다.'] },
				{ title: '광고 및 분석', paragraphs: ['현재 사이트 소스에는 실제 광고나 분석 스크립트가 포함되어 있지 않습니다. 향후 해당 기능을 도입하면 관련 쿠키·식별자, 이용 목적 및 설정·거부 방법을 이 안내에 반영하겠습니다.'] },
				{ title: '쿠키 설정과 문의', paragraphs: ['브라우저 설정에서 쿠키를 차단하거나 삭제할 수 있습니다. 개인정보 처리나 쿠키 안내에 관한 문의는 issue@grimoong.com 으로 보내 주세요.'] }
			]
		}
	};

	const slug = $derived(page.params.slug ?? '');
	const content = $derived(pages[slug]);
</script>

<svelte:head>
	<title>{content ? `${content.title} | 그리뭉` : '페이지를 찾을 수 없어요 | 그리뭉'}</title>
	<meta name="description" content={content?.subtitle ?? '그리뭉 프로젝트 허브 안내'} />
</svelte:head>

<div class="page-shell">
	<SiteHeader />
	<main class="info-main">
		{#if content}
			<article class="info-card">
				<p class="eyebrow">그리뭉 프로젝트 허브</p>
				<header class="info-heading">
					<h1>{content.title}</h1>
					<p>{content.subtitle}</p>
				</header>
				<div class="info-sections">
					{#each content.sections as section (section.title)}
						<section>
							<h2>{section.title}</h2>
							{#each section.paragraphs as paragraph (paragraph)}<p>{paragraph}</p>{/each}
						</section>
					{/each}
					{#if content.links}
						<nav class="project-links" aria-label="그리뭉 프로젝트">
							{#each content.links as link (link.href)}<a href={link.href} target="_blank" rel="noreferrer">{link.label}<span aria-hidden="true">↗</span></a>{/each}
						</nav>
					{/if}
					{#if slug === 'contact'}
						<a class="contact-button" href="mailto:issue@grimoong.com?subject=%EA%B7%B8%EB%A6%AC%EB%AD%89%20%EB%AC%B8%EC%9D%98">이메일로 문의하기 <span aria-hidden="true">↗</span></a>
						<a class="contact-email" href="mailto:issue@grimoong.com">issue@grimoong.com</a>
					{/if}
					{#if slug === 'privacy'}
						<p class="external-note">관련 자료: <a href="https://policies.google.com/privacy?hl=ko" target="_blank" rel="noreferrer">Google 개인정보처리방침 ↗</a> · <a href="https://www.law.go.kr/법령/개인정보보호법" target="_blank" rel="noreferrer">개인정보 보호법 ↗</a></p>
					{/if}
				</div>
			</article>
		{:else}
			<section class="not-found">
				<p>요청하신 안내 페이지를 찾지 못했어요.</p>
				<a href="/">프로젝트 허브로 돌아가기</a>
			</section>
		{/if}
	</main>
	<SiteFooter />
</div>

<style>
	.page-shell { min-height: 100vh; display: flex; flex-direction: column; background: #f7f9fc; }
	.info-main { width: 100%; flex: 1; padding: 52px 24px 64px; }
	.info-card { width: min(860px, 100%); margin: 0 auto; padding: 38px 48px 48px; border: 1px solid #d3e3ef; border-radius: 22px; background: #fff; }
	.eyebrow { width: fit-content; margin: 0; padding: 6px 12px; border-radius: 999px; color: #137eb1; background: #dcf0fb; font-size: 12px; }
	.info-heading { margin: 22px 0 28px; padding-bottom: 24px; border-bottom: 1px solid #dfebf3; }
	.info-heading h1 { margin: 0; color: #243e52; font-size: 32px; font-weight: 700; letter-spacing: -1px; }
	.info-heading p { margin: 9px 0 0; color: #647d90; font-size: 14px; line-height: 1.7; }
	.info-sections { display: grid; gap: 25px; }
	.info-sections section h2 { margin: 0 0 9px; color: #243e52; font-size: 16px; line-height: 1.6; }
	.info-sections section p { margin: 0 0 8px; color: #526b7d; font-size: 14px; line-height: 1.9; word-break: keep-all; }
	.project-links { display: flex; flex-wrap: wrap; gap: 10px; }
	.project-links a { display: inline-flex; align-items: center; gap: 12px; padding: 11px 14px; border: 1px solid #d3e3ef; border-radius: 10px; color: #137eb1; font-size: 13px; text-decoration: none; }
	.contact-button { width: fit-content; min-height: 44px; padding: 0 18px; border-radius: 10px; color: #fff; background: #137eb1; display: inline-flex; align-items: center; gap: 12px; font-size: 14px; font-weight: 700; text-decoration: none; }
	.contact-email { width: fit-content; color: #647d90; font-size: 13px; text-decoration: none; }
	.external-note { margin: 0; color: #647d90; font-size: 12px; }
	.external-note a { color: #137eb1; }
	.not-found { width: min(860px, 100%); margin: 0 auto; padding: 80px 24px; border-radius: 22px; background: #fff; text-align: center; }
	.not-found p { color: #243e52; font-size: 18px; }
	.project-links a:hover { color: #137eb1; }
	@media (max-width: 720px) {
		.info-main { padding: 24px 16px 40px; }
		.info-card { padding: 26px 20px 32px; border-radius: 18px; }
		.info-heading h1 { font-size: 27px; }
		.info-sections section p { font-size: 13px; }
	}
</style>

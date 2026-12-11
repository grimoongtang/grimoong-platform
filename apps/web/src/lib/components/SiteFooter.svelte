<footer class="footer">
	<div class="footer-columns">
		<section class="brand-column">
			<a class="wordmark footer-wordmark" href="/">그리뭉</a>
			<p class="brand-line">개성 있는 프로젝트가 모여, 그리뭉.</p>
			<p class="brand-note">각자의 색으로, 함께 뭉치는 중</p>
		</section>
		<section class="footer-column">
			<h2>프로젝트</h2>
			<a href="https://now-korea.grimoong.com">지금 우리 한국은</a>
			<a href="https://image-resizer.grimoong.com">이미지 크기조절</a>
			<a href="https://mallangdor.grimoong.com">동네 한 바퀴</a>
		</section>
		<section class="footer-column">
			<h2>그리뭉</h2>
			<a href="/about">그리뭉 소개</a>
			<a href="/">전체 프로젝트</a>
		</section>
		<section class="footer-column contact-column">
			<h2>문의하기</h2>
			<p>프로젝트 제안이나 이용 중 불편한 점을<br />알려주세요.</p>
			<a href="/contact">문의 내용 보내기 ↗</a>
		</section>
	</div>
	<div class="footer-divider"></div>
	<div class="legal-row">
		<p>© 2026 Grimoong. All rights reserved.</p>
		<a href="/privacy">개인정보처리방침</a>
		<a href="/terms">이용약관</a>
		<a href="/cookies">쿠키 안내</a>
	</div>
</footer>

<style>
	.footer { display: flex; flex-direction: column; gap: 32px; padding: 48px max(6.94vw, 32px) 28px; border-top: 1px solid #dfebf3; background: #fff; }
	.footer-columns { width: min(100%, 1240px); align-self: center; display: grid; grid-template-columns: 380px 240px 200px 300px; gap: 40px; }
	.brand-column, .footer-column { display: flex; flex-direction: column; align-items: flex-start; gap: 12px; }
	.footer-wordmark { color: #243e52; font: 30px/42px var(--font-brand); }
	.brand-column p, .footer-column p { margin: 0; }
	.brand-line { color: #526b7d; font-size: 14px; line-height: 24px; }
	.brand-note { color: #647d90; font-size: 12px; line-height: 24px; }
	.footer-column { color: #526b7d; font-size: 14px; line-height: 24px; }
	.footer-column h2 { margin: 0; color: #243e52; font-size: 13px; font-weight: 700; line-height: 24px; }
	.footer-column a:hover, .legal-row a:hover { color: #137eb1; }
	.contact-column p { font-size: 14px; line-height: 24px; }
	.footer-divider { width: min(100%, 1240px); height: 1px; align-self: center; background: #dfebf3; }
	.legal-row { width: min(100%, 1240px); align-self: center; display: flex; align-items: center; gap: 24px; color: #647d90; font-size: 12px; line-height: 24px; }
	.legal-row p { flex: 1; margin: 0; font: 500 12px/24px var(--font-ui); }
	.legal-row a { color: #526b7d; font-size: 13px; white-space: nowrap; }
	.legal-row a:first-of-type { color: #243e52; font-weight: 500; }
	@media (max-width: 1100px) { .footer-columns { grid-template-columns: 1.5fr 1fr 1fr; gap: 36px 28px; } .contact-column { grid-column: 2 / 4; } }
	@media (max-width: 760px) {
		.footer { gap: 26px; padding: 36px 20px 24px; }
		.footer-columns { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 30px 20px; }
		.brand-column { grid-column: 1 / -1; }
		.contact-column { grid-column: auto; }
		.legal-row { flex-wrap: wrap; gap: 8px 18px; }
		.legal-row p { flex-basis: 100%; }
	}
	@media (max-width: 480px) { .footer-columns { grid-template-columns: 1fr 1fr; } }
</style>

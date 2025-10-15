<script>
	import favicon from '$lib/assets/favicon.png';
	import Icon from '@iconify/svelte';
	import '@fontsource-variable/roboto';

	let { children } = $props();

	let menuOpen = $state(false);

	function toggleMenu() {
		menuOpen = !menuOpen;
	}

	$effect(() => {
		function handleResize() {
			if (window.innerWidth > 768 && menuOpen) {
				menuOpen = false;
			}
		}

		window.addEventListener('resize', handleResize);

		return () => {
			window.removeEventListener('resize', handleResize);
		};
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- Navbar -->
<nav class="navbar">
	<div class="navbar-content">
		<button class="subscribe-nav-btn">Subscribe</button>

		<div class="logo">
			<img src="img/logo.png" alt="Noure" class="logo-image" />
		</div>

		<div class="nav-icons">
			<button class="icon-btn" aria-label="Search">
				<Icon icon="iconamoon:search-light" width="24" height="24" />
			</button>
			<button class="icon-btn" aria-label="Profile">
				<Icon icon="octicon:person-24" width="24" height="24" />
			</button>
			<button class="icon-btn menu-toggle" aria-label="Menu" onclick={toggleMenu}>
				<Icon icon="iconoir:menu" width="24" height="24" />
			</button>
		</div>
	</div>
	<div class="menu-list" class:menu-open={menuOpen}>
		<a href="/skincare">Skincare</a>
		<a href="/bodycare">Bodycare</a>
		<a href="/haircare">Haircare</a>
		<a href="/wellness">Wellness</a>
		<a href="/guides">Guides</a>
		<a href="/trending">Trending</a>
		<a href="/editors-picks">Editor's Picks</a>
		<a href="/noure-business">Noure Business</a>
	</div>
</nav>

{@render children?.()}

<div class="menu-overlay" class:menu-open={menuOpen} onclick={toggleMenu}></div>

<!-- Footer -->
<footer class="footer">
	<div class="footer-content">
		<div class="footer-section">
			<h4>Our Mission</h4>
			<p>
				Exploring the evolving culture of beauty and wellness with curiosity and style. A reflection
				of modern self-expression, authenticity, and timeless elegance.
			</p>
			<div class="social-icons">
				<a
					href="https://instagram.com"
					target="_blank"
					rel="noopener noreferrer"
					aria-label="Instagram"
				>
					<Icon icon="mdi:instagram" width="24" height="24" />
				</a>
				<a
					href="https://twitter.com"
					target="_blank"
					rel="noopener noreferrer"
					aria-label="Twitter"
				>
					<Icon icon="prime:twitter" width="20" height="20" />
				</a>
				<a
					href="https://facebook.com"
					target="_blank"
					rel="noopener noreferrer"
					aria-label="Facebook"
				>
					<Icon icon="mdi:facebook" width="24" height="24" />
				</a>
				<a
					href="https://pinterest.com"
					target="_blank"
					rel="noopener noreferrer"
					aria-label="Pinterest"
				>
					<Icon icon="mdi:pinterest" width="24" height="24" />
				</a>
			</div>
		</div>

		<div class="footer-section">
			<h4>More from Noure</h4>
			<ul>
				<li><a href="/newsletter">Newsletter</a></li>
				<li><a href="/manage-account">Manage Account</a></li>
				<li><a href="/verify-subscription">Verify Subscription</a></li>
				<li><a href="/guides">Guides</a></li>
				<li><a href="/contact-us">Contact Us</a></li>
				<li><a href="/faq">FAQ</a></li>
				<li><a href="/about-noure">About Noure</a></li>
				<li><a href="/careers">Careers</a></li>
				<li><a href="/projects">Projects</a></li>
				<li><a href="/noure-archive">Noure Archive</a></li>
			</ul>
		</div>

		<div class="footer-section">
			<h4>See More Stories</h4>
			<ul>
				<li><a href="/skincare">Skincare</a></li>
				<li><a href="/bodycare">Bodycare</a></li>
				<li><a href="/haircare">Haircare</a></li>
				<li><a href="/wellness">Wellness</a></li>
				<li><a href="/editors-picks">Editor's Picks</a></li>
				<li><a href="/latest-stories">Latest Stories</a></li>
				<li><a href="/trending">Trending</a></li>
				<li><a href="/beauty-tips">Beauty Tips</a></li>
				<li><a href="/beauty-product-reviews">Beauty Product Reviews</a></li>
				<li><a href="/celebrity-beauty-secrets">Celebrity Beauty Secrets</a></li>
			</ul>
		</div>

		<div class="footer-section">
			<h4>Newsletter</h4>
			<p style="margin-bottom: 1rem; font-size: 0.9rem;">
				Subscribe to get the latest beauty trends and wellness tips.
			</p>
			<form class="footer-subscribe-form" onsubmit={(e) => e.preventDefault()}>
				<input type="email" placeholder="Enter your email" class="footer-email-input" required />
				<button type="submit" class="footer-subscribe-btn">Subscribe</button>
			</form>
		</div>
	</div>

	<div class="footer-bottom">
		<p>&copy; {new Date().getFullYear()} Noure. All rights reserved.</p>
	</div>
</footer>

<style>
	:global(html, body) {
		margin: 0;
		padding: 0;
		width: 100%;
		height: 100%;
		font-family: 'Roboto Variable', sans-serif;
	}

	:global(*) {
		box-sizing: border-box;
		font-family: inherit;
	}

	.navbar {
		background-color: white;
		border-bottom: 1px solid #e8e5df;
		position: sticky;
		top: 0;
		z-index: 1001;
	}

	.navbar-content {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 1rem 2rem;
		max-width: 1400px;
		margin: 0 auto;
		position: relative;
		z-index: 1002;
		background-color: white;
	}

	.menu-list {
		display: flex;
		gap: 2rem;
		justify-content: center;
		padding: 1rem 2rem;
		border-top: 1px solid #e8e5df;
		text-transform: uppercase;
	}

	.menu-list a {
		color: #2c3e50;
		text-decoration: none;
		font-size: 0.95rem;
		font-weight: 500;
		transition:
			color 0.3s,
			border-bottom 0.3s;
		border-bottom: 2px solid transparent;
	}

	.menu-list a:hover {
		border-bottom: 2px solid black;
	}

	.menu-overlay {
		display: none;
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		background-color: rgba(0, 0, 0, 0.5);
		z-index: 998;
		opacity: 0;
		transition: opacity 0.3s ease;
	}

	.menu-overlay.menu-open {
		display: block;
		opacity: 1;
	}

	.subscribe-nav-btn {
		padding: 0.5rem 1.5rem;
		background-color: #8b7355;
		color: white;
		border: none;
		border-radius: 20px;
		font-size: 0.9rem;
		font-weight: 500;
		cursor: pointer;
		transition: background-color 0.3s;
	}

	.subscribe-nav-btn:hover {
		background-color: #6d5a43;
	}

	.logo {
		position: absolute;
		left: 50%;
		transform: translateX(-50%);
	}

	.logo-image {
		height: 40px;
		width: auto;
	}

	.nav-icons {
		display: flex;
		gap: 0.5rem;
		align-items: center;
	}

	.icon-btn {
		background: none;
		border: none;
		color: #2c3e50;
		cursor: pointer;
		padding: 0.5rem;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: color 0.3s;
	}

	.icon-btn:hover {
		color: #8b7355;
	}

	.menu-toggle {
		display: none;
	}

	.footer {
		background-color: #2c3e50;
		color: white;
		padding: 3rem 2rem 1.5rem;
		margin-top: 4rem;
	}

	.footer-content {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 3rem;
		max-width: 1200px;
		margin: 0 auto 2rem;
	}

	.footer-section h4 {
		font-weight: 400;
		margin-bottom: 1rem;
		color: white;
		text-transform: uppercase;
	}

	.footer-section p {
		line-height: 1.6;
		opacity: 0.85;
		margin: 0;
	}

	.social-icons {
		display: flex;
		gap: 1rem;
		margin-top: 1.5rem;
	}

	.social-icons a {
		color: rgba(255, 255, 255, 0.8);
		transition: color 0.3s;
		display: flex;
		align-items: center;
	}

	.social-icons a:hover {
		color: white;
	}

	.footer-section ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.footer-section ul li {
		margin-bottom: 0.5rem;
	}

	.footer-section a {
		color: rgba(255, 255, 255, 0.8);
		text-decoration: none;
		font-size: 0.9rem;
		transition: color 0.3s;
	}

	.footer-section a:hover {
		color: white;
	}

	.footer-subscribe-form {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.footer-email-input {
		padding: 0.75rem;
		border: 1px solid rgba(255, 255, 255, 0.3);
		background-color: rgba(255, 255, 255, 0.1);
		color: white;
		border-radius: 4px;
		font-size: 0.9rem;
		transition:
			border-color 0.3s,
			background-color 0.3s;
	}

	.footer-email-input::placeholder {
		color: rgba(255, 255, 255, 0.6);
	}

	.footer-email-input:focus {
		outline: none;
		border-color: rgba(255, 255, 255, 0.6);
		background-color: rgba(255, 255, 255, 0.15);
	}

	.footer-subscribe-btn {
		padding: 0.75rem 1.5rem;
		background-color: #8b7355;
		color: white;
		border: none;
		border-radius: 4px;
		font-size: 0.9rem;
		font-weight: 500;
		cursor: pointer;
		transition: background-color 0.3s;
	}

	.footer-subscribe-btn:hover {
		background-color: #6d5a43;
	}

	.footer-bottom {
		text-align: center;
		padding-top: 1.5rem;
		border-top: 1px solid rgba(255, 255, 255, 0.1);
	}

	.footer-bottom p {
		margin: 0;
		font-size: 0.85rem;
		opacity: 0.7;
	}

	@media (max-width: 768px) {
		.navbar {
			border: none;
		}

		.navbar-content {
			padding: 1rem;
			border-bottom: 1px solid #e8e5df;
		}

		.nav-icons {
			gap: 0.25rem;
		}

		.icon-btn {
			padding: 0.25rem;
		}

		.subscribe-nav-btn {
			font-size: 0.8rem;
			padding: 0.4rem 1rem;
		}

		.logo-image {
			height: 32px;
		}

		.menu-toggle {
			display: flex;
		}

		.menu-list {
			position: fixed;
			top: 0;
			right: -320px;
			width: 320px;
			height: 100vh;
			background-color: white;
			flex-direction: column;
			gap: 0;
			padding: 0;
			border-top: none;
			z-index: 999;
			transition: right 0.3s ease;
			box-shadow: -2px 0 10px rgba(0, 0, 0, 0.1);
			overflow-y: auto;
		}

		.menu-list.menu-open {
			right: 0;
		}

		.menu-list a {
			font-size: 0.9rem;
			padding: 0.875rem 1.5rem;
			border-bottom: none;
			border-left: 3px solid transparent;
		}

		.menu-list a:hover {
			color: #8b7355;
			background-color: #f8f7f5;
			border-left-color: #8b7355;
			border-bottom: none;
		}

		.footer-content {
			grid-template-columns: repeat(2, 1fr);
		}
	}
</style>

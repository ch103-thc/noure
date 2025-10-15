<script>
	const categories = [
		{ name: 'Skincare', image: 'img/skincare.jpeg' },
		{ name: 'Bodycare', image: 'img/bodycare.jpeg' },
		{ name: 'Haircare', image: 'img/haircare.jpeg' },
		{ name: 'Wellness', image: 'img/wellness.jpeg' }
	];

	const featuredArticles = [
		{
			image: 'img/featured-1.jpg',
			category: 'Wellness',
			title: 'Why fragrance is getting the wellness treatment',
			author: 'By Peter Bevan'
		},
		{
			image: 'img/featured-2.jpg',
			category: 'Bodycare',
			title: 'Glow all out: Body care products that melt stress away',
			author: 'By Alli Sim and Raushana Salim'
		},
		{
			image: 'img/featured-3.jpg',
			category: 'Haircare',
			title: 'Your Hair-Care Routine Basics Start With These Five Essentials',
			author: 'By Conçetta Ciarlo'
		},
		{
			image: 'img/featured-4.jpg',
			category: 'Skincare',
			title: 'How to Build a Fall Skincare Routine',
			author: 'By Denise Dubois'
		},
		{
			image: 'img/featured-5.jpg',
			category: 'Wellness',
			title: 'Contemplating Collagen Supplements? Here Are All The Benefits',
			author: 'By Morgan Fargo'
		},
		{
			image: 'img/featured-6.jpg',
			category: 'Skincare',
			title: 'Sustainable Skincare: Beauty That’s Better for the Planet',
			author: 'By Denise Dubois'
		}
	];

	const quickTips = [
		'Always apply sunscreen as the last step of your morning routine',
		'Silk pillowcases can reduce hair breakage and skin creases',
		'Hydration starts from within - aim for 8 glasses of water daily',
		'Double cleansing at night removes makeup and daily buildup effectively',
		'Exfoliate 1–2 times a week to keep skin smooth and radiant',
		'Get 7–8 hours of sleep to allow your skin time to repair and rejuvenate'
	];

	const editorsPicks = [
		{
			image: 'img/editors-pick-1.jpg',
			category: 'Skincare',
			title: 'I Simplified My Skin Care Routine, and I’m Obsessed With the Results',
			author: 'By Kiana Murden'
		},
		{
			image: 'img/editors-pick-2.jpg',
			category: 'Haircare',
			title: '11 Best Vitamins for Hair Growth That Actually Work',
			author: 'By Iman Balagam'
		},
		{
			image: 'img/editors-pick-3.jpg',
			category: 'Wellness',
			title: 'The Free Wellness Trick Kendall Jenner Uses During Fashion Month',
			author: 'By Margaux Anbouba'
		},
		{
			image: 'img/editors-pick-4.jpg',
			category: 'Skincare',
			title: 'Watch Nicole Kidman’s Pre-Show Skincare Ritual for a Radiant, Camera-Ready Glow',
			author: 'By Christian Allaire'
		}
	];

	const latestStories = [
		{
			image: 'img/story-1.jpg',
			category: 'Skincare',
			title: 'The Viral Mask That Gave Me Glass Skin Is on Sale',
			author: 'By Carol Lee'
		},
		{
			image: 'img/story-2.jpg',
			category: 'Skincare',
			title: 'The Microcurrent Devices That Quickly Zap Wrinkles',
			author: 'By Sam Peters'
		},
		{
			image: 'img/story-3.jpg',
			category: 'Skincare',
			title: 'Why We’re Swapping Scrubs for Chemical Exfoliants',
			author: 'By Carol Lee'
		},
		{
			image: 'img/story-4.jpg',
			category: 'Skincare',
			title: 'NOURE Editors Review the Rhode Peptide Eye Masks',
			author: 'By Tasha Nicole Smith'
		},
		{
			image: 'img/story-5.jpg',
			category: 'Skincare',
			title: 'The 12 Best Retinol Serums That Changed My Skin',
			author: 'By Nerisha Penrose'
		},
		{
			image: 'img/story-6.jpg',
			category: 'Skincare',
			title: 'How to Create Meghan Markle’s Radiant Paris Glow',
			author: 'By Amelia Bell'
		},
		{
			image: 'img/story-7.jpg',
			category: 'Skincare',
			title: 'Selena Gomez’s Secret K-Beauty Routine Is on Sale',
			author: 'By Sarah Maberry'
		},
		{
			image: 'img/story-8.jpg',
			category: 'Skincare',
			title: 'This Celeb-Loved Eye Cream Is On Sale for Just $22',
			author: 'By Sarah Maberry'
		}
	];
</script>

<div class="content-wrapper">
	<!-- Categories -->
	<section class="categories" id="guides">
		<h2>Explore by Category</h2>
		<div class="category-grid">
			{#each categories as cat}
				<div class="category-card">
					<img src={cat.image} alt={cat.name} class="category-image" />
					<div class="category-name">{cat.name}</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- Featured Articles -->
	<section class="articles" id="articles">
		<h2>Featured Articles</h2>
		<div class="articles-grid">
			{#each featuredArticles as article}
				<div class="article-card">
					<img src={article.image} alt={article.title} class="article-image" />
					<div class="article-text category">{article.category}</div>
					<div class="article-text title">{article.title}</div>
					<div class="article-text author">{article.author}</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- Quick Tips -->
	<section class="tips" id="tips">
		<h2>Daily Beauty Tips</h2>
		<div class="tips-container">
			{#each quickTips as tip, i}
				<div class="tip-item">
					<span class="tip-number">{i + 1}</span>
					<p>{tip}</p>
				</div>
			{/each}
		</div>
	</section>

	<!-- Editor's Picks -->
	<section class="editors-picks" id="editors">
		<h2>Editor's Picks</h2>
		<div class="editors-grid">
			{#each editorsPicks as pick}
				<div class="editors-card">
					<img src={pick.image} alt={pick.title} class="editors-image" />
					<div class="editors-text category">{pick.category}</div>
					<div class="editors-text title">{pick.title}</div>
					<div class="editors-text author">{pick.author}</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- Latest Stories -->
	<section class="latest-stories" id="latest-stories">
		<h2>Latest Stories</h2>
		<div class="latest-stories-grid">
			{#each latestStories as story}
				<div class="story-card">
					<img src={story.image} alt={story.title} class="story-image" />
					<div class="story-text category">{story.category}</div>
					<div class="story-text title">{story.title}</div>
					<div class="story-text author">{story.author}</div>
				</div>
			{/each}
		</div>
	</section>
</div>

<style>
	section {
		margin-bottom: 4rem;
	}

	h2 {
		font-size: 1.5rem;
		font-weight: 400;
		margin-bottom: 2rem;
		text-align: center;
		padding-top: 0.5rem;
		padding-bottom: 1rem;
		border-top: 1px solid #e8e5df;
		border-bottom: 1px solid #e8e5df;
		letter-spacing: 1px;
		text-transform: uppercase;
	}

	.content-wrapper {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 2rem;
	}

	.category-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 1rem;
	}

	.category-card {
		padding: 0;
		border-radius: 4px;
		overflow: hidden;
		text-align: center;
		transition:
			transform 0.3s,
			box-shadow 0.3s;
		cursor: pointer;
		background: white;
		border: 1px solid #e8e5df;
	}

	.category-image {
		width: 100%;
		height: 200px;
		object-fit: cover;
	}

	.category-name {
		font-size: 1.2rem;
		margin: 0;
		padding: 1rem;
	}

	.articles-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.article-card {
		background: white;
		padding: 0;
		border-radius: 4px;
		overflow: hidden;
	}

	.article-image {
		width: 100%;
		height: 200px;
		object-fit: cover;
		display: block;
	}

	.article-text {
		padding: 0;
		margin: 0.75rem 0;
	}

	.article-text.category {
		font-size: 0.9rem;
		letter-spacing: 1px;
		text-transform: uppercase;
	}

	.article-text.title {
		font-size: 1.1rem;
		font-weight: 500;
	}

	.article-text.author {
		font-size: 0.8rem;
		line-height: 1.5;
		letter-spacing: 1px;
		text-transform: uppercase;
	}

	.tips-container {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 1.5rem;
		max-width: 900px;
		margin: 0 auto;
	}

	.tip-item {
		display: flex;
		gap: 1rem;
		padding: 1.5rem;
		background: white;
		border-radius: 12px;
		border: 1px solid #e8e5df;
	}

	.tip-number {
		flex-shrink: 0;
		width: 32px;
		height: 32px;
		background-color: #8b7355;
		color: white;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		font-weight: 600;
		font-size: 0.9rem;
	}

	.tip-item p {
		margin: 0;
		color: #4a4a4a;
		line-height: 1.6;
		font-size: 0.95rem;
	}

	.editors-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 1.5rem;
	}

	.editors-card {
		background: white;
		padding: 0;
		border-radius: 4px;
		overflow: hidden;
	}

	.editors-image {
		width: 100%;
		height: 200px;
		object-fit: cover;
		display: block;
	}

	.editors-text {
		padding: 0;
		margin: 0.75rem 0;
	}

	.editors-text.category {
		font-size: 0.9rem;
		letter-spacing: 1px;
		text-transform: uppercase;
	}

	.editors-text.title {
		font-size: 1.1rem;
		font-weight: 500;
	}

	.editors-text.author {
		font-size: 0.8rem;
		line-height: 1.5;
		letter-spacing: 1px;
		text-transform: uppercase;
	}

	.latest-stories-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 1.5rem;
	}

	.story-card {
		background: white;
		padding: 0;
		border-radius: 4px;
		overflow: hidden;
	}

	.story-image {
		width: 100%;
		height: 200px;
		object-fit: cover;
		display: block;
	}

	.story-text {
		padding: 0;
		margin: 0.75rem 0;
	}

	.story-text.category {
		font-size: 0.9rem;
		letter-spacing: 1px;
		text-transform: uppercase;
	}

	.story-text.title {
		font-size: 1.1rem;
		font-weight: 500;
	}

	.story-text.author {
		font-size: 0.8rem;
		line-height: 1.5;
		letter-spacing: 1px;
		text-transform: uppercase;
	}
</style>

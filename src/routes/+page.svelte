<script lang="ts">
	import { asset, resolve } from '$app/paths';
	import type { RouteId } from '$app/types';
	import type { PageData } from './$types';

	let projects = [
		{
			name: 'zio',
			description: 'async I/O for zig with truly asynchronous std.Io interface.',
			url: 'https://github.com/lalinsky/zio'
		},
		{
			name: 'slung',
			description: 'algebraic payload typed fact rule engine in zig.',
			url: 'https://github.com/slunghq/slung'
		},
		{
			name: 'slick',
			description: 'multiplayer twin-stick inspired battle arena rally game',
			url: 'https://github.com/notxorand/slick'
		}
	];

	let research = [
		{
			name: 'porter',
			description: 'gateway experiment for passing around live sockets between processes.',
			url: 'https://github.com/notxorand/porter'
		}
	];

	let selectedProjectIndex = $state(0);
	let selectedProject = $derived(projects[selectedProjectIndex]);
	let { data }: { data: PageData } = $props();

	function showPreviousProject() {
		selectedProjectIndex = (selectedProjectIndex - 1 + projects.length) % projects.length;
	}

	function showNextProject() {
		selectedProjectIndex = (selectedProjectIndex + 1) % projects.length;
	}
</script>

<div class="home-page">
	<nav class="section-rail" aria-label="Page sections">
		<a class="rail-button" href="#home" aria-label="Home" title="Home">
			<svg viewBox="0 0 24 24" aria-hidden="true">
				<path d="m3 10 9-7 9 7v10a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z" />
			</svg>
		</a>
		<a class="rail-button" href="#about" aria-label="About" title="About">
			<svg viewBox="0 0 24 24" aria-hidden="true">
				<circle cx="12" cy="8" r="4" />
				<path d="M4 21a8 8 0 0 1 16 0" />
			</svg>
		</a>
		<a class="rail-button" href="#projects" aria-label="Projects" title="Projects">
			<svg viewBox="0 0 24 24" aria-hidden="true">
				<path d="m8 8-4 4 4 4M16 8l4 4-4 4M14 5l-4 14" />
			</svg>
		</a>
		<a class="rail-button" href="#contact" aria-label="Contact" title="Contact">
			<svg viewBox="0 0 24 24" aria-hidden="true">
				<rect x="3" y="5" width="18" height="14" rx="2" />
				<path d="m4 7 8 6 8-6" />
			</svg>
		</a>
	</nav>

	<section id="home" class="screen-section home-hero" aria-labelledby="home-title">
		<h1 id="home-title">hi. I'm Ewan!</h1>
		<p class="hero-tagline">
			I contribute to open-source and work on research and development for low-level systems.
		</p>
		<p>
			I love art, tennis, and things that go super fast (like Formula 1). I'm currently learning to
			produce music.
		</p>
		<div class="hero-actions">
			<a
				class="action-button action-button-primary"
				href="https://cal.com/ewanretor"
				target="_blank"
				rel="noreferrer"
			>
				Book a meeting
			</a>
			<a class="action-button action-button-secondary" href="mailto:ewanretorokugbe@gmail.com">
				Email
			</a>
		</div>
	</section>

	<section id="about" class="screen-section" aria-labelledby="about-title">
		<h2 id="about-title">Welcome to my messy little corner.</h2>
		<p>
			I write code for fun and work, and spend my time exploring low-level systems. Here is what I'm
			researching lately:
		</p>
		<div class="research-list">
			{#each research as project (project.name)}
				<p>
					<a href={project.url} target="_blank" rel="external noreferrer">{project.name}</a>
					<span> — {project.description}</span>
				</p>
			{/each}
		</div>
		<p>
			I keep a log of research papers I've read
			<a href="https://github.com/notxorand/papers" target="_blank" rel="noreferrer">here</a>.
		</p>
	</section>

	<section id="projects" class="screen-section" aria-labelledby="projects-title">
		<h2 id="projects-title">Contributions</h2>
		<p>I currently contribute to open-source and build small systems projects.</p>
		<div class="project-carousel" aria-label="Open-source projects">
			<button class="carousel-button" onclick={showPreviousProject} aria-label="Previous project">
				<span aria-hidden="true">‹</span>
			</button>
			<article class="project-card" aria-live="polite">
				<h3>
					<a href={selectedProject.url} target="_blank" rel="external noreferrer">
						{selectedProject.name}
					</a>
				</h3>
				<p>{selectedProject.description}</p>
			</article>
			<button class="carousel-button" onclick={showNextProject} aria-label="Next project">
				<span aria-hidden="true">›</span>
			</button>
		</div>
	</section>

	<section id="contact" class="screen-section" aria-labelledby="contact-title">
		<h2 id="contact-title">I also like to write.</h2>
		<div class="writing-list">
			{#each data.posts as post (post.slug)}
				<p>
					<a href={resolve(`/writing/${post.slug}` as RouteId)}>{post.title}</a>
					{#if post.date}
						<span class="post-date"> — {new Date(post.date).toLocaleDateString()}</span>
					{/if}
				</p>
			{/each}
		</div>
		<p><a href={resolve('/writing')}>More writings</a></p>
		<p class="contact-links">
			<a href={asset('/resume.pdf')} target="_blank" rel="noreferrer">Resume</a>
			<a href={asset('/resume.pdf')} download>Download resume</a>
			<a href={resolve('/philosophy')}>Philosophy</a>
			<a href="https://github.com/notxorand" target="_blank" rel="noreferrer">GitHub</a>
			<a href="https://twitter.com/notxorand" target="_blank" rel="noreferrer">Twitter</a>
			<a href="https://discordapp.com/users/748600243599442021" target="_blank" rel="noreferrer">
				Discord
			</a>
		</p>
	</section>
</div>

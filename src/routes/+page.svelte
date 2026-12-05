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

	let { data }: { data: PageData } = $props();
</script>

<div class="home-page">
	<section id="about" class="home-section hero-panel" aria-labelledby="home-title">
		<p class="eyebrow">systems, art &amp; other curiosities</p>
		<h1 id="home-title">hi. I'm Ewan!</h1>
		<p class="hero-copy">
			I love art, tennis, and things that go super fast (like Formula 1). I write code for fun and
			work. I'm currently learning to produce music -- will set up a soundcloud soon :3
		</p>
		<div class="hero-actions">
			<a class="action-button action-button-primary" href="#projects">
				Explore projects <span aria-hidden="true">↓</span>
			</a>
			<a class="action-button action-button-secondary" href="mailto:ewanretorokugbe@gmail.com">
				Get in touch <span aria-hidden="true">↗</span>
			</a>
			<a class="resume-link" href={asset('/resume.pdf')} target="_blank" rel="noreferrer">
				view resume ↗
			</a>
		</div>
		<nav class="social-links" aria-label="Social profiles">
			<a href="https://github.com/notxorand" target="_blank" rel="noreferrer">github</a>
			<a href="https://twitter.com/notxorand" target="_blank" rel="noreferrer">twitter</a>
			<a href="https://discordapp.com/users/748600243599442021" target="_blank" rel="noreferrer">
				discord
			</a>
		</nav>
	</section>

	<nav class="section-nav" aria-label="On this page">
		<a href="#about">about</a>
		<a href="#research">research</a>
		<a href="#projects">projects</a>
		<a href="#writing">writing</a>
	</nav>

	<section id="research" class="home-section" aria-labelledby="research-title">
		<p class="eyebrow">what I'm exploring</p>
		<h2 id="research-title">latest research</h2>
		<p class="section-intro">
			I currently contribute to open-source and spend my time doing research and development on
			low-level systems.
		</p>
		<div class="project-grid">
			{#each research as project (project.name)}
				<a class="project-card" href={project.url} target="_blank" rel="external noreferrer">
					<span class="project-name">{project.name}<span aria-hidden="true"> ↗</span></span>
					<span class="project-description">{project.description}</span>
				</a>
			{/each}
		</div>
		<p class="supporting-copy">
			I keep a log of research papers I've read
			<a href="https://github.com/notxorand/papers" target="_blank" rel="noreferrer">here</a>.
		</p>
	</section>

	<section id="projects" class="home-section" aria-labelledby="projects-title">
		<p class="eyebrow">things I've built</p>
		<h2 id="projects-title">oss and other projects</h2>
		<div class="project-grid">
			{#each projects as project (project.name)}
				<a class="project-card" href={project.url} target="_blank" rel="external noreferrer">
					<span class="project-name">{project.name}<span aria-hidden="true"> ↗</span></span>
					<span class="project-description">{project.description}</span>
				</a>
			{/each}
		</div>
		<div class="resume-actions">
			<a
				class="action-button action-button-secondary"
				href={asset('/resume.pdf')}
				target="_blank"
				rel="noreferrer"
			>
				View resume <span aria-hidden="true">↗</span>
			</a>
			<a class="text-link" href={asset('/resume.pdf')} download>download a copy</a>
		</div>
	</section>

	<section id="writing" class="home-section" aria-labelledby="writing-title">
		<p class="eyebrow">notes from the process</p>
		<h2 id="writing-title">I also like to write</h2>
		<p class="section-intro">Read what drafts I went through while publishing:</p>
		<div class="writing-list">
			{#each data.posts as post (post.slug)}
				<a class="writing-card" href={resolve(`/writing/${post.slug}` as RouteId)}>
					<span class="project-name">{post.title}<span aria-hidden="true"> ↗</span></span>
					{#if post.date}
						<span class="post-date">{new Date(post.date).toLocaleDateString()}</span>
					{/if}
				</a>
			{/each}
		</div>
		<a class="text-link" href={resolve('/writing')}>
			More writings <span aria-hidden="true">→</span>
		</a>
	</section>
</div>

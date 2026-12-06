<script>
	import { resolve } from '$app/paths';
</script>

<nav class="flex items-center justify-between py-6 pb-8! md:pb-6!">
	<a href={resolve('/')} class="text-lg font-bold no-underline! hover:underline">
		<img src="/cat.jpg" alt="Vampire cat" class="mx-0 inline w-6 rounded-full" />
		notxorand
	</a>
	<div class="site-nav-links">
		<a href={resolve('/writing')} class="site-nav-link">writing</a>
		<a href={resolve('/philosophy')} class="site-nav-link">philosophy</a>
	</div>
</nav>

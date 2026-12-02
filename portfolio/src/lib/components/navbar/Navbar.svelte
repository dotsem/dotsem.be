<script lang="ts">
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { i18n } from '#lib/i18n.ts';
	import LangSwitch from '#lib/components/navbar/LangSwitch.svelte';
	import NavLinks from '#lib/components/navbar/NavLinks.svelte';

	let currentLang = $derived(i18n.getLanguageFromUrl(page.url) || 'en');

	// mirrors the noctalia bar: floating, rounded, translucent, inset from the screen edges
	const pill = 'rounded-2xl border border-foreground/10 bg-card/50 shadow-lg backdrop-blur-xl';
</script>

<nav
	aria-label="Main"
	class="fixed inset-x-3 top-1.5 z-50 mx-auto flex h-12 max-w-5xl items-center justify-between px-4 {pill}"
>
	<a
		href={resolve(i18n.resolveRoute('/', currentLang))}
		class="font-heading text-2xl font-bold text-primary no-underline"
	>
		dotsem.
	</a>
	<NavLinks class="hidden gap-1 min-[901px]:flex" />
	<LangSwitch />
</nav>

<!-- mobile: thumb-reach bottom nav -->
<nav
	aria-label="Mobile"
	class="fixed inset-x-3 bottom-[max(0.75rem,env(safe-area-inset-bottom))] z-50 mx-auto max-w-md p-1 min-[901px]:hidden {pill}"
>
	<NavLinks class="flex justify-around" />
</nav>

<script lang="ts">
	import { resolve } from '$app/paths';
	import { i18n } from '#lib/i18n.ts';
	import { getLocale } from '#lib/paraglide/runtime.js';
	import { projects_view_all } from '#lib/paraglide/messages.js';
	import type { ProjectMeta } from '#lib/projects/index.ts';
	import LayoutGrid from '@lucide/svelte/icons/layout-grid';

	interface Props {
		projects: Pick<ProjectMeta, 'slug' | 'title' | 'image'>[];
	}

	let { projects }: Props = $props();

	const MAX_BOOST = 0.4;
	const REACH = 110;

	let items: HTMLElement[] = $state([]);
	let scales: number[] = $state([]);

	// magnification falls off linearly with the pointer's distance to each icon's centre
	function magnify(e: PointerEvent) {
		if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		scales = items.map((el) => {
			const rect = el.getBoundingClientRect();
			const distance = Math.abs(e.clientX - (rect.left + rect.width / 2));
			return 1 + MAX_BOOST * Math.max(0, 1 - distance / REACH);
		});
	}

	const scaleOf = (i: number) => scales[i] ?? 1;
</script>

<!-- desktop only: touch has no hover, mobile keeps the bottom nav -->
<div
	role="navigation"
	aria-label="Projects"
	class="fixed bottom-3 left-1/2 z-50 hidden -translate-x-1/2 items-end gap-6 rounded-2xl border border-foreground/10 bg-card/50 p-2 shadow-lg backdrop-blur-xl min-[901px]:flex"
	onpointermove={magnify}
	onpointerleave={() => (scales = [])}
>
	{#each projects as project, i (project.slug)}
		<a
			bind:this={items[i]}
			href={resolve(i18n.resolveRoute('/projects/' + project.slug, getLocale()))}
			aria-label={project.title}
			class="group relative block size-11 shrink-0 rounded-full"
		>
			<img
				src={project.image}
				alt=""
				draggable="false"
				class="size-full origin-bottom rounded-full border border-foreground/10 bg-card object-cover transition-transform duration-75 ease-out motion-reduce:transition-none"
				style="transform: scale({scaleOf(i)})"
			/>
			<span
				class="pointer-events-none absolute bottom-full left-1/2 mb-5 -translate-x-1/2 rounded-lg bg-popover px-2 py-1 text-xs font-medium whitespace-nowrap text-popover-foreground opacity-0 shadow-md transition-opacity group-hover:opacity-100"
			>
				{project.title}
			</span>
		</a>
	{/each}
	<span class="mx-1 h-8 w-px self-center bg-foreground/15" aria-hidden="true"></span>
	<a
		href={resolve(i18n.resolveRoute('/projects', getLocale()))}
		aria-label={projects_view_all()}
		class="flex size-11 shrink-0 items-center justify-center rounded-full bg-primary/15 text-primary transition-colors hover:bg-primary/25"
	>
		<LayoutGrid class="size-5" />
	</a>
</div>

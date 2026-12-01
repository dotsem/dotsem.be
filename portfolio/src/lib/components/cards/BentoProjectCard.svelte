<script lang="ts">
	import { resolve } from '$app/paths';
	import * as Card from '#lib/components/ui/card/index.ts';
	import { i18n } from '#lib/i18n.ts';
	import { getLocale } from '#lib/paraglide/runtime.js';
	import { card_read_more } from '#lib/paraglide/messages.js';
	import { type ProjectMeta, getLocalizedStatus } from '#lib/projects/index.ts';
	import ScrollingLangList from '#lib/components/ScrollingLangList.svelte';
	import CardImage from '#lib/components/cards/CardImage.svelte';

	interface Props {
		project: ProjectMeta;
		variant?: 'wide' | 'tall' | 'full' | 'normal';
	}

	let { project, variant = 'normal' }: Props = $props();
	let isHovered = $state(false);
</script>

<a
	onmouseenter={() => (isHovered = true)}
	onmouseleave={() => (isHovered = false)}
	href={resolve(i18n.resolveRoute('/projects/' + project.slug, getLocale()))}
	class="group block h-full w-full text-inherit no-underline"
>
	<Card.Root
		class=" m-0! flex! h-full w-full flex-col gap-2! overflow-hidden border-foreground/10! bg-foreground/5! transition-all duration-500 ease-[cubic-bezier(0.165,0.84,0.44,1)] has-hover:hover:-translate-y-1.5 has-hover:hover:border-foreground/20! has-hover:hover:bg-foreground/10!
        {variant === 'wide'
			? 'md:flex-row md:gap-0! md:pb-0!'
			: variant === 'full'
				? 'md:flex-row md:gap-0! md:pb-0! lg:flex-col lg:gap-2! lg:pb-3!'
				: ''}"
	>
		<!-- IMAGE HEADER CONTAINER -->
		<CardImage
			src={project.image}
			alt={project.title}
			class={variant === 'wide'
				? 'h-48 w-full md:h-full md:w-[50%]'
				: variant === 'full'
					? 'h-48 w-full md:h-full md:w-[50%] lg:h-[60%] lg:w-full'
					: variant === 'tall'
						? 'h-48 md:h-[55%]'
						: 'h-44 md:h-[48%]'}
			overlayClass={variant === 'wide'
				? 'md:bg-linear-to-r'
				: variant === 'full'
					? 'md:bg-linear-to-r lg:bg-linear-to-b'
					: ''}
			paddingClass="p-2"
		/>

		<div
			class="flex min-w-0 flex-1 flex-col gap-2 {variant === 'wide' ? 'flex-col-reverse pb-8' : ''}"
		>
			<ScrollingLangList languages={project.languages} active={isHovered} class="px-6" />

			<Card.Header class="flex w-full flex-col gap-2 overflow-hidden pb-2">
				<Card.Title
					class="{variant === 'full' || variant === 'wide'
						? 'text-3xl'
						: 'text-xl'} font-bold tracking-tight"
				>
					{project.title}
				</Card.Title>
				<Card.Description
					class="{variant === 'normal'
						? 'line-clamp-4'
						: variant === 'wide'
							? 'line-clamp-4 md:line-clamp-6'
							: variant === 'tall'
								? 'line-clamp-4 md:line-clamp-6 lg:line-clamp-8'
								: 'line-clamp-4 md:line-clamp-6 lg:line-clamp-8'} text-sm opacity-90"
				>
					{project.description}
				</Card.Description>
			</Card.Header>

			<!-- BOTTOM READ MORE ACTION -->
			<span
				class="absolute right-0 bottom-0 left-0 bg-primary pb-4 text-center text-xl font-bold text-primary-foreground transition-transform duration-500 ease-[cubic-bezier(0.175,0.885,0.32,1.275)] has-hover:translate-y-12 has-hover:group-hover:translate-y-4 no-hover:hidden"
			>
				{card_read_more()}
			</span>
		</div>

		<!-- STATUS BADGE -->
		{#if project.status}
			<span
				class="glossy-tile absolute top-2 left-2 z-10 m-0 rounded-md border border-foreground/10 px-1.5 py-0.5 font-mono text-xs font-semibold backdrop-blur-md transition-transform duration-500 ease-[cubic-bezier(0.175,0.885,0.32,1.275)]
                {project.status.toLowerCase().startsWith('v')
					? ''
					: 'has-hover:translate-x-[-120%] has-hover:group-hover:translate-x-0'}"
			>
				{getLocalizedStatus(project.status)}
			</span>
		{/if}
	</Card.Root>
</a>

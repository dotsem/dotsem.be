<script lang="ts">
	import { resolve } from '$app/paths';
	import { i18n } from '#lib/i18n.ts';
	import { page } from '$app/state';
	import House from '@lucide/svelte/icons/house';
	import User from '@lucide/svelte/icons/user';
	import FolderCode from '@lucide/svelte/icons/folder-code';
	import BookOpen from '@lucide/svelte/icons/book-open';
	import Mail from '@lucide/svelte/icons/mail';
	import {
		navbar_profile,
		navbar_projects,
		navbar_blog,
		navbar_contact,
		navbar_aboutme
	} from '#lib/paraglide/messages.js';

	interface Props {
		class?: string;
	}

	let { class: className = '' }: Props = $props();

	let currentLang = $derived(i18n.getLanguageFromUrl(page.url) || 'en');

	// anchors (#profile, #contact) never get an active state, only real routes do
	const links = [
		{ href: '/#profile', label: navbar_profile, icon: House, route: false },
		{ href: '/aboutme', label: navbar_aboutme, icon: User, route: true },
		{ href: '/projects', label: navbar_projects, icon: FolderCode, route: true },
		{ href: '/blog', label: navbar_blog, icon: BookOpen, route: true },
		{ href: '/#contact', label: navbar_contact, icon: Mail, route: false }
	];

	function isActive(href: string, route: boolean) {
		return route && page.url.pathname.includes(i18n.resolveRoute(href, currentLang));
	}
</script>

<div class="unselectable items-center {className}">
	{#each links as { href, label, icon: Icon, route } (href)}
		{@const active = isActive(href, route)}
		<a
			href={resolve(i18n.resolveRoute(href, currentLang))}
			aria-current={active ? 'page' : undefined}
			class="flex flex-col items-center gap-0.5 rounded-xl px-2 py-1.5 text-[11px] font-medium whitespace-nowrap no-underline transition-colors min-[901px]:flex-row min-[901px]:gap-2 min-[901px]:px-3 min-[901px]:text-sm {active
				? 'bg-primary/15 text-primary'
				: 'text-foreground/70 hover:bg-foreground/10 hover:text-foreground'}"
		>
			<Icon class="size-5 min-[901px]:size-4" />
			{label(undefined, { locale: currentLang })}
		</a>
	{/each}
</div>

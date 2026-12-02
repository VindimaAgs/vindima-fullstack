<script lang="ts">
	// CONFIG
	import { UNPROTECTED_PAGE_ENDPOINTS } from '@/config/pageEndpoints.js';
	import { COMPANY_DATA } from '@/shared/config.js';

	// UTILS
	import { appHref } from '@/utils/app-navigation.js';

	// COMPONENTS
	import SvelteHead from '@/components/ui/custom-components/svelte-head/svelte-head.svelte';
	import Section from '@/components/ui/custom-components/section/section.svelte';
	import { Button } from '@/components/ui/button/index.js';

	/** PDFs de los menús: viven en la carpeta `static` del proyecto y se sirven desde la raíz del sitio. */
	const MENUS = [
		{ label: 'Menú general', href: '/menu-vindima.pdf' },
		{ label: 'Tisanas', href: '/menu-tisanas.pdf' },
		{ label: 'Café', href: '/menu-cafe.pdf' }
	] as const;

	const whatsappHref = `${COMPANY_DATA.WHATSAPP_CONTACT_URL}?text=${encodeURIComponent(
		'Hola, vi el menú de Vindima y quiero hacer un pedido.'
	)}`;
</script>

<SvelteHead
	title="Menú"
	description="Consulta el menú de Vindima y haz tu pedido por WhatsApp o en línea."
/>

<Section
	ariaLabelledby="menu-heading"
	surface="background"
	yPadding="xl"
	class="min-h-[calc(100dvh-3.5rem)]"
>
	<div class="mx-auto flex max-w-2xl flex-col items-center text-center">
		<p class="mb-4 text-xs font-medium tracking-widest text-gold-ink uppercase">
			Para grandes anfitriones
		</p>
		<h1
			id="menu-heading"
			class="font-display text-4xl leading-none font-semibold tracking-wide text-accent uppercase sm:text-5xl"
		>
			Nuestro menú
		</h1>
		<p class="mt-6 mb-9 max-w-md text-[15px] leading-[1.8] text-muted-foreground">
			Revisa el menú de Vindima y haz tu pedido por WhatsApp o en línea.
		</p>

		<div class="flex w-full flex-col gap-3.5 sm:w-auto sm:flex-row sm:justify-center">
			{#each MENUS as menu (menu.href)}
				<Button href={menu.href} target="_blank" rel="noopener noreferrer" size="lg">
					{menu.label}
				</Button>
			{/each}
		</div>

		<p class="mt-10 mb-5 text-xs font-medium tracking-widest text-gold-ink uppercase">
			Haz tu pedido
		</p>
		<div class="flex w-full flex-col gap-3.5 sm:w-auto sm:flex-row sm:justify-center">
			<Button
				href={whatsappHref}
				target="_blank"
				rel="noopener noreferrer"
				variant="whatsapp"
				size="lg"
			>
				<span class="icon-[lucide--message-circle] size-4"></span>
				Pedir por WhatsApp
			</Button>
			<Button href={appHref(UNPROTECTED_PAGE_ENDPOINTS.SHOP)} variant="outline" size="lg">
				Pedir en línea
			</Button>
		</div>

		<div class="mt-14 w-full border-t border-accent/10 pt-8 text-sm leading-relaxed">
			<p class="mb-2 text-[10.5px] font-semibold tracking-[0.18em] text-gold-ink uppercase">
				Horario
			</p>
			<p class="text-foreground">
				{#each COMPANY_DATA.HOURS as h, i (h.DAYS)}
					{#if i > 0}<br />{/if}{h.DAYS}: {h.TIME}
				{/each}
			</p>

			<p class="mt-6 mb-2 text-[10.5px] font-semibold tracking-[0.18em] text-gold-ink uppercase">
				Dónde estamos
			</p>
			<p class="text-foreground">
				{COMPANY_DATA.ADDRESS.LINE_1}<br />{COMPANY_DATA.ADDRESS.LINE_2}
			</p>
		</div>
	</div>
</Section>

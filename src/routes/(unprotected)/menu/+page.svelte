<script lang="ts">
	// LIBRARIES
	import { useQuery } from 'convex-svelte';
	import { api } from '@/convex/_generated/api';

	// CONFIG
	import { UNPROTECTED_PAGE_ENDPOINTS } from '@/config/pageEndpoints.js';
	import { COMPANY_DATA } from '@/shared/config.js';

	// UTILS
	import { appHref } from '@/utils/app-navigation.js';

	// COMPONENTS
	import SvelteHead from '@/components/ui/custom-components/svelte-head/svelte-head.svelte';
	import Section from '@/components/ui/custom-components/section/section.svelte';
	import { Button } from '@/components/ui/button/index.js';
	import { Card, CardDescription, CardTitle } from '@/components/ui/card/index.js';

	// TYPES
	import type { ShopCategoryRow } from '@/shared/features/productCategories/types/productCategoriesTypes';

	/**
	 * PDFs de los menús: viven en la carpeta `static` del proyecto y se sirven desde la raíz del sitio.
	 * `keywords` sirve para tomar la ilustración de la categoría de la tienda que corresponde.
	 */
	const MENUS = [
		{ label: 'Menú Vindima', href: '/menu-vindima.pdf', keywords: ['tabla'] },
		{ label: 'Tizanas', href: '/menu-tisanas.pdf', keywords: ['tizana', 'tisana'] },
		{ label: 'Café', href: '/menu-cafe.pdf', keywords: ['cafe'] }
	] as const;

	// Mismas categorías que la tienda: de ahí salen las ilustraciones.
	const categoriesQuery = useQuery(
		api.tables.productCategories.queries.fetchCategoriesSafe.fetchCategoriesSafe,
		{}
	);
	const categories = $derived((categoriesQuery.data ?? []) as ShopCategoryRow[]);

	const normalize = (text: string) =>
		text
			.normalize('NFD')
			.replace(/[\u0300-\u036f]/g, '')
			.toLowerCase();

	function imageFor(keywords: readonly string[]): string | null {
		const match = categories.find((category) =>
			keywords.some((keyword) => normalize(`${category.slug} ${category.name}`).includes(keyword))
		);
		return match?.image ?? null;
	}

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
	<div class="mx-auto flex max-w-4xl flex-col items-center text-center">
		<p class="mb-4 text-xs font-medium tracking-widest text-gold-ink uppercase">
			Para grandes anfitriones
		</p>
		<h1
			id="menu-heading"
			class="font-display text-4xl leading-none font-semibold tracking-wide text-accent uppercase sm:text-5xl"
		>
			Nuestro menú
		</h1>
		<p class="mt-6 mb-10 max-w-md text-[15px] leading-[1.8] text-muted-foreground">
			Revisa el menú de Vindima y haz tu pedido por WhatsApp o en línea.
		</p>

		<div class="grid w-full grid-cols-1 gap-6 sm:grid-cols-3">
			{#each MENUS as menu (menu.href)}
				{@const image = imageFor(menu.keywords)}
				<a
					href={menu.href}
					target="_blank"
					rel="noopener noreferrer"
					class="group block no-underline"
				>
					<Card
						class="h-full items-center gap-3 rounded-lg border-primary bg-card px-6 py-6 text-center shadow-brand-subtle transition-all duration-200 hover:-translate-y-1 hover:shadow-brand-lift"
					>
						<div class="flex h-36 w-full items-center justify-center">
							{#if image}
								<img
									src={image}
									alt={menu.label}
									class="max-h-36 w-auto object-contain"
									loading="lazy"
									decoding="async"
								/>
							{:else if !categoriesQuery.isLoading}
								<span class="icon-[lucide--file-text] size-16 text-primary/60" aria-hidden="true"
								></span>
							{/if}
						</div>

						<CardTitle
							class="font-display text-2xl font-semibold tracking-wide text-accent uppercase"
						>
							{menu.label}
						</CardTitle>
						<CardDescription class="text-xs leading-snug">Ver menú (PDF)</CardDescription>
					</Card>
				</a>
			{/each}
		</div>

		<p class="mt-12 mb-5 text-xs font-medium tracking-widest text-gold-ink uppercase">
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

		<div
			class="mx-auto mt-14 w-full max-w-2xl border-t border-accent/10 pt-8 text-sm leading-relaxed"
		>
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

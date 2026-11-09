<script lang="ts">
	import '../app.css';
	import 'lenis/dist/lenis.css';
	import '@fontsource-variable/dm-sans';
	import { onMount } from 'svelte';
	import gsap from 'gsap';
	import type Lenis from 'lenis';
	import { PrismicPreview } from '@prismicio/svelte/kit';
	import { page } from '$app/stores';
	import { repositoryName } from '$lib/prismicio';

	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';

	onMount(() => {
		let active = true;
		let lenis: Lenis | undefined;
		let tickerCallback: ((time: number) => void) | undefined;
		let removeScrollListener: (() => void) | undefined;

		void Promise.all([import('lenis'), import('gsap/dist/ScrollTrigger')])
			.then(([{ default: LenisClass }, { ScrollTrigger }]) => {
				if (!active) return;

				gsap.registerPlugin(ScrollTrigger);
				lenis = new LenisClass({
					autoRaf: false,
					anchors: true,
					stopInertiaOnNavigate: true
				});
				removeScrollListener = lenis.on('scroll', ScrollTrigger.update);

				tickerCallback = (time) => lenis?.raf(time * 1000);
				gsap.ticker.add(tickerCallback);
				gsap.ticker.lagSmoothing(0);
				ScrollTrigger.refresh();
			})
			.catch((error: unknown) => {
				console.error('Failed to initialize Lenis smooth scrolling', error);
			});

		return () => {
			active = false;
			if (tickerCallback) gsap.ticker.remove(tickerCallback);
			removeScrollListener?.();
			lenis?.destroy();
		};
	});
</script>

<svelte:head>
	<title>{$page.data.title}</title>
	{#if $page.data.meta_description}
		<meta name="description" content={$page.data.meta_description} />
	{/if}
	{#if $page.data.meta_title}
		<meta name="og:title" content={$page.data.meta_title} />
	{/if}
	{#if $page.data.meta_image}
		<meta name="og:image" content={$page.data.meta_image} />
		<meta name="twitter:card" content="summary_large_image" />
	{/if}
</svelte:head>

<Header settings={$page.data.settings} />

<main>
	<slot />
</main>

<Footer settings={$page.data.settings} />

<PrismicPreview {repositoryName} />

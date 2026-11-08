<script lang="ts">
	import Bounded from '$lib/components/Bounded.svelte';
	import ButtonLink from '$lib/components/ButtonLink.svelte';
	import TriangleGrid from '$lib/components/TriangleGrid.svelte';
	import { asText, type Content } from '@prismicio/client';
	import { PrismicImage, PrismicText } from '@prismicio/svelte';

	import { onMount } from 'svelte';
	import gsap from 'gsap';

	export let slice: Content.HeroSlice;

	let root: HTMLDivElement;
	$: bodyWords = asText(slice.primary.body).split(/(\s+)/).filter(Boolean);

	onMount(() => {
		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		let active = true;
		const ctx = gsap.context(() => {
			if (prefersReducedMotion) {
				gsap.set('.hero__image, .hero__heading, .hero__body, .hero__button', {
					opacity: 1,
					clearProps: 'transform'
				});
				gsap.set('.hero__glow', { opacity: 1, clearProps: 'transform' });
				return;
			}

			const t1 = gsap.timeline({
				defaults: {
					ease: 'power2.inOut'
				}
			});

			t1.fromTo('.hero__image', { y: 100 }, { y: 0, opacity: 1, duration: 0.5 }, '+=0.3');
			t1.fromTo('.hero__heading', { scale: 0.5 }, { scale: 1, opacity: 1, duration: 1.4 });
			t1.fromTo('.hero__body', { y: 20 }, { y: 0, opacity: 1, duration: 1.2 }, '-=0.6');
			t1.fromTo('.hero__button', { scale: 1.5 }, { scale: 1, opacity: 1, duration: 1.3 }, '-=0.8');
			t1.fromTo('.hero__glow', { scale: 0.5 }, { scale: 1, opacity: 1, duration: 1.2 }, '-=1');

			gsap.to('.hero__glow__one', {
				ease: 'power2.inOut',
				repeat: -1,
				keyframes: [
					{ top: '0%', left: '33%', duration: 0 },
					{ top: '33%', left: '33%', duration: 2 },
					{ top: '33%', left: '0%', duration: 3 },
					{ top: '0%', left: '0%', duration: 2 },
					{ top: '0%', left: '33%', duration: 3 }
				]
			});

			gsap.to('.hero__glow__two', {
				ease: 'power2.inOut',
				repeat: -1,
				keyframes: [
					{ top: '33%', left: '0%', duration: 0 },
					{ top: '0%', left: '0%', duration: 2 },
					{ top: '0%', left: '33%', duration: 3 },
					{ top: '33%', left: '33%', duration: 2 },
					{ top: '33%', left: '0%', duration: 3 }
				]
			});
		}, root);

		if (!prefersReducedMotion) {
			void import('gsap/dist/ScrollTrigger').then(({ ScrollTrigger }) => {
				if (!active) return;
				gsap.registerPlugin(ScrollTrigger);
				ctx.add(() => {
					gsap.to('.reveal-word', {
						color: '#f5f5f7',
						ease: 'none',
						stagger: 0.5,
						scrollTrigger: {
							trigger: '.reveal-text',
							start: 'top 78%',
							end: 'bottom 55%',
							scrub: true
						}
					});
				});
			});
		}

		return () => {
			active = false;
			ctx.revert();
		};
	});
</script>

<Bounded data-slice-type={slice.slice_type} data-slice-variation={slice.variation}>
	<div bind:this={root} class="relative text-center">
		<TriangleGrid />

		{#if slice.primary.image}
			<div class="glass-container hero__image m-auto mt-5 w-fit max-w-full opacity-0">
				<div
					class="hero__glow hero__glow__one absolute left-1/3 top-0 -z-10 h-2/3 w-2/3 bg-violet-700/50 opacity-0 mix-blend-screen blur-[120px] filter md:blur-3xl"
				></div>
				<div
					class="hero__glow hero__glow__two absolute left-0 top-1/3 -z-10 h-2/3 w-2/3 bg-orange-600/50 opacity-0 mix-blend-screen blur-[120px] filter md:blur-3xl"
				></div>
				<PrismicImage class="w-72 max-w-full rounded-lg md:w-80" field={slice.primary.image} />
			</div>
		{/if}
		{#if slice.primary.heading}
			<h1 class="hero__heading mx-auto mt-5 max-w-4xl text-balance text-4xl font-medium md:text-6xl">
				<PrismicText field={slice.primary.heading} />
			</h1>
		{/if}

		{#if slice.primary.body}
			<p class="hero__body reveal-text mx-auto mt-6 max-w-xl text-balance text-gray-300 opacity-0">
				{#each bodyWords as segment, index (index)}
					{#if /^\s+$/.test(segment)}
						{segment}
					{:else}
						<span class="reveal-word text-gray-500">{segment}</span>
					{/if}
				{/each}
			</p>
		{/if}

		{#if slice.primary.button_link}
			<ButtonLink class="hero__button mt-8 opacity-0" field={slice.primary.button_link}>
				{slice.primary.button_lable}
			</ButtonLink>
			<ButtonLink class="hero__button mt-8 opacity-0" field={slice.primary.cv_file}>
				{slice.primary.cv_lable}
			</ButtonLink>
		{/if}
	</div>
</Bounded>

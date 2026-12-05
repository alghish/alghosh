<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	import type { Content } from '@prismicio/client';
	import { PrismicImage, PrismicLink, PrismicRichText, PrismicText } from '@prismicio/svelte';

	import PhPresentationChartLight from '~icons/ph/presentation-chart-light';
	import PhArrowsClockwise from '~icons/ph/arrows-clockwise';

	export let slice: Content.ShowcaseSlice;

	let root: HTMLElement;

	const icons = {
		Screen: PhArrowsClockwise,
		Monitor: PhPresentationChartLight
	};

	const cardGradients = [
		'from-[#253a66] via-[#126b8a] to-[#52a8b1]',
		'from-[#442a68] via-[#6e3d88] to-[#c05a82]',
		'from-[#173e35] via-[#27785e] to-[#8ebf70]',
		'from-[#5a321f] via-[#a85b32] to-[#d89a50]'
	];

	onMount(() => {
		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (prefersReducedMotion) return;

		let active = true;
		const ctx = gsap.context(() => {}, root);

		void import('gsap/dist/ScrollTrigger').then(({ ScrollTrigger }) => {
			if (!active) return;
			gsap.registerPlugin(ScrollTrigger);

			ctx.add(() => {
				gsap.from('.cs-head > *', {
					opacity: 0,
					y: 40,
					duration: 0.9,
					ease: 'power3.out',
					stagger: 0.12,
					scrollTrigger: { trigger: '.cs-head', start: 'top 82%' }
				});

				const cards = gsap.utils.toArray<HTMLElement>('.cs-card');
				for (const [i, card] of cards.entries()) {
					if (i < cards.length - 1) {
						gsap.to(card, {
							scale: 0.9,
							opacity: 0.4,
							ease: 'none',
							scrollTrigger: {
								trigger: cards[i + 1],
								start: 'top 80%',
								end: 'top 20%',
								scrub: true
							}
						});
					}
				}
			});
		});

		return () => {
			active = false;
			ctx.revert();
		};
	});
</script>

<section
	id="case-studies"
	bind:this={root}
	data-slice-type={slice.slice_type}
	data-slice-variation={slice.variation}
	class="relative bg-[#f5f5f7] px-6 pb-32 pt-28 text-[#1d1d1f] sm:pt-36"
>
	<div class="cs-head mx-auto mb-16 max-w-[1080px] text-center">
		<p class="mb-3 text-[15px] font-semibold tracking-[0.08em] text-[#0071e3] sm:text-[17px]">
			Deep dives
		</p>
		{#if slice.primary.heading}
			<h2
				class="text-balance text-[40px] font-semibold leading-[1.05] tracking-[-0.04em] text-[#1d1d1f] sm:text-[64px]"
			>
				<PrismicText field={slice.primary.heading} />
			</h2>
		{/if}
		<p class="mx-auto mt-5 max-w-[560px] text-balance text-[19px] leading-relaxed text-[#6e6e73] sm:text-[21px]">
			The thinking, trade-offs, and architecture behind the work.
		</p>
	</div>

	<div class="mx-auto max-w-[1000px]">
		{#each slice.primary.items as item, i (i)}
			<div class="sticky" style={`top: ${96 + i * 28}px; margin-bottom: 4rem`}>
				<article
					class={`cs-card relative grid min-h-[420px] grid-cols-1 items-center overflow-hidden rounded-[32px] bg-gradient-to-br ${cardGradients[i % cardGradients.length]} p-9 shadow-[0_30px_80px_-30px_rgba(0,0,0,0.5)] will-change-transform sm:grid-cols-2 sm:p-14`}
				>
					<div class="flex flex-col justify-center">
						{#if item.icon}
							<span
								class="mb-6 inline-flex h-12 w-12 items-center justify-center rounded-2xl bg-white/10 text-2xl text-white ring-1 ring-white/15"
							>
								<svelte:component this={icons[item.icon]} />
							</span>
						{/if}
						<span class="mb-3 text-[13px] font-medium uppercase tracking-[0.1em] text-white/55">
							 0{i + 1}
						</span>
						<h3 class="mb-5 text-[30px] font-semibold leading-tight tracking-[-0.02em] text-white sm:text-[40px]">
							<PrismicText field={item.subheading} />
						</h3>
						<div class="mb-8 max-w-[440px] text-[17px] leading-relaxed text-white/75 [&_p]:mb-0">
							<PrismicRichText field={item.body} />
						</div>
						{#if item.button_link}
							<PrismicLink
								field={item.button_link}
								class="inline-flex w-fit items-center gap-1 rounded-full bg-white px-6 py-3 text-[15px] font-medium text-[#1d1d1f] transition-transform hover:scale-[1.03]"
							>
								{item.button_lable || 'Learn more'}
								<span aria-hidden="true">›</span>
							</PrismicLink>
						{/if}
					</div>

					<div class="relative hidden items-center justify-center sm:flex">
						<div class="absolute h-64 w-64 rounded-full bg-white/10 blur-2xl"></div>
						{#if item.image}
							<PrismicImage
								field={item.image}
								class="relative h-44 w-44 object-contain opacity-90 drop-shadow-2xl lg:h-[20rem] lg:w-[30rem]"
								sizes="(max-width: 768px) 100vw, 50vw"
							/>
						{:else if item.icon}
							<svelte:component
								this={icons[item.icon]}
								class="relative h-44 w-44 text-white/90 drop-shadow-2xl lg:h-56 lg:w-56"
							/>
						{/if}
					</div>
				</article>
			</div>
		{/each}
	</div>
</section>

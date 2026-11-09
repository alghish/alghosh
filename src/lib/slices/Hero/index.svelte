<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	import { asText, type Content } from '@prismicio/client';
	import { PrismicImage, PrismicLink, PrismicText } from '@prismicio/svelte';

	export let slice: Content.HeroSlice;

	let root: HTMLElement;

	$: heading = asText(slice.primary.heading);
	$: bodyWords = asText(slice.primary.body).split(/(\s+)/).filter(Boolean);

	onMount(() => {
		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (prefersReducedMotion) return;

		let active = true;
		const ctx = gsap.context(() => {}, root);

		void import('gsap/dist/ScrollTrigger')
			.then(({ ScrollTrigger }) => {
				if (!active) return;
				gsap.registerPlugin(ScrollTrigger);

				ctx.add(() => {
					const timeline = gsap.timeline({ defaults: { ease: 'power3.out' } });

					timeline
						.from('.hero-glow', { opacity: 0, scale: 0.6, duration: 1.4 })
						.from('.hero-photo', { opacity: 0, y: 40, scale: 0.85, duration: 1.1 }, 0.15)
						.from('.hero-eyebrow', { opacity: 0, y: 24, duration: 0.9 }, 0.5)
						.from('.hero-sub', { opacity: 0, y: 24, duration: 0.9 }, 0.95)
						.from('.hero-cta', { opacity: 0, y: 20, duration: 0.8, stagger: 0.1 }, 1.1)
						.from('.hero-scroll', { opacity: 0, duration: 0.8 }, 1.4);

					gsap.set('.reveal-word', { color: '#86868b' });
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
			})
			.catch((error: unknown) => {
				console.error('Failed to initialize Hero scroll animations', error);
			});

		return () => {
			active = false;
			ctx.revert();
		};
	});
</script>

<section
	id="top"
	bind:this={root}
	data-slice-type={slice.slice_type}
	data-slice-variation={slice.variation}
	class="relative flex min-h-screen items-center justify-center overflow-hidden bg-black text-white"
>
	<div
		class="hero-glow pointer-events-none absolute left-1/2 top-1/2 h-[680px] w-[680px] -translate-x-1/2 -translate-y-1/2 rounded-full bg-[radial-gradient(circle,rgba(41,151,255,0.22),transparent_62%)] blur-[20px]"
	></div>
	<div
		class="hero-glow pointer-events-none absolute right-[12%] top-[22%] h-[360px] w-[360px] rounded-full bg-[radial-gradient(circle,rgba(191,90,242,0.18),transparent_60%)] blur-[30px]"
	></div>
	<div
		class="hero-glow pointer-events-none absolute bottom-[12%] left-[12%] h-[320px] w-[320px] rounded-full bg-[radial-gradient(circle,rgba(255,111,145,0.14),transparent_60%)] blur-[30px]"
	></div>

	<div
		class="pointer-events-none absolute inset-0 opacity-[0.05]"
		style="background-image: linear-gradient(rgba(255,255,255,0.6) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,0.6) 1px,transparent 1px); background-size: 60px 60px; mask-image: radial-gradient(circle at center, black, transparent 75%); -webkit-mask-image: radial-gradient(circle at center, black, transparent 75%)"
	></div>

	<div class="hero-inner relative z-10 flex flex-col items-center px-6 py-24 text-center">
		{#if slice.primary.image}
			<div class="hero-photo relative mb-9">
				<div
					class="absolute -inset-5 rounded-full bg-[radial-gradient(circle,rgba(41,151,255,0.45),transparent_70%)] blur-xl"
				></div>
				<PrismicImage
					field={slice.primary.image}
					class="relative h-[132px] w-[132px] rounded-full object-cover shadow-[0_20px_60px_-15px_rgba(41,151,255,0.5)] ring-1 ring-white/15 sm:h-[150px] sm:w-[150px]"
					sizes="150px"
				/>
			</div>
		{/if}

		<p class="hero-eyebrow mb-3 text-[15px] font-semibold tracking-[0.08em] text-[#2997ff] sm:text-[19px]">
			Hello, I'm
		</p>

		{#if slice.primary.heading}
			<h1
				class="text-balance bg-gradient-to-b from-[#f5f5f7] to-[#86868b] bg-clip-text text-[15vw] font-semibold leading-[0.95] tracking-[-0.05em] text-transparent sm:text-[88px] md:text-[112px]"
				aria-label={heading}
			>
				<PrismicText field={slice.primary.heading} />
			</h1>
		{/if}

		{#if slice.primary.body}
			<p
				class="hero-sub reveal-text mt-6 max-w-[640px] text-balance text-[19px] leading-relaxed text-[#a1a1a6] sm:text-[21px]"
			>
				{#each bodyWords as segment, index (index)}
					{#if /^\s+$/.test(segment)}
						{segment}
					{:else}
						<span class="reveal-word text-gray-500">{segment}</span>
					{/if}
				{/each}
			</p>
		{/if}

		<div class="hero-cta-wrap mt-9 flex flex-wrap items-center justify-center gap-x-7 gap-y-4">
			{#if slice.primary.button_link}
				<PrismicLink
					field={slice.primary.button_link}
					class="hero-cta inline-flex items-center rounded-full bg-white px-6 py-3 text-[15px] font-medium text-[#1d1d1f] transition-colors hover:bg-[#e5e5ea]"
				>
					{slice.primary.button_lable}
				</PrismicLink>
			{/if}
			{#if slice.primary.cv_file}
				<PrismicLink
					field={slice.primary.cv_file}
					class="hero-cta inline-flex items-center gap-1 rounded-full border border-white/25 px-6 py-3 text-[15px] font-medium text-white transition-colors hover:border-white/50 hover:bg-white/5"
				>
					{slice.primary.cv_lable}
					<span aria-hidden="true">›</span>
				</PrismicLink>
			{/if}
		</div>
	</div>

	<div class="hero-scroll absolute bottom-9 left-1/2 z-10 flex -translate-x-1/2 flex-col items-center gap-2">
		<span class="text-[12px] tracking-[0.08em] text-white/40">Scroll</span>
		<span class="flex h-7 w-[18px] items-start justify-center rounded-full border border-white/25 p-1">
			<span class="h-2 w-[2px] animate-bounce rounded-full bg-white/60"></span>
		</span>
	</div>
</section>

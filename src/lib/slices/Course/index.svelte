<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	import type { Content } from '@prismicio/client';
	import { PrismicImage, PrismicLink, PrismicRichText, PrismicText } from '@prismicio/svelte';

	export let slice: Content.CourseSlice;

	let root: HTMLElement;
	let pin: HTMLDivElement;
	let track: HTMLDivElement;
	let bar: HTMLDivElement;

	onMount(() => {
		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (prefersReducedMotion) return;

		let active = true;
		const ctx = gsap.context(() => {}, root);

		void import('gsap/dist/ScrollTrigger').then(({ ScrollTrigger }) => {
			if (!active) return;
			gsap.registerPlugin(ScrollTrigger);

			ctx.add(() => {
				gsap.from('.courses-head > *', {
					opacity: 0,
					y: 40,
					duration: 0.9,
					ease: 'power3.out',
					stagger: 0.12,
					scrollTrigger: { trigger: '.courses-head', start: 'top 82%' }
				});

				const getDistance = () => Math.max(0, track.scrollWidth - window.innerWidth + 48);

				gsap.to(track, {
					x: () => -getDistance(),
					ease: 'none',
					scrollTrigger: {
						trigger: pin,
						start: 'top top',
						end: () => `+=${getDistance()}`,
						pin: true,
						scrub: true,
						invalidateOnRefresh: true,
						onUpdate: (self) => {
							gsap.set(bar, { scaleX: self.progress });
						}
					}
				});
			});
		});

		return () => {
			active = false;
			ctx.revert();
		};
	});
</script>

<section
	id="courses"
	bind:this={root}
	data-slice-type={slice.slice_type}
	data-slice-variation={slice.variation}
	class="relative w-full min-w-0 overflow-x-clip bg-black text-white"
>
	<div class="courses-head px-6 pb-12 pt-28 text-center sm:pt-36">
		<p class="mb-3 text-[15px] font-semibold tracking-[0.08em] text-[#2997ff] sm:text-[17px]">
			Always learning
		</p>
		<h2
			class="text-balance text-[40px] font-semibold leading-[1.05] tracking-[-0.04em] text-[#f5f5f7] sm:text-[64px]"
		>
			{#if slice.primary.heading}
				<PrismicText field={slice.primary.heading} />
			{:else}
				Courses &amp; craft.
			{/if}
		</h2>
		<p class="mx-auto mt-5 max-w-[560px] text-balance text-[19px] leading-relaxed text-[#86868b] sm:text-[21px]">
			A continuous investment in mastery — from machine learning to backend architecture.
		</p>
	</div>

	<div
		bind:this={pin}
		class="course-pin relative flex h-screen w-full min-w-0 flex-col justify-center overflow-hidden"
	>
		<div bind:this={track} class="course-track flex w-max gap-6 px-6 will-change-transform sm:px-12">
			{#each slice.primary.course as item, i (i)}
				<PrismicLink
					field={item.link}
					class="group relative flex h-[460px] w-[300px] shrink-0 flex-col overflow-hidden rounded-[28px] border border-white/10 bg-[#161617] text-left sm:w-[360px]"
				>
					<div class="course-image relative h-[200px] shrink-0 overflow-hidden bg-[#202023]">
						{#if item.image}
							<PrismicImage
								field={item.image}
								class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-110"
								sizes="(max-width: 640px) 300px, 360px"
							/>
						{/if}
						<div class="absolute inset-0 bg-gradient-to-t from-[#161617] to-transparent"></div>
						<div
							class="absolute left-5 top-5 rounded-full bg-black/40 px-3 py-1 text-[12px] font-medium text-white/90 backdrop-blur"
						>
							<PrismicRichText field={item.coursedate} />
						</div>
					</div>

					<div class="flex flex-1 flex-col p-7">
						<span class="mb-2 text-[12px] font-medium text-white/40">
							{String(i + 1).padStart(2, '0')}
						</span>
						<h3 class="mb-3 text-[22px] font-semibold leading-tight tracking-[-0.02em] text-white">
							<PrismicText field={item.subheading} />
						</h3>
						<div class="mb-5 flex-1 text-[15px] leading-relaxed text-[#86868b] [&_p]:mb-0">
							<PrismicRichText field={item.description} />
						</div>
						<span
							class="inline-flex items-center gap-1 text-[15px] font-medium text-[#2997ff] transition-all group-hover:gap-2"
						>
							Course link
							<span aria-hidden="true">›</span>
						</span>
					</div>
				</PrismicLink>
			{/each}
		</div>

		<div class="mx-auto mt-12 h-[3px] w-[200px] overflow-hidden rounded-full bg-white/10">
			<div
				bind:this={bar}
				class="h-full w-full origin-left scale-x-0 rounded-full bg-white/70"
			></div>
		</div>
	</div>
</section>

<style>
	@media (prefers-reduced-motion: reduce) {
		.course-pin {
			height: auto;
			min-height: 0;
			overflow-x: auto;
			padding-bottom: 1.5rem;
		}

		.course-track {
			transform: none !important;
		}
	}
</style>

<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	import type { Content } from '@prismicio/client';
	import { PrismicImage, PrismicLink, PrismicRichText, PrismicText } from '@prismicio/svelte';
	import clsx from 'clsx';

	import GoldText from './GoldText.svelte';
	import Heading2 from '$lib/components/Heading2.svelte';

	export let slice: Content.ProjectSlice;

	let root: HTMLElement;

	onMount(() => {
		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (prefersReducedMotion) return;

		let active = true;
		const ctx = gsap.context(() => {}, root);

		void import('gsap/dist/ScrollTrigger').then(({ ScrollTrigger }) => {
			if (!active) return;
			gsap.registerPlugin(ScrollTrigger);

			ctx.add(() => {
				gsap.from('.proj-head > *', {
					opacity: 0,
					y: 40,
					duration: 0.9,
					ease: 'power3.out',
					stagger: 0.12,
					scrollTrigger: { trigger: '.proj-head', start: 'top 80%' }
				});

				for (const card of gsap.utils.toArray<HTMLElement>('.proj-card')) {
					gsap.from(card, {
						opacity: 0,
						y: 70,
						scale: 0.94,
						duration: 1,
						ease: 'power3.out',
						scrollTrigger: { trigger: card, start: 'top 88%' }
					});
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
	id="projects"
	bind:this={root}
	data-slice-type={slice.slice_type}
	data-slice-variation={slice.variation}
	class="relative bg-[#f5f5f7] px-6 py-28 text-[#1d1d1f] sm:py-36"
>
	<div class="mx-auto max-w-[1080px]">
		<div class="proj-head mb-14 text-center">
			<p class="mb-3 text-[15px] font-semibold tracking-[0.08em] text-[#0071e3] sm:text-[17px]">
				My Code
			</p>
			<div class="proj-title">
				<PrismicRichText
					field={slice.primary.heading}
					components={{ em: GoldText, heading2: Heading2 }}
				/>
			</div>
			{#if slice.primary.body}
				<div class="proj-description mx-auto mt-5 max-w-[560px] text-balance text-[19px] leading-relaxed text-[#6e6e73] sm:text-[21px]">
					<PrismicRichText field={slice.primary.body} components={{ em: GoldText }} />
				</div>
			{/if}
		</div>

		<div class="grid grid-cols-1 gap-6 md:grid-cols-2">
			{#each slice.primary.items as item, i (i)}
				<article
					class={clsx(
						'proj-card group relative flex flex-col overflow-hidden rounded-[24px] bg-white shadow-[0_2px_20px_rgba(0,0,0,0.06)] transition-shadow duration-500 hover:shadow-[0_30px_60px_-20px_rgba(0,0,0,0.25)]'
					)}
				>
					<div
						class="proj-thumbnail relative flex h-[180px] items-center justify-center overflow-hidden bg-gradient-to-br from-[#dbeafe] via-[#e8eaf4] to-[#fce7f3] sm:h-[200px]"
					>
						<div
							class="absolute inset-0 opacity-20"
							style="background-image: radial-gradient(circle at 1px 1px, #64748b 1px, transparent 0); background-size: 20px 20px"
						></div>
						<div
							class="absolute -right-12 -top-20 h-56 w-56 rounded-full border-[35px] border-white/40"
						></div>
						<div
							class="absolute -bottom-28 -left-14 h-64 w-64 rounded-full border-[40px] border-white/40"
						></div>
						{#if item.image}
							<PrismicImage
								field={item.image}
								class="relative z-10 h-full w-full object-contain p-8 transition-transform duration-500 group-hover:scale-105"
								sizes="(max-width: 768px) 100vw, 50vw"
							/>
						{/if}
					</div>

					<div class="flex flex-1 flex-col p-6 sm:p-7">
						<p class="relative mb-2 text-[13px] font-medium uppercase tracking-[0.08em] text-[#86868b]">
							Project {String(i + 1).padStart(2, '0')}
						</p>
						<h3
							class="relative mb-3 text-[24px] font-semibold tracking-[-0.02em] text-[#1d1d1f] sm:text-[28px]"
						>
							<PrismicText field={item.title} />
						</h3>
						<div
							class="relative mb-7 flex-1 text-[16px] leading-relaxed text-[#6e6e73] [&_p]:mb-3 [&_p:last-child]:mb-0"
						>
							<PrismicRichText field={item.body} components={{ em: GoldText }} />
						</div>
						{#if item.web_link}
							<PrismicLink
								field={item.web_link}
								class="relative inline-flex w-fit items-center gap-1 text-[16px] font-medium text-[#0071e3] transition-all group-hover:gap-2"
							>
								{item.web_lable || 'Learn more'}
								<span aria-hidden="true">›</span>
							</PrismicLink>
						{/if}
					</div>
				</article>
			{/each}
		</div>

		{#if slice.primary.label}
			<div class="mt-12 text-center">
				<PrismicLink
					field={slice.primary.projects_page}
					class="inline-flex items-center gap-1 rounded-full border border-[#d2d2d7] px-6 py-3 text-[17px] font-medium text-[#0066cc] transition-colors hover:border-[#0071e3]"
				>
					{slice.primary.label}
					<span aria-hidden="true">›</span>
				</PrismicLink>
			</div>
		{/if}
	</div>
</section>

<style>
	.proj-title :global(h2) {
		margin: 0 auto;
		max-width: 1080px;
		color: #1d1d1f;
		font-size: 40px;
		font-weight: 600;
		line-height: 1.05;
		letter-spacing: -0.04em;
	}

	.proj-description :global(p:last-child) {
		margin-bottom: 0;
	}

	@media (min-width: 640px) {
		.proj-title :global(h2) {
			font-size: 64px;
		}
	}
</style>

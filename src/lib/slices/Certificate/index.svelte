<script lang="ts">
	import type { Content } from '@prismicio/client';
	import { PrismicImage, PrismicRichText, PrismicText } from '@prismicio/svelte';

	export let slice: Content.CertificateSlice;
</script>

<section
	id="certificates"
	data-slice-type={slice.slice_type}
	data-slice-variation={slice.variation}
	class="bg-black px-6 py-28 text-white sm:py-36"
>
	<div class="mx-auto max-w-[1080px]">
		<p class="mb-3 text-center text-[17px] font-semibold text-[#2997ff]">Recognition</p>
		<h2
			class="mb-14 text-center text-[40px] font-semibold tracking-[-0.04em] text-[#f5f5f7] sm:text-[64px]"
		>
			<PrismicText field={slice.primary.heading} />
		</h2>
		{#if slice.primary.body}
			<div class="mx-auto -mt-8 mb-12 max-w-[560px] text-center text-[16px] leading-relaxed text-[#86868b]">
				<PrismicRichText field={slice.primary.body} />
			</div>
		{/if}

		<div class="mb-12 flex justify-center">
			<a
				href="https://www.credly.com/users/mohamad-alghish/badges"
				target="_blank"
				rel="noopener noreferrer"
				aria-label="View all certification badges on Credly (opens in a new tab)"
				class="inline-flex min-h-11 items-center gap-2 rounded-full bg-[#2997ff] px-5 py-3 text-[15px] font-medium text-white transition-colors hover:bg-[#147ce5] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white"
			>
				View all badges on Credly
				<span aria-hidden="true">↗</span>
			</a>
		</div>

		<div class="grid gap-6 md:grid-cols-2">
			{#each slice.primary.cert as item, i (i)}
				<article
					class="group flex items-center gap-7 rounded-[28px] border border-white/10 bg-[#161617] p-8 sm:p-10"
				>
					<div class="relative h-24 w-24 shrink-0">
						<div
							class="certificate-glow absolute -inset-2 rounded-full bg-orange-500/60 blur-2xl transition-opacity duration-500 group-hover:opacity-80"
						></div>
						<div
							class="certificate-glow absolute -inset-2 rounded-full bg-violet-500/60 blur-2xl transition-opacity duration-500 group-hover:opacity-80"
						></div>
						<a
							data-fancybox="gallery"
							href={item.image.url}
							data-caption={item.image.alt || 'Certificate'}
							class="relative z-10 block h-full w-full"
						>
							<PrismicImage
								field={item.image}
								class="h-full w-full rounded-xl object-contain"
								sizes="96px"
							/>
						</a>
					</div>
					<div class="min-w-0">
						<h3 class="text-[21px] font-semibold leading-tight tracking-[-0.02em] text-white sm:text-[25px]">
							<PrismicText field={item.subheading} />
						</h3>
						<div class="mt-2 text-[14px] leading-relaxed text-[#86868b] [&_p]:mb-2 [&_p:last-child]:mb-0">
							<PrismicRichText field={item.description} />
						</div>
					</div>
				</article>
			{/each}
		</div>
	</div>
</section>

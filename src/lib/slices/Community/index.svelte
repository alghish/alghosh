<script lang="ts">
	import { asText, isFilled, type Content } from '@prismicio/client';
	import { PrismicImage, PrismicLink, PrismicRichText } from '@prismicio/svelte';

	export let slice: Content.CommunitySlice;

	type Role = 'Speaker' | 'Volunteer';
	type Filter = 'All' | Role;

	interface CommunityEntry {
		id: string;
		item: Content.CommunitySliceDefaultPrimaryListItem;
		role: Role;
		tags: string[];
		hasImage: boolean;
		hasLink: boolean;
		linkLabel: string;
		eyebrow: string;
		dateMain: string;
		taglineText: string;
	}

	const pad = (n: number) => String(n).padStart(2, '0');

	function inferRole(item: Content.CommunitySliceDefaultPrimaryListItem): Role {
		const taglineText = (item.tagline ?? '').toLowerCase();
		const tagsText = asText(item.tags).toLowerCase();
		const primaryText = `${taglineText} ${tagsText}`;

		if (
			/\b(volunteer|volunteering|organizer|organiser|mentor|staff|crew|helper)\b/.test(primaryText)
		) {
			return 'Volunteer';
		}
		if (/\b(speaker|speaking|talk|keynote|workshop|panel|session)\b/.test(primaryText)) {
			return 'Speaker';
		}

		const bodyText = `${item.name ?? ''} ${asText(item.description)}`.toLowerCase();
		if (/\b(volunteer|volunteering|organizer|organiser)\b/.test(bodyText)) {
			return 'Volunteer';
		}
		return 'Speaker';
	}

	function parseTags(tagsField: Content.CommunitySliceDefaultPrimaryListItem['tags']): string[] {
		if (!isFilled.richText(tagsField)) return [];
		return tagsField
			.map((block) => ('text' in block && typeof block.text === 'string' ? block.text : ''))
			.filter(Boolean)
			.flatMap((text) => text.split(','))
			.map((tag) => tag.trim())
			.filter(Boolean);
	}

	function splitDate(rawDate: string | null | undefined): { eyebrow: string; main: string } {
		const value = (rawDate ?? '').trim();
		if (!value) return { eyebrow: 'Event', main: '—' };

		const yearMatch = value.match(/\b(19|20)\d{2}\b/);
		if (!yearMatch) return { eyebrow: 'Date', main: value };

		const year = yearMatch[0];
		const rest = value
			.replace(year, '')
			.replace(/[,\s]+$/g, '')
			.replace(/^[,\s]+/g, '')
			.trim();
		return { eyebrow: rest || 'Year', main: year };
	}

	function reveal(node: HTMLElement) {
		if (
			typeof window === 'undefined' ||
			window.matchMedia('(prefers-reduced-motion: reduce)').matches ||
			!('IntersectionObserver' in window)
		) {
			node.classList.add('is-visible');
			return {};
		}

		const observer = new IntersectionObserver(
			(entries) => {
				for (const entry of entries) {
					if (entry.isIntersecting) {
						node.classList.add('is-visible');
						observer.unobserve(node);
					}
				}
			},
			{ threshold: 0.12, rootMargin: '0px 0px -32px 0px' }
		);

		observer.observe(node);

		return {
			destroy() {
				observer.disconnect();
			}
		};
	}

	let filter: Filter = 'All';

	$: rawList = slice.primary?.list ?? [];

	$: entries = rawList.map((item, idx): CommunityEntry => {
		const role = inferRole(item);
		const { eyebrow, main } = splitDate(item.date);
		const taglineRaw = (item.tagline ?? '').trim();
		const taglineText = taglineRaw.toLowerCase() === role.toLowerCase() ? '' : taglineRaw;
		const hasLink = isFilled.link(item.link);
		const linkLabel =
			hasLink && 'text' in item.link && typeof item.link.text === 'string' && item.link.text.trim()
				? item.link.text.trim()
				: 'View details';

		return {
			id: `${item.name ?? 'event'}-${idx}`,
			item,
			role,
			tags: parseTags(item.tags),
			hasImage: isFilled.image(item.image),
			hasLink,
			linkLabel,
			eyebrow,
			dateMain: main,
			taglineText
		};
	});

	$: talks = entries.filter((e) => e.role === 'Speaker').length;
	$: volunteering = entries.filter((e) => e.role === 'Volunteer').length;

	$: speakerEvent =
		entries.find((e) => e.role === 'Speaker' && e.hasImage) ?? entries.find((e) => e.hasImage);
	$: volunteerEvent =
		entries.find((e) => e.role === 'Volunteer' && e.hasImage) ??
		entries.find((e) => e.hasImage && e.id !== speakerEvent?.id);

	$: stats = [
		{ value: pad(entries.length), label: 'Community events' },
		{ value: pad(talks), label: 'Talks delivered' },
		{ value: pad(volunteering), label: 'Times volunteered' }
	];

	$: filters = [
		{ key: 'All' as Filter, count: entries.length, dot: '' },
		{ key: 'Speaker' as Filter, count: talks, dot: 'bg-[#e05a33]' },
		{ key: 'Volunteer' as Filter, count: volunteering, dot: 'bg-[#0f766e]' }
	];

	$: visible = filter === 'All' ? entries : entries.filter((e) => e.role === filter);
</script>

<div
	data-slice-type={slice.slice_type}
	data-slice-variation={slice.variation}
	class="community-slice bg-[#fbfaf7] text-[#141413]"
>
	<!-- Hero -->
	<section class="relative overflow-hidden">
		<div
			aria-hidden="true"
			class="dot-grid pointer-events-none absolute inset-0 [mask-image:radial-gradient(ellipse_70%_60%_at_70%_40%,#000_30%,transparent_75%)] [-webkit-mask-image:radial-gradient(ellipse_70%_60%_at_70%_40%,#000_30%,transparent_75%)]"
		></div>

		<div
			class="relative mx-auto grid max-w-6xl items-center gap-16 px-6 pb-20 pt-16 sm:pt-24 lg:grid-cols-[1.05fr_0.95fr] lg:gap-10 lg:pb-28"
		>
			<!-- Copy -->
			<div>
				<div
					class="animate-fade-up inline-flex items-center gap-2.5 rounded-full border border-[#141413]/10 bg-white/70 py-1.5 pl-2.5 pr-4 text-[13px] font-medium text-[#141413]/70 backdrop-blur"
					style="animation-delay: 50ms"
				>
					<span class="relative flex h-2 w-2">
						<span
							class="animate-ping2 absolute inline-flex h-full w-full rounded-full bg-[#e05a33]"
						></span>
						<span class="relative inline-flex h-2 w-2 rounded-full bg-[#e05a33]"></span>
					</span>
					Community · Speaker &amp; Volunteer
				</div>

				<h1
					class="animate-fade-up mt-7 text-balance text-[44px] font-semibold leading-[1.02] tracking-[-0.045em] sm:text-[64px] lg:text-[72px]"
					style="animation-delay: 120ms"
				>
					From the community,{' '}
					<span class="font-serif text-[1.08em] font-normal italic tracking-[-0.02em] text-[#e05a33]">
						for the community.
					</span>
				</h1>

				<p
					class="animate-fade-up mt-6 max-w-[520px] text-pretty text-[18px] leading-relaxed text-[#141413]/60 sm:text-[19px]"
					style="animation-delay: 200ms"
				>
					I come from the developer community, and I'm happy to give back to it, on stage as a
					speaker and behind the scenes as a volunteer. Here's every stop on the journey so far.
				</p>

				<dl
					class="animate-fade-up mt-10 grid max-w-[520px] grid-cols-3 divide-x divide-[#141413]/10 border-y border-[#141413]/10"
					style="animation-delay: 280ms"
				>
					{#each stats as s (s.label)}
						<div class="px-4 py-5 first:pl-0">
							<dt class="sr-only">{s.label}</dt>
							<dd class="text-[34px] font-semibold leading-none tracking-[-0.04em] sm:text-[40px]">
								{s.value}
							</dd>
							<dd class="mt-2 text-[13px] leading-snug text-[#141413]/50">{s.label}</dd>
						</div>
					{/each}
				</dl>

				<a
					href="#journey"
					class="animate-fade-up group mt-10 inline-flex items-center gap-3 text-[15px] font-medium text-[#141413]/80 transition-colors hover:text-[#141413]"
					style="animation-delay: 360ms"
				>
					<span
						class="flex h-10 w-10 items-center justify-center rounded-full border border-[#141413]/15 transition-all group-hover:border-[#141413] group-hover:bg-[#141413] group-hover:text-[#fbfaf7]"
					>
						<svg
							class="h-4 w-4"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
							aria-hidden="true"
						>
							<path d="M12 5v14" />
							<path d="m19 12-7 7-7-7" />
						</svg>
					</span>
					Explore the journey
				</a>
			</div>

			<!-- Collage -->
			<div
				class="animate-fade-up relative mx-auto h-[360px] w-full max-w-[520px] sm:h-[460px]"
				style="animation-delay: 260ms"
			>
				{#if speakerEvent}
					<figure
						class="absolute right-0 top-0 w-[84%] rotate-[2.5deg] overflow-hidden rounded-[28px] bg-[#141413] shadow-[0_40px_80px_-30px_rgba(0,0,0,0.45)] transition-transform duration-700 hover:rotate-0"
					>
						<PrismicImage
							field={speakerEvent.item.image}
							class="aspect-[4/3] w-full object-cover"
							sizes="(max-width: 640px) 84vw, 440px"
						/>
					</figure>
				{/if}

				{#if volunteerEvent}
					<figure
						class="absolute bottom-0 left-0 w-[64%] -rotate-[4deg] overflow-hidden rounded-[22px] border-[6px] border-[#fbfaf7] bg-[#141413] shadow-[0_30px_60px_-25px_rgba(0,0,0,0.5)] transition-transform duration-700 hover:rotate-0"
					>
						<PrismicImage
							field={volunteerEvent.item.image}
							class="aspect-[3/2] w-full object-cover"
							sizes="(max-width: 640px) 64vw, 340px"
						/>
					</figure>
				{/if}

				<div class="animate-float-slow absolute -left-2 top-10 sm:-left-6">
					<div
						class="flex items-center gap-2.5 rounded-2xl border border-[#141413]/5 bg-white py-2.5 pl-2.5 pr-4 shadow-[0_20px_40px_-20px_rgba(0,0,0,0.35)]"
					>
						<span
							class="flex h-8 w-8 items-center justify-center rounded-xl bg-[#e05a33] text-white"
						>
							<svg
								class="h-4 w-4"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
								aria-hidden="true"
							>
								<path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z" />
								<path d="M19 10v2a7 7 0 0 1-14 0v-2" />
								<line x1="12" x2="12" y1="19" y2="22" />
							</svg>
						</span>
						<span class="leading-tight">
							<span class="block text-[13px] font-semibold">On stage</span>
							<span class="block text-[12px] text-[#141413]/50">Sharing what I've built</span>
						</span>
					</div>
				</div>

				<div
					class="animate-float-slow absolute -right-1 bottom-8 sm:-right-4"
					style="animation-delay: 1.5s"
				>
					<div
						class="flex items-center gap-2.5 rounded-2xl border border-[#141413]/5 bg-white py-2.5 pl-2.5 pr-4 shadow-[0_20px_40px_-20px_rgba(0,0,0,0.35)]"
					>
						<span
							class="flex h-8 w-8 items-center justify-center rounded-xl bg-[#0f766e] text-white"
						>
							<svg
								class="h-4 w-4"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
								aria-hidden="true"
							>
								<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
								<circle cx="9" cy="7" r="4" />
								<path d="M22 21v-2a4 4 0 0 0-3-3.87" />
								<path d="M16 3.13a4 4 0 0 1 0 7.75" />
							</svg>
						</span>
						<span class="leading-tight">
							<span class="block text-[13px] font-semibold">Behind the scenes</span>
							<span class="block text-[12px] text-[#141413]/50">Helping events happen</span>
						</span>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- Journey -->
	<section
		id="journey"
		class="relative scroll-mt-6 border-t border-[#141413]/[0.07] bg-[#fbfaf7] py-24 sm:py-32"
	>
		<div class="mx-auto max-w-6xl px-6">
			<div
				use:reveal
				class="reveal flex flex-col gap-8 md:flex-row md:items-end md:justify-between"
			>
				<div>
					<p class="text-[13px] font-semibold uppercase tracking-[0.18em] text-[#141413]/40">
						The journey
					</p>
					<h2
						class="mt-3 text-balance text-[38px] font-semibold leading-[1.05] tracking-[-0.04em] sm:text-[52px]"
					>
						Every stage,{' '}
						<span class="font-serif font-normal italic tracking-[-0.01em]">every hallway.</span>
					</h2>
				</div>

				<div
					role="tablist"
					aria-label="Filter by role"
					class="inline-flex w-fit rounded-full border border-[#141413]/10 bg-white p-1 shadow-[0_1px_2px_rgba(0,0,0,0.04)]"
				>
					{#each filters as f (f.key)}
						{@const active = filter === f.key}
						<button
							type="button"
							role="tab"
							aria-selected={active}
							aria-controls="journey-list"
							on:click={() => (filter = f.key)}
							class="inline-flex items-center gap-2 rounded-full px-4 py-2 text-[14px] font-medium transition-all duration-300 {active
								? 'bg-[#141413] text-[#fbfaf7] shadow-sm'
								: 'text-[#141413]/60 hover:text-[#141413]'}"
						>
							{#if f.dot}
								<span class="h-1.5 w-1.5 rounded-full {f.dot}"></span>
							{/if}
							{f.key}
							<span
								class="rounded-full px-1.5 text-[11px] tabular-nums {active
									? 'bg-white/15 text-[#fbfaf7]'
									: 'bg-[#141413]/[0.06] text-[#141413]/50'}"
							>
								{f.count}
							</span>
						</button>
					{/each}
				</div>
			</div>

			<div id="journey-list" role="tabpanel" class="relative mt-16 sm:mt-20">
				<!-- Rail -->
				<span
					aria-hidden="true"
					class="absolute bottom-6 left-[10px] top-3 w-px bg-gradient-to-b from-[#141413]/20 via-[#141413]/15 to-transparent md:left-[174px]"
				></span>

				{#key filter}
					<ol class="space-y-16 sm:space-y-20">
						{#if visible.length === 0}
							<li
								use:reveal
								class="reveal relative grid gap-4 pl-10 md:grid-cols-[150px_1fr] md:gap-12 md:pl-0"
							>
								<span
									aria-hidden="true"
									class="absolute left-[3px] top-2 h-[15px] w-[15px] rounded-full border-2 border-[#141413]/25 bg-[#fbfaf7] md:left-[167px]"
								></span>
								<div class="md:text-right">
									<p class="text-[13px] font-medium uppercase tracking-[0.14em] text-[#141413]/40">
										Filter
									</p>
									<p
										class="mt-1 font-serif text-[40px] italic leading-none tracking-tight text-[#141413]/40 md:text-[52px]"
									>
										None
									</p>
								</div>
								<div
									class="flex flex-col items-start justify-between gap-4 rounded-[28px] border border-[#141413]/10 bg-white p-7 sm:flex-row sm:items-center sm:p-9 md:ml-6"
								>
									<p class="text-[15px] text-[#141413]/60">
										No {filter.toLowerCase()} entries recorded yet.
									</p>
									<button
										type="button"
										on:click={() => (filter = 'All')}
										class="inline-flex shrink-0 items-center gap-2 rounded-full bg-[#141413] px-4 py-2 text-[14px] font-medium text-[#fbfaf7] transition-opacity hover:opacity-90"
									>
										Show all events
									</button>
								</div>
							</li>
						{:else}
							{#each visible as entry, i (entry.id)}
								{@const isVolunteer = entry.role === 'Volunteer'}
								<li
									use:reveal
									class="reveal relative grid gap-4 pl-10 md:grid-cols-[150px_1fr] md:gap-12 md:pl-0"
									style="transition-delay: {Math.min(i, 4) * 60}ms"
								>
									<span
										aria-hidden="true"
										class="absolute left-[3px] top-2 h-[15px] w-[15px] rounded-full border-[3px] border-[#fbfaf7] shadow-sm md:left-[167px] {isVolunteer
											? 'bg-[#0f766e]'
											: 'bg-[#e05a33]'}"
									></span>

									<div class="md:text-right">
										<p
											class="text-[13px] font-medium uppercase tracking-[0.14em] text-[#141413]/40"
										>
											{entry.eyebrow}
										</p>
										<p
											class="mt-1 font-serif italic leading-none tracking-tight text-[#141413]/85 {entry
												.dateMain.length > 8
												? 'text-[28px] md:text-[32px]'
												: 'text-[40px] md:text-[52px]'}"
										>
											{entry.dateMain}
										</p>
										{#if entry.item.location}
											<p
												class="mt-2 inline-flex items-center gap-1.5 text-[13px] text-[#141413]/50 md:justify-end"
											>
												<svg
													class="h-3.5 w-3.5 shrink-0"
													viewBox="0 0 24 24"
													fill="none"
													stroke="currentColor"
													stroke-width="2"
													stroke-linecap="round"
													stroke-linejoin="round"
													aria-hidden="true"
												>
													<path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z" />
													<circle cx="12" cy="10" r="3" />
												</svg>
												<span>{entry.item.location}</span>
											</p>
										{/if}
									</div>

									<article
										class="group overflow-hidden rounded-[28px] border border-[#141413]/10 bg-white shadow-[0_2px_20px_rgba(20,20,19,0.03)] transition-all duration-300 hover:border-[#141413]/20 hover:shadow-[0_24px_48px_-24px_rgba(20,20,19,0.18)] md:ml-6"
									>
										<div
											class="grid {entry.hasImage ? 'lg:grid-cols-[1.15fr_0.85fr]' : 'grid-cols-1'}"
										>
											<div class="flex flex-col justify-between p-7 sm:p-9">
												<div>
													<div class="flex flex-wrap items-center gap-2.5">
														<span
															class="inline-flex items-center gap-1.5 rounded-full px-3 py-1 text-[12px] font-semibold tracking-wide {isVolunteer
																? 'bg-[#0f766e]/10 text-[#0f766e]'
																: 'bg-[#e05a33]/10 text-[#e05a33]'}"
														>
															<span
																class="h-1.5 w-1.5 rounded-full {isVolunteer
																	? 'bg-[#0f766e]'
																	: 'bg-[#e05a33]'}"
															></span>
															{entry.role}
														</span>

														{#if entry.taglineText}
															<span
																class="text-[13px] font-medium text-[#141413]/55"
															>
																{entry.taglineText}
															</span>
														{/if}
													</div>

													{#if entry.item.name}
														<h3
															class="mt-4 text-balance text-[22px] font-semibold leading-snug tracking-[-0.025em] text-[#141413] sm:text-[26px]"
														>
															{entry.item.name}
														</h3>
													{/if}

													{#if isFilled.richText(entry.item.description)}
														<div
															class="community-rich mt-3 text-[15px] leading-relaxed text-[#141413]/65"
														>
															<PrismicRichText field={entry.item.description} />
														</div>
													{/if}
												</div>

												{#if entry.tags.length > 0 || entry.hasLink}
													<div class="mt-6 flex flex-wrap items-center justify-between gap-4 pt-2">
														{#if entry.tags.length > 0}
															<ul class="flex flex-wrap gap-2">
																{#each entry.tags as tag, tagIndex (`${entry.id}-tag-${tagIndex}`)}
																	<li
																		class="max-w-full rounded-full border border-[#141413]/10 bg-[#fbfaf7] px-3 py-1 text-[12px] font-medium text-[#141413]/65"
																	>
																		{tag}
																	</li>
																{/each}
															</ul>
														{/if}

														{#if entry.hasLink}
															<PrismicLink
																field={entry.item.link}
																class="inline-flex shrink-0 items-center gap-2 text-[14px] font-semibold text-[#141413] transition-colors hover:text-[#e05a33]"
															>
																<span>{entry.linkLabel}</span>
																<svg
																	class="h-4 w-4 transition-transform duration-300 group-hover:translate-x-1"
																	viewBox="0 0 24 24"
																	fill="none"
																	stroke="currentColor"
																	stroke-width="2"
																	stroke-linecap="round"
																	stroke-linejoin="round"
																	aria-hidden="true"
																>
																	<path d="M5 12h14" />
																	<path d="m12 5 7 7-7 7" />
																</svg>
															</PrismicLink>
														{/if}
													</div>
												{/if}
											</div>

											{#if entry.hasImage}
												<div
													class="relative order-first aspect-[16/10] overflow-hidden bg-[#141413]/5 lg:order-last lg:aspect-auto lg:min-h-[260px]"
												>
													<PrismicImage
														field={entry.item.image}
														class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-[1.04]"
														sizes="(max-width: 1024px) 100vw, 400px"
													/>
												</div>
											{/if}
										</div>
									</article>
								</li>
							{/each}
						{/if}

						<!-- What's next -->
						<li
							use:reveal
							class="reveal relative grid gap-4 pl-10 md:grid-cols-[150px_1fr] md:gap-12 md:pl-0"
						>
							<span
								aria-hidden="true"
								class="absolute left-[3px] top-2 h-[15px] w-[15px] rounded-full border-2 border-dashed border-[#141413]/30 bg-[#fbfaf7] md:left-[167px]"
							></span>
							<div class="md:text-right">
								<p class="text-[13px] font-medium uppercase tracking-[0.14em] text-[#141413]/40">
									Next
								</p>
								<p
									class="mt-1 font-serif text-[40px] italic leading-none tracking-tight text-[#141413]/40 md:text-[52px]"
								>
									Soon
								</p>
							</div>
							<a
								href="#invite"
								class="group flex flex-col gap-5 rounded-[28px] border-2 border-dashed border-[#141413]/15 p-7 transition-colors hover:border-[#141413]/30 hover:bg-white sm:flex-row sm:items-center sm:justify-between sm:p-9 md:ml-6"
							>
								<div class="flex items-start gap-4">
									<span
										class="flex h-11 w-11 shrink-0 items-center justify-center rounded-2xl bg-[#141413] text-[#fbfaf7]"
									>
										<svg
											class="h-5 w-5"
											viewBox="0 0 24 24"
											fill="none"
											stroke="currentColor"
											stroke-width="2"
											stroke-linecap="round"
											stroke-linejoin="round"
											aria-hidden="true"
										>
											<path
												d="M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z"
											/>
											<path d="M20 3v4" />
											<path d="M22 5h-4" />
											<path d="M4 17v2" />
											<path d="M5 18H3" />
										</svg>
									</span>
									<div>
										<p class="text-[20px] font-semibold tracking-[-0.02em]">
											Your event could be next.
										</p>
										<p class="mt-1 text-[15px] text-[#141413]/55">
											Open to talks, workshops, panels, and volunteering.
										</p>
									</div>
								</div>
								<span class="inline-flex shrink-0 items-center gap-2 text-[15px] font-medium">
									Get in touch
									<svg
										class="h-4 w-4 transition-transform group-hover:translate-x-1"
										viewBox="0 0 24 24"
										fill="none"
										stroke="currentColor"
										stroke-width="2"
										stroke-linecap="round"
										stroke-linejoin="round"
										aria-hidden="true"
									>
										<path d="M5 12h14" />
										<path d="m12 5 7 7-7 7" />
									</svg>
								</span>
							</a>
						</li>
					</ol>
				{/key}
			</div>
		</div>
	</section>
</div>

<style>
	.dot-grid {
		background-image: radial-gradient(rgba(20, 20, 19, 0.14) 1px, transparent 1px);
		background-size: 24px 24px;
	}

	@keyframes fadeUp {
		from {
			opacity: 0;
			transform: translateY(18px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@keyframes ping2 {
		0% {
			transform: scale(1);
			opacity: 0.75;
		}
		75%,
		100% {
			transform: scale(2.2);
			opacity: 0;
		}
	}

	@keyframes floatSlow {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(-7px);
		}
	}

	.animate-fade-up {
		animation: fadeUp 0.7s cubic-bezier(0.22, 1, 0.36, 1) both;
	}

	.animate-ping2 {
		animation: ping2 1.8s cubic-bezier(0, 0, 0.2, 1) infinite;
	}

	.animate-float-slow {
		animation: floatSlow 5.5s ease-in-out infinite;
	}

	.reveal {
		opacity: 0;
		transform: translateY(20px);
		transition:
			opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1),
			transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.reveal:global(.is-visible) {
		opacity: 1;
		transform: translateY(0);
	}

	.community-rich :global(p) {
		margin-bottom: 0.65rem;
	}

	.community-rich :global(p:last-child) {
		margin-bottom: 0;
	}

	.community-rich :global(h2) {
		margin-top: 0.75rem;
		margin-bottom: 0.4rem;
		font-size: 1.05rem;
		font-weight: 600;
		color: #141413;
	}

	.community-rich :global(strong) {
		font-weight: 600;
		color: #141413;
	}

	.community-rich :global(a) {
		color: #e05a33;
		text-decoration: underline;
		text-underline-offset: 3px;
	}

	@media (prefers-reduced-motion: reduce) {
		.animate-fade-up,
		.animate-ping2,
		.animate-float-slow {
			animation: none;
		}

		.reveal {
			opacity: 1;
			transform: none;
			transition: none;
		}
	}
</style>

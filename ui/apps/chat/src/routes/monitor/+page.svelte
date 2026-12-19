<script lang="ts">
	import { Badge } from '@ggml-org/llama-ui/ui/badge';
	import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@ggml-org/llama-ui/ui/empty';
	import * as Tooltip from '@ggml-org/llama-ui/ui/tooltip';
	import {
		Body as TableBody,
		Cell as TableCell,
		Head as TableHead,
		Header as TableHeader,
		Root as Table,
		Row as TableRow
	} from '@ggml-org/llama-ui/ui/table';
	import { Input } from '@ggml-org/llama-ui/ui/input';
	import {
		Content as SelectContent,
		Item as SelectItem,
		Root as Select,
		Trigger as SelectTrigger
	} from '@ggml-org/llama-ui/ui/select';
	import { APP_NAME } from '#lib/constants/index.ts';
	import { apiFetch } from '#lib/utils/index.ts';
	import { onMount } from 'svelte';

	interface Aggregate {
		mean: number;
		median: number;
		p95: number;
		min: number;
		max: number;
		n: number;
	}

	interface MetricsRequest {
		id: string;
		time: number;
		duration_s: number;
		finish: string;
		prompt_tokens: number;
		cached_tokens: number;
		cache_key: string | null;
		output_tokens: number;
		prompt_ms: number;
		decode_ms: number;
		decode_tok_s: number;
		prefill_tok_s: number;
		error_message: string | null;
	}

	interface MetricsSnapshot {
		engine: { model: string; max_context: number };
		live: {
			state: string;
			busy: boolean;
			elapsed_s: number;
			prompt_tokens: number;
			prompt_processed: number;
			prompt_total: number;
			max_output_tokens: number | null;
			generated: number;
			tok_s: number;
		};
		requests: MetricsRequest[];
		requests_kept: number;
		totals: {
			requests: number;
			prompt_tokens: number;
			cached_tokens: number;
			output_tokens: number;
		};
		stats: { decode_tok_s: Aggregate; prompt_tok_s: Aggregate };
		finish_counts: Record<string, number>;
	}

	const POLL_MS = 2000;
	const REQUEST_LIMIT = 100;
	const LOG_LIMIT = 20;
	const NOTEWORTHY = ['error', 'disconnect', 'rejected'];

	let snapshot = $state<MetricsSnapshot | null>(null);
	let logFilter = $state('');
	let logQuery = $state('');
	let lastUpdated = $state('');
	let timer: ReturnType<typeof setInterval> | undefined;

	async function poll() {
		try {
			snapshot = await apiFetch<MetricsSnapshot>('/metrics?all_requests=true');
			lastUpdated = new Date().toLocaleTimeString();
		} catch {
			// keep the previous snapshot on poll failures
		}
	}

	onMount(() => {
		void poll();
		timer = setInterval(poll, POLL_MS);
		return () => clearInterval(timer);
	});

	const finishVariant = (finish: string) =>
		finish === 'error' || finish === 'rejected'
			? 'danger'
			: finish === 'disconnect'
				? 'warning'
				: finish === 'stop'
					? 'success'
					: 'secondary';

	const fmt = (n: number, digits = 1) =>
		Number.isFinite(n) ? n.toFixed(digits) : '—';
	const fmtCount = (n: number) => {
		if (!Number.isFinite(n)) return '—';
		if (n >= 1_000_000) return (n / 1_000_000).toFixed(1) + 'M';
		if (n >= 1_000) return (n / 1_000).toFixed(1) + 'K';
		return String(n);
	};
	const agg = (a: Aggregate | undefined, key: keyof Aggregate) =>
		a && a.n > 0 ? fmt(a[key] as number) : '—';
	const timeLabel = (epoch: number) =>
		epoch ? new Date(epoch * 1000).toLocaleTimeString() : '—';

	// requests are newest-first; the previous request with the same cache_key is the next one in the list.
	// A cached=0 with a warm same-key predecessor means the prompt prefix diverged; otherwise it is a new session/key.
	const coldCause = (r: MetricsRequest, requests: MetricsRequest[]): string => {
		if (r.cached_tokens > 0) return '';
		const prev = requests.find((p) => p.id !== r.id && p.cache_key === r.cache_key && p.cache_key !== null);
		if (prev && prev.cached_tokens > 0)
			return `prefix diverged — same key as ${prev.id.slice(0, 8)} which had ${prev.cached_tokens} cached`;
		if (r.cache_key === null) return 'no prompt_cache_key — cold start';
		return 'cache key changed — new session';
	};

	const logEntries = $derived.by(() => {
		if (!snapshot) return [];
		const q = logQuery.trim().toLowerCase();
		return snapshot.requests
			.filter((r) => NOTEWORTHY.includes(r.finish))
			.filter((r) => !logFilter || r.finish === logFilter)
			.filter(
				(r) =>
					!q ||
					(r.id || '').toLowerCase().includes(q) ||
					(r.error_message || '').toLowerCase().includes(q)
			)
			.slice(0, LOG_LIMIT);
	});

	const logCounts = $derived.by(() => {
		if (!snapshot) return '';
		const counts = snapshot.finish_counts;
		return NOTEWORTHY.map((k) => `${k} ${counts[k] || 0}`).join('  ·  ');
	});

	const progress = $derived.by(() => {
		if (!snapshot) return null;
		const live = snapshot.live;
		const isReading = live.state === 'reading';
		const isGenerating = live.state === 'generating';
		const readPct = isReading && live.prompt_total > 0
			? Math.round((live.prompt_processed / live.prompt_total) * 100)
			: isGenerating ? 100 : 0;
		const genPct = isGenerating && live.max_output_tokens
			? Math.round((live.generated / live.max_output_tokens) * 100)
			: 0;
		return { isReading, isGenerating, readPct, genPct, live };
	});

	// SVG arcs: outer r=28 (circ=175.9), inner r=20 (circ=125.7)
	const OUTER_CIRC = 175.9;
	const INNER_CIRC = 125.7;
</script>

<svelte:head>
	<title>Monitor - {APP_NAME}</title>
</svelte:head>

<div class="mx-auto flex h-dvh w-full max-w-7xl flex-col gap-6 px-4 pt-(--page-top) md:px-8 md:pt-6">
	<div class="flex items-start gap-4">
		<div class="flex min-w-0 flex-col gap-1">
			<h1 class="text-heading tracking-tight">Monitor</h1>
			<p class="text-body-sm text-muted-foreground">
				Live engine state and recent requests, polled every {POLL_MS / 1000} seconds.
			</p>
		</div>
		{#if snapshot}
			<Badge variant={snapshot.live.busy ? 'warning' : 'success'} class="ml-auto">
				{snapshot.live.state}
			</Badge>
		{/if}
	</div>

	{#if snapshot}
		<div class="grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-6">
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Model</div>
				<div class="text-body-sm font-semibold truncate" title={snapshot.engine.model}>
					{snapshot.engine.model}
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Requests kept</div>
				<div class="text-body-sm font-semibold tabular-nums">{snapshot.requests_kept}</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Last wall time</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{fmt(snapshot.requests[0]?.duration_s ?? 0, 2)} s
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Decode mean</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{agg(snapshot.stats.decode_tok_s, 'mean')} tok/s
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Decode p95</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{agg(snapshot.stats.decode_tok_s, 'p95')} tok/s
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Prompt mean</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{agg(snapshot.stats.prompt_tok_s, 'mean')} tok/s
				</div>
			</div>
		</div>

		{#if progress}
			<div class="grid grid-cols-1 gap-4 lg:grid-cols-2">
				<!-- Work in progress: arc double concentrique -->
				<div class="card-surface rounded-xl p-4 flex flex-col gap-3">
					<h2 class="text-label font-semibold">Work in progress</h2>
					<div class="flex gap-4 items-center">
						<svg viewBox="0 0 64 64" width="104" height="104" fill="none" class="shrink-0">
							<circle cx="32" cy="32" r="28" stroke="currentColor" stroke-opacity="0.1" stroke-width="4" />
							<circle cx="32" cy="32" r="20" stroke="currentColor" stroke-opacity="0.1" stroke-width="4" />
							<circle
								cx="32"
								cy="32"
								r="28"
								stroke="#79c0ff"
								stroke-width="4"
								stroke-dasharray={OUTER_CIRC}
								stroke-dashoffset={OUTER_CIRC * (1 - (progress.isReading ? progress.readPct : 100) / 100)}
								stroke-linecap="round"
								transform="rotate(-90 32 32)"
								class="transition-[stroke-dashoffset] duration-300"
							/>
							<circle
								cx="32"
								cy="32"
								r="20"
								stroke="#7ee787"
								stroke-width="4"
								stroke-dasharray={INNER_CIRC}
								stroke-dashoffset={INNER_CIRC * (1 - (progress.isGenerating ? progress.genPct : 0) / 100)}
								stroke-linecap="round"
								transform="rotate(-90 32 32)"
								class="transition-[stroke-dashoffset] duration-300"
							/>
							<text x="32" y="30" text-anchor="middle" class="fill-foreground text-[9px] font-semibold tabular-nums">
								{fmt(progress.live.tok_s, 1)}
							</text>
							<text x="32" y="40" text-anchor="middle" class="fill-muted-foreground text-[6px]">
								{progress.isReading ? 'prefill tok/s' : progress.isGenerating ? 'decode tok/s' : 'idle'}
							</text>
						</svg>
						<div class="flex flex-col gap-2 min-w-0 flex-1 text-right">
							<div class="flex items-center gap-2 justify-end">
								<Badge variant={progress.live.busy ? 'warning' : 'success'}>
									{progress.live.busy ? 'busy' : 'idle'}
								</Badge>
								<span class="text-body-sm font-semibold">{progress.live.state}</span>
							</div>
							<div class="flex items-center gap-2 text-body-sm justify-end">
								<span class="tabular-nums">
									{(progress.live.prompt_processed ?? 0).toLocaleString()} / {(progress.live.prompt_total ?? progress.live.prompt_tokens ?? 0).toLocaleString()} tokens
								</span>
								<span class="text-muted-foreground">{progress.readPct}%</span>
								<span class="text-[#79c0ff] font-semibold">prefill</span>
							</div>
							<div class="flex items-center gap-2 text-body-sm justify-end">
								<span class="tabular-nums">
									{(progress.live.generated ?? 0).toLocaleString()} / {progress.live.max_output_tokens?.toLocaleString() ?? '—'} tokens
								</span>
								<span class="text-muted-foreground">{progress.genPct}%</span>
								<span class="text-[#7ee787] font-semibold">decode</span>
							</div>
							<div class="flex items-center gap-2 text-body-sm justify-end text-muted-foreground">
								<span class="tabular-nums">
									{(progress.live.prompt_tokens ?? 0).toLocaleString()} / {(snapshot?.engine?.max_context ?? 0).toLocaleString()} context
								</span>
							</div>
						</div>
					</div>
				</div>

				<!-- Cumulative tokens -->
				<div class="card-surface rounded-xl p-4 flex flex-col gap-3">
					<h2 class="text-label font-semibold">Cumulative tokens</h2>
					<div class="text-heading tabular-nums">{fmtCount(snapshot.totals.prompt_tokens + snapshot.totals.output_tokens)}</div>
					<div class="grid grid-cols-2 gap-2 text-body-sm">
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Prefilled</span>
							<span class="font-semibold tabular-nums">{fmtCount(snapshot.totals.prompt_tokens - snapshot.totals.cached_tokens)}</span>
						</div>
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Cached</span>
							<span class="font-semibold tabular-nums">{fmtCount(snapshot.totals.cached_tokens)}</span>
						</div>
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Decoded</span>
							<span class="font-semibold tabular-nums">{fmtCount(snapshot.totals.output_tokens)}</span>
						</div>
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Cache usage</span>
							<span class="font-semibold tabular-nums">
								{snapshot.totals.prompt_tokens > 0
									? ((snapshot.totals.cached_tokens / snapshot.totals.prompt_tokens) * 100).toFixed(1) + '%'
									: '—'}
							</span>
						</div>
					</div>
				</div>
			</div>
		{/if}

		<section class="card-surface rounded-xl p-4 flex flex-col gap-3">
			<div class="flex items-center gap-3 flex-wrap">
				<h2 class="text-label font-semibold">Recent activity</h2>
				<Select onValueChange={(value) => (logFilter = value)} type="single" value={logFilter}>
					<SelectTrigger class="h-8 rounded-md px-3 text-body-sm">
						{logFilter || 'All'}
					</SelectTrigger>
					<SelectContent>
						<SelectItem label="All" value="">All</SelectItem>
						<SelectItem label="Errors" value="error">Errors</SelectItem>
						<SelectItem label="Disconnects" value="disconnect">Disconnects</SelectItem>
						<SelectItem label="Rejected" value="rejected">Rejected</SelectItem>
					</SelectContent>
				</Select>
				<Input
					bind:value={logQuery}
					class="h-8 rounded-md px-3 text-body-sm"
					placeholder="id or message..."
					type="search"
				/>
				<span class="text-caption text-muted-foreground tabular-nums ml-auto">{logCounts}</span>
			</div>
			{#if logEntries.length}
				<div class="flex flex-col gap-1">
					{#each logEntries as r (r.id)}
						<div class="flex items-baseline gap-3 text-caption">
							<span class="text-muted-foreground tabular-nums shrink-0">{timeLabel(r.time)}</span>
							<Badge variant={finishVariant(r.finish)}>{r.finish}</Badge>
							<span class="text-muted-foreground truncate shrink-0" title={r.id}>{r.id}</span>
							<span class="text-fg-danger break-words min-w-0">{r.error_message || '(no message)'}</span>
						</div>
					{/each}
				</div>
			{:else}
				<Empty>
					<EmptyHeader>
						<EmptyTitle class="text-body-sm">No log entries</EmptyTitle>
						<EmptyDescription class="text-caption">
							Errors, disconnects and rejections will appear here.
						</EmptyDescription>
					</EmptyHeader>
				</Empty>
			{/if}
		</section>

		<div class="card-surface rounded-xl overflow-x-auto">
			<Table>
				<TableHeader>
					<TableRow>
						<TableHead>id</TableHead>
						<TableHead>time</TableHead>
						<TableHead>finish</TableHead>
						<TableHead class="text-right">prompt</TableHead>
						<TableHead class="text-right">cached</TableHead>
						<TableHead class="text-right">output</TableHead>
						<TableHead class="text-right">prefill tok/s</TableHead>
						<TableHead class="text-right">tok/s</TableHead>
					</TableRow>
				</TableHeader>
				<TableBody>
					{#each snapshot.requests.slice(0, REQUEST_LIMIT) as r (r.id)}
						<TableRow>
							<TableCell class="text-muted-foreground max-w-[120px] truncate" title={r.id}>
							{(r.id || '').replace(/^chatcmpl-/, '').slice(0, 12)}
						</TableCell>
							<TableCell class="tabular-nums">{timeLabel(r.time)}</TableCell>
							<TableCell><Badge variant={finishVariant(r.finish)}>{r.finish}</Badge></TableCell>
							<TableCell class="text-right tabular-nums">{r.prompt_tokens}</TableCell>
							<TableCell class={`text-right tabular-nums ${r.cached_tokens === 0 ? 'text-fg-danger' : ''}`}>
								{#if r.cached_tokens === 0}
									{@const cause = coldCause(r, snapshot.requests)}
									<Tooltip.Root>
										<Tooltip.Trigger>
											{#snippet child({ props })}
												<span {...props} class="cursor-help underline decoration-dotted decoration-fg-danger">0 (full read)</span>
											{/snippet}
										</Tooltip.Trigger>
										<Tooltip.Content>
											<p>{cause || 'cold start'}</p>
										</Tooltip.Content>
									</Tooltip.Root>
								{:else}
									{r.cached_tokens}
								{/if}
							</TableCell>
							<TableCell class="text-right tabular-nums">{r.output_tokens}</TableCell>
							<TableCell class="text-right tabular-nums">{fmt(r.prefill_tok_s, 1)}</TableCell>
							<TableCell class="text-right tabular-nums">{fmt(r.decode_tok_s, 1)}</TableCell>
						</TableRow>
					{/each}
				</TableBody>
			</Table>
		</div>

		<div class="flex items-center justify-between text-caption text-muted-foreground pt-2">
			<span>Updated {lastUpdated || '—'}</span>
			<span>Auto-refresh every {POLL_MS / 1000} s</span>
		</div>
	{:else}
		<Empty>
			<EmptyHeader>
				<EmptyTitle class="text-body-sm">Loading metrics</EmptyTitle>
				<EmptyDescription class="text-caption">Waiting for the first snapshot...</EmptyDescription>
			</EmptyHeader>
		</Empty>
	{/if}
</div>
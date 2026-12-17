<script lang="ts">
	// SciLifeLab: a prominent approval prompt for tool calls that wait for Allow or Deny.
	// Used by ToolCallDisplay and ConsecutiveDetailsGroup instead of the small inline buttons.
	import { decode } from 'html-entities';

	import { getContext } from 'svelte';
	import type { Writable } from 'svelte/store';
	import type { i18n as i18nType } from 'i18next';
	const i18n = getContext<Writable<i18nType>>('i18n');

	export let name = '';
	export let args = '';
	export let disabled = false;
	export let onAllow: () => void = () => {};
	export let onDeny: () => void = () => {};

	function parseJSONString(str: string) {
		// eslint-disable-next-line @typescript-eslint/no-explicit-any
		let value: any = str;
		while (typeof value === 'string') {
			try {
				value = JSON.parse(value);
			} catch {
				break;
			}
		}
		return value;
	}

	$: rawArgs = decode(args ?? '');
	$: parsedArgs = parseJSONString(rawArgs);
	$: isObject = typeof parsedArgs === 'object' && parsedArgs !== null && !Array.isArray(parsedArgs);
	$: entries = isObject
		? Object.entries(parsedArgs as Record<string, unknown>).filter(([key]) => !key.startsWith('__'))
		: [];
	$: showRaw = !isObject && rawArgs.trim() !== '';
	$: title =
		name === 'search_web'
			? $i18n.t('Allow {{NAME}}?', { NAME: $i18n.t('Web Search') })
			: $i18n.t('Allow {{NAME}}?', { NAME: name });
</script>

<div
	class="tool-approval-prompt my-2 w-full rounded-2xl border-2 border-amber-400 bg-amber-50 p-4 shadow-sm dark:border-amber-500/70 dark:bg-amber-950/40"
	role="group"
	aria-label={title}
>
	<div class="flex items-start gap-3">
		<div class="mt-0.5 shrink-0 text-amber-600 dark:text-amber-400">
			<svg
				class="size-6"
				aria-hidden="true"
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
				stroke-width="1.8"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="M12 22C12 22 20 18 20 12V5L12 2L4 5V12C4 18 12 22 12 22Z" />
				<path d="M12 8V12.5" />
				<path d="M12 16H12.01" />
			</svg>
		</div>

		<div class="min-w-0 flex-1">
			<div class="text-base font-semibold text-gray-900 dark:text-gray-50">{title}</div>
			<div class="text-sm text-amber-800 dark:text-amber-200/80">
				{$i18n.t('Waiting for approval')}
			</div>

			{#if entries.length > 0 || showRaw}
				<div
					class="mt-3 flex items-baseline gap-3 rounded-xl bg-white/80 px-3 py-2.5 dark:bg-black/30"
				>
					<div
						class="shrink-0 text-[0.6875rem] font-medium uppercase tracking-wider text-gray-500 dark:text-gray-400"
					>
						{$i18n.t('Input')}
					</div>
					{#if entries.length > 0}
						<div class="max-h-60 min-w-0 flex-1 space-y-1 overflow-y-auto">
							{#each entries as [key, value]}
								<div class="flex items-baseline gap-2 text-sm">
									<span class="shrink-0 text-gray-500 dark:text-gray-400">{key}</span>
									<span
										class="min-w-0 whitespace-pre-wrap break-words font-medium text-gray-900 dark:text-gray-100"
										>{typeof value === 'object' ? JSON.stringify(value) : String(value)}</span
									>
								</div>
							{/each}
						</div>
					{:else}
						<pre
							class="max-h-60 min-w-0 flex-1 overflow-auto whitespace-pre-wrap break-words font-mono text-sm text-gray-900 dark:text-gray-100">{rawArgs}</pre>
					{/if}
				</div>
			{/if}

			<div class="mt-4 flex flex-wrap gap-2">
				<button
					type="button"
					class="tool-call-allow-button rounded-xl bg-emerald-600 px-5 py-2 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-emerald-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-emerald-500 focus-visible:ring-offset-2 disabled:opacity-50 dark:bg-emerald-500 dark:hover:bg-emerald-600 dark:focus-visible:ring-offset-gray-900"
					{disabled}
					on:click|stopPropagation={() => onAllow()}
				>
					{$i18n.t('Allow')}
				</button>
				<button
					type="button"
					class="tool-call-deny-button rounded-xl border-2 border-red-500 bg-white px-5 py-2 text-sm font-semibold text-red-600 transition-colors hover:bg-red-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500 focus-visible:ring-offset-2 disabled:opacity-50 dark:border-red-400 dark:bg-transparent dark:text-red-400 dark:hover:bg-red-950/40 dark:focus-visible:ring-offset-gray-900"
					{disabled}
					on:click|stopPropagation={() => onDeny()}
				>
					{$i18n.t('Deny')}
				</button>
			</div>
		</div>
	</div>
</div>

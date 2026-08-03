<script lang="ts">
	import { cn } from '$lib/utils/cn';
	import { themeStore } from '$lib/stores/theme.svelte';
	import { AppMoonIcon, AppSunIcon } from '$lib/components/icons';
	import Tooltip from '$lib/components/ui/Tooltip.svelte';

	type Props = {
		class?: string;
	};

	const props = $props();
	const className = $derived((props as Props).class ?? '');
	const ariaLabel = $derived(themeStore.isDark ? 'Switch to light mode' : 'Switch to dark mode');
</script>

<Tooltip content={ariaLabel}>
	{#snippet children({ describedBy })}
		<div
			class="card-outer flex size-8 items-center justify-center rounded-sm bg-background-inset p-1"
		>
			<button
				type="button"
				class={cn(
					'focus-ring hit-target-compact group relative inline-flex size-6 items-center justify-center rounded-[calc(var(--radius-base)*1.25)] bg-background text-foreground card transition-[scale,box-shadow] duration-150 ease-out outline-none focus-visible:ring-2 focus-visible:ring-accent focus-visible:ring-offset-2 focus-visible:ring-offset-background active:scale-[0.95] motion-reduce:transform-none motion-reduce:transition-none',
					className
				)}
				onclick={themeStore.toggle}
				aria-label={ariaLabel}
				aria-describedby={describedBy}
				aria-pressed={themeStore.isDark}
			>
				<span class="sr-only">{ariaLabel}</span>
				<span class="theme-toggle-icon theme-toggle-sun">
					<AppSunIcon size={16} />
				</span>
				<span class="theme-toggle-icon theme-toggle-moon">
					<AppMoonIcon size={16} />
				</span>
			</button>
		</div>
	{/snippet}
</Tooltip>

<style>
	.theme-toggle-icon {
		position: absolute;
		opacity: 0;
		filter: blur(4px);
		scale: 0.25;
		transition:
			opacity 150ms ease-out,
			filter 150ms ease-out,
			scale 150ms ease-out;
		will-change: opacity, filter, scale;
	}

	@media (prefers-reduced-motion: reduce) {
		.theme-toggle-icon {
			filter: none;
			scale: 1;
			transition: none;
			will-change: auto;
		}
	}

	.theme-toggle-sun {
		opacity: 1;
		filter: blur(0);
		scale: 1;
	}

	:global(.dark) .theme-toggle-sun {
		opacity: 0;
		filter: blur(4px);
		scale: 0.25;
	}

	:global(.dark) .theme-toggle-moon {
		opacity: 1;
		filter: blur(0);
		scale: 1;
	}
</style>

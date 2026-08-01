<script module lang="ts">
	import type { SVGAttributes } from 'svelte/elements';

	export type AppIconSvgElement = readonly (readonly [
		string,
		Readonly<Record<string, string | number | undefined>>
	])[];

	export type AppHugeIconProps = SVGAttributes<SVGSVGElement> & {
		size?: string | number;
		strokeWidth?: number;
		color?: string;
	};

	export type AppHugeIconInternalProps = AppHugeIconProps & {
		icon: unknown;
	};
</script>

<script lang="ts">
	let {
		icon,
		size = 24,
		strokeWidth = 1.5,
		color = 'currentColor',
		class: className = '',
		...restProps
	}: AppHugeIconInternalProps = $props();
	const elements = $derived(icon as AppIconSvgElement);
</script>

<svg
	xmlns="http://www.w3.org/2000/svg"
	width={size}
	height={size}
	viewBox="0 0 24 24"
	fill="none"
	stroke={color}
	stroke-width={strokeWidth}
	class={className}
	{...restProps}
>
	{#each elements as [tag, attrs], index (attrs.key ?? index)}
		<svelte:element this={tag} {...attrs} />
	{/each}
</svg>

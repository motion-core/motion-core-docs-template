<script lang="ts">
	import { CubeIcon } from '@hugeicons/core-free-icons';
	import type { ComponentProps } from 'svelte';
	import AppHugeIcon from './AppHugeIcon.svelte';

	let { ...props }: Omit<ComponentProps<typeof AppHugeIcon>, 'icon'> = $props();
</script>

<AppHugeIcon icon={CubeIcon} {...props} />

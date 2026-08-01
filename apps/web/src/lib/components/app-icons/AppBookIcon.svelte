<script lang="ts">
	import { BookOpen01Icon } from '@hugeicons/core-free-icons';
	import type { ComponentProps } from 'svelte';
	import AppHugeIcon from './AppHugeIcon.svelte';

	let { ...props }: Omit<ComponentProps<typeof AppHugeIcon>, 'icon'> = $props();
</script>

<AppHugeIcon icon={BookOpen01Icon} {...props} />

<script lang="ts">
  import "../app.css";
	import favicon from '$lib/assets/favicon.svg';
	import { AppLayout, AppBar } from 'svelte-ux';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<AppLayout>
  <svelte:fragment slot="nav">
    <!-- Nav menu -->
  </svelte:fragment>

  <AppBar title="Example">
    <div slot="actions">
      <!-- App actions -->
    </div>
  </AppBar>

	{@render children()}
</AppLayout>

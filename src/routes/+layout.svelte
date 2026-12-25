<script lang="ts">
    import './layout.css';
    import { base } from '$app/paths';
    import { page } from '$app/state';
    import favicon from '$lib/assets/favicon.svg';

    let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<nav aria-label="Main">
    <a
        href="{base}/"
        aria-current={page.url.pathname === `${base}/` ? 'page' : undefined}
        >Me</a
    >
    <a
        href="{base}/blogs"
        aria-current={page.url.pathname.startsWith(`${base}/blogs`)
            ? 'page'
            : undefined}>Blogs</a
    >
</nav>

{@render children()}

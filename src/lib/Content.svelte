<script lang="ts">
    import {onMount} from "svelte";

    let {text = $bindable() } = $props();

    onMount(async () => {
        const module = await import('easymde');
        const EasyMDE = module.default;
        const easyMDE = new EasyMDE({element: document.getElementById('mde-editor')!});
    })
</script>


<link rel="stylesheet" href="https://unpkg.com/easymde/dist/easymde.min.css">
<textarea id="mde-editor">{text}</textarea>
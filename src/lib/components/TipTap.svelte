<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import { Editor } from "@tiptap/core";
  import StarterKit from "@tiptap/starter-kit";

  let element = $state<HTMLElement>();
  let editorState = $state<{ editor: Editor | null }>({
    editor: null,
  });

  onMount(() => {
    editorState.editor = new Editor({
      element,

      extensions: [
        StarterKit.configure({
          heading: {
            levels: [1, 2, 3],
          },
        }),
      ],

      content: `
        <h1>Hello Svelte! 🌍️</h1>
        <p>This editor is running in Svelte.</p>
        <p>Select some text to see the bubble menu popping up.</p>
      `,

      editorProps: {
        attributes: {
          class: "prose max-w-none",
        },
      },

      onTransaction: ({ editor }) => {
        editorState = { editor };
      },
    });
  });

  onDestroy(() => {
    editorState.editor?.destroy();
  });
</script>

<div bind:this={element}></div>

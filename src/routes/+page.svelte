<script  lang="ts">
    import { onMount } from "svelte";
    import * as Accordion from "$lib/components/ui/accordion/index.js";
    import { Button } from "$lib/components/ui/button/index.js";
    import GitBranchIcon from "@lucide/svelte/icons/git-branch";

    import "../app.css";

    let message = $state("Loading...");
    let name = $state("");
    function hello() {
        console.log("hello")
        fetch("/api/my/form/hello", {
            method: "POST",
            body: JSON.stringify({ name: name  }),
            headers: {
                "Content-Type": "application/json"
            }
        }).then((response) => response.json()).then((data) => {
            message = data.message
            name = ""
        });
    }
    onMount(hello)

</script>
<h1>{message}</h1>
<form>
<input type="input" bind:value={name} placeholder="$lib - Enter your name"/>
<button onclick={hello}>Send</button>

<Accordion.Root type="single">
  <Accordion.Item value="item-1">
    <Accordion.Trigger>Is it accessible?</Accordion.Trigger>
    <Accordion.Content>
      Yes. It adheres to the WAI-ARIA design pattern.
    </Accordion.Content>
  </Accordion.Item>
</Accordion.Root>

<Button>Button</Button>

<Button variant="secondary">Secondary</Button>

<Button variant="destructive">Destructive</Button>

<Button variant="outline">Outline</Button>

<Button variant="ghost">Ghost</Button>

<Button variant="link">Link</Button>

<Button variant="outline" size="sm">
    <GitBranchIcon />
    Login with Email
</Button>

</form>
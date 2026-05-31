<script>
    import katex from 'katex';
    import {browser} from "$app/environment";
    let targetElement;
    let questionElement;

    const macros = {
        "\\f": "#1f(#2)"
    }

    const katexDefaultConfig = {throwOnError: true, output: "htmlAndMathml", displayMode: true, macros: macros}

    const template = String.raw`
    \begin{bmatrix} %0 & %1 \\ %2 & %3 \end{bmatrix}
    `

    $effect(() => {
        katex.render(makeMatrixText("A", [1, 2, 3, 4]) + ",\\:" + makeMatrixText("B", [5, 6, 7, 8]), targetElement, katexDefaultConfig);
        katex.render(makeMatrixText("AB", Array(4).fill("\\phantom{12}")), questionElement, katexDefaultConfig);

    })

    function makeMatrixText(sym, numbers) {
        return sym + " = " + template.replace(/%(\d+)/g, (_, n) => numbers[+n])
    }

</script>

<svelte:head>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.17.0/dist/katex.min.css" integrity="sha384-vlBdW0r3AcZO/HboRPznQNowvexd3fY8qHOWkBi5q7KGgqJ+F48+DceybYmrVbmB" crossorigin="anonymous">
</svelte:head>

<div>
    <span id="target-element" bind:this={targetElement}></span>

    <span id="target-element" bind:this={questionElement}></span>
</div>

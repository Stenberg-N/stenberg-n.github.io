<script lang="ts">
	import { sendAlert } from '#lib/alert.ts';
	import { t } from '#lib/i18n/i18n.ts';

  type CodeSnippet = {
    data: {
      title: string;
      code: Record<string, string> | string;
    },
    key?: string;
  };

	let { data } = $props();

	const title = $derived($t[`samples.${data.sample.slug}`] as string);
  let codeSampleRefs = $state<(HTMLElement | null)[]>([]);
  let subCodeSampleRefs = $state<Record<string, HTMLElement>>({});

  const isObject = (value: unknown): value is Record<string, string> => typeof value === "object" && value !== null && !Array.isArray(value);
  const code = (sample: CodeSnippet) => isObject(sample.data.code) && sample.key ? sample.data.code[sample.key] : sample.data.code;

	const copyCode = async (idx: number, key?: string) => {
		try {
      const code = data.sample.samples[idx].code;
			await navigator.clipboard.writeText(isObject(code) && key ? code[key] : code as string);
			sendAlert({
				message: 'alert.code-sample.success',
				isTimer: true,
				showButtons: false
			});
		} catch {
			sendAlert({
				message: 'alert.code-sample.fail',
				isTimer: true,
				showButtons: false
			});
		}
	};

  const moveTo = (key: number | string) => {
    (typeof key === "number" ? codeSampleRefs[key] : subCodeSampleRefs[key])?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  };
</script>

<div id="code-sample-page" class="flex vertical">
	<h1>{title}</h1>
  <div id="code-samples-wrapper" class="flex horizontal marginalized">
    <div id="code-samples-sidebar" class="flex vertical">
      {#each data.sample.samples as sample, i (sample.title)}
        <button class="button-primary text-only" onclick={() => moveTo(i)}>
          {$t[sample.title] as string}
        </button>
        {#if isObject(sample.code)}
          {@const keys = Object.keys(sample.code)}

          {#each keys as key (key)}
            <div class="flex sub-button">
              <span class="span-icon img-extra-small" style="mask-image: url('/assets/arrow.svg'); transform: rotate(-90deg);"></span>
              <button class="button-primary text-only" onclick={() => moveTo(key)}>
                {$t[`samples.${data.sample.slug}.${key}`]}
              </button>
            </div>
          {/each}
        {/if}
      {/each}
    </div>

    <div id="code-samples" class="flex vertical">
      {#each data.sample.samples as sample, i (sample.title)}
        <div bind:this={codeSampleRefs[i]}>
          {#if isObject(sample.code)}
            {@const keys = Object.keys(sample.code)}

            <h2 style="margin-bottom: 4rem;">{$t[sample.title] as string}</h2>
            {#each keys as key (key)}
              <div bind:this={subCodeSampleRefs[key]} class="flex horizontal" style="gap: 2rem;">
                <button aria-label="Copy code" class="button-primary notched lighter" onclick={() => copyCode(i, key)}>
                  <span class="span-icon img-medium" style="mask-image: url('/assets/copy.svg');"></span>
                </button>
                <h2>{$t[`samples.${data.sample.slug}.${key}`]}</h2>
              </div>
              <pre><code>{code({ data: sample, key })}</code></pre>
            {/each}
          {:else}
            <div class="flex horizontal" style="gap: 2rem;">
              <button aria-label="Copy code" class="button-primary notched lighter" onclick={() => copyCode(i)}>
                <span class="span-icon img-medium" style="mask-image: url('/assets/copy.svg');"></span>
              </button>
              <h2>{$t[sample.title]}</h2>
            </div>
            <pre><code>{code({ data: sample })}</code></pre>
          {/if}
        </div>

        {#if i !== data.sample.samples.length - 1}
          <div class="divider"></div>
        {/if}
      {/each}
    </div>
  </div>
</div>

<style>
	#code-sample-page {
		.marginalized {
      gap: 1rem;
      padding: 0 2rem;

      > div {
        outline: 2px solid var(--border-color-primary);
      }
		}

    #code-samples-sidebar {
      position: sticky;
      z-index: 100;
      align-self: flex-start;
      top: calc(var(--nav-height) + 4rem);
      justify-content: flex-start;
      min-width: 200px;
      padding: 1rem;
      background-color: var(--bg-color-primary1);

      button {
        justify-content: flex-start;
        text-align: left;
      }

      .sub-button {
        margin-left: 1rem;

        .span-icon {
          align-self: center;
        }
      }
    }

    #code-samples {
      min-width: 0;
      flex: 1;
      padding: 2rem;

      > div {
        min-width: 0;
      }

      button {
        height: 3rem;
        width: 3rem;
      }
    }

		h2 {
			margin: 0;
		}

		h1 {
			text-align: center;
			margin: 8rem 0 0;
		}

		pre {
      container-type: inline-size;
			padding: 2rem;
			background-color: var(--bg-color-primary2);
      overflow-x: auto;
		}

		code {
			font-family:
				monospace,
				system-ui,
				-apple-system,
				BlinkMacSystemFont,
				'Segoe UI',
				Roboto,
				Oxygen,
				Ubuntu,
				Cantarell,
				'Open Sans',
				'Helvetica Neue',
				sans-serif;
			white-space: pre;
      font-size: clamp(12px, 2cqw, 1rem);
		}
	}

  @media (max-width: 1100px) {
    #code-samples-wrapper {
      align-items: flex-start;
      flex-direction: column;

      #code-samples {
        width: 100%;
        padding: 1rem;
      }
    }
  }

  @media (max-width: 680px) {
    #code-sample-page {
      #code-samples-wrapper {
        padding: 0 1rem;

        > div:nth-of-type(2) {
          outline: none;
        }
        

        #code-samples {
          width: 100%;
          padding: 0;
        }

        #code-samples-sidebar {
          position: static;
          z-index: 0;
          width: 100%;
          margin-bottom: 3rem;
        }
      }
    }
  }
</style>

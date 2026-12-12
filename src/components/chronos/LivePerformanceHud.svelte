<script lang="ts">
  import * as Popover from '@weluvabid/iris/components/ui/popover';
  import { buildPerformancePolyline } from '@lib/chronos/dashboard/performance-history.ts';

  let {
    fps,
    renderMs,
    workerMs,
    visibleTimers,
    frameSamples,
  }: {
    fps: number;
    renderMs: number;
    workerMs: number;
    visibleTimers: number;
    frameSamples: readonly number[];
  } = $props();

  let open = $state(false);
  const graphPoints = $derived(buildPerformancePolyline(frameSamples, 320, 70, 9));
</script>

<Popover.Root bind:open>
  <Popover.Portal>
    <Popover.Trigger
      class="fixed bottom-[max(1rem,env(safe-area-inset-bottom))] right-4 z-[60] inline-flex min-h-12 items-center gap-3 rounded-full border border-border bg-card/95 px-4 py-2 font-mono text-sm text-foreground shadow-lg backdrop-blur-md transition-colors hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring"
      aria-label={open ? 'Close performance details' : 'Open performance details'}
      aria-expanded={open}
    >
      <span class="size-2 shrink-0 rounded-full bg-emerald-500" aria-hidden="true"></span>
      <span class="tabular-nums"
        >{fps}<span class="ml-1 text-xs text-muted-foreground">FPS</span></span
      >
      <span class="h-5 w-px bg-border" aria-hidden="true"></span>
      <span class="tabular-nums"
        >{renderMs.toFixed(1)}<span class="ml-1 text-xs text-muted-foreground">ms</span></span
      >
      <svg
        class:rotate-180={open}
        class="size-4 shrink-0 text-muted-foreground transition-transform duration-150"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <path d="m18 15-6-6-6 6" />
      </svg>
    </Popover.Trigger>
  </Popover.Portal>

  <Popover.Content
    side="top"
    align="end"
    sideOffset={10}
    class="w-[min(24rem,calc(100vw-2rem))] rounded-xl border border-border bg-card p-4 text-card-foreground shadow-xl"
  >
    <div class="mb-4 flex items-center justify-between gap-3">
      <Popover.Title class="text-sm font-semibold">Performance details</Popover.Title>
      <span class="text-[10px] font-medium uppercase tracking-[0.16em] text-muted-foreground">
        Live
      </span>
    </div>

    <dl class="grid grid-cols-2 gap-x-5 gap-y-4">
      <div class="min-w-0">
        <dt class="text-xs text-muted-foreground">Frame rate</dt>
        <dd class="mt-1 font-mono text-xl font-semibold tabular-nums">
          {fps}<span class="ml-1 text-xs font-normal text-muted-foreground">FPS</span>
        </dd>
      </div>
      <div class="min-w-0">
        <dt class="text-xs text-muted-foreground">Canvas render</dt>
        <dd class="mt-1 font-mono text-xl font-semibold tabular-nums">
          {renderMs.toFixed(2)}<span class="ml-1 text-xs font-normal text-muted-foreground">ms</span
          >
        </dd>
      </div>
      <div class="min-w-0">
        <dt class="text-xs text-muted-foreground">Worker query</dt>
        <dd class="mt-1 font-mono text-xl font-semibold tabular-nums">
          {workerMs.toFixed(2)}<span class="ml-1 text-xs font-normal text-muted-foreground">ms</span
          >
        </dd>
      </div>
      <div class="min-w-0">
        <dt class="text-xs text-muted-foreground">Visible timers</dt>
        <dd class="mt-1 font-mono text-xl font-semibold tabular-nums">
          {visibleTimers.toLocaleString()}
        </dd>
      </div>
    </dl>

    <div class="mt-4 hidden border-t border-border pt-3 md:block">
      <div class="mb-2 flex items-center justify-between gap-3">
        <p class="text-[10px] font-semibold uppercase tracking-wider text-muted-foreground">
          Frame render history
        </p>
        <p class="font-mono text-[10px] tabular-nums text-muted-foreground">
          {frameSamples.length} samples
        </p>
      </div>
      <svg
        viewBox="0 0 320 70"
        preserveAspectRatio="none"
        class="h-16 w-full text-foreground"
        role="img"
        aria-label="Rolling canvas render duration history"
      >
        <path
          d="M0 10H320 M0 35H320 M0 60H320"
          stroke="currentColor"
          opacity=".12"
          stroke-dasharray="3 4"
          fill="none"
        />
        {#if graphPoints}
          <polyline
            points={graphPoints}
            stroke="currentColor"
            stroke-width="1.8"
            fill="none"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        {/if}
      </svg>
    </div>
  </Popover.Content>
</Popover.Root>

<script setup lang="ts">
// CVE-2023-0386: a SUID-root file served from a nosuid FUSE mount keeps its
// SUID bit when OverlayFS copies it up into a normal filesystem. Run it → root.
</script>

<template>
  <svg class="copyup" viewBox="0 0 1440 420" role="img"
       aria-label="OverlayFS copy-up preserves the SUID bit">
    <!-- stage 1: FUSE lower, nosuid -->
    <g transform="translate(20,40)">
      <rect class="box" width="320" height="250" rx="6" />
      <text class="cap" x="20" y="38">lower/ &#8212; FUSE</text>
      <text class="muted" x="20" y="68">mount: nosuid</text>
      <g transform="translate(20,96)">
        <rect class="file" width="280" height="64" rx="4" />
        <text class="mode" x="18" y="40">-rw<tspan class="bit-off">s</tspan>r-xr-x root</text>
      </g>
      <text class="verdict off" x="20" y="208">nosuid: SUID pomijany</text>
    </g>

    <text class="arrow" x="360" y="175">&#8594;</text>

    <!-- stage 2: overlay in user namespace -->
    <g transform="translate(400,40)">
      <rect class="box" width="320" height="250" rx="6" />
      <text class="cap" x="20" y="38">overlay (userns)</text>
      <text class="muted" x="20" y="68">user-ns bez uprawnień</text>
      <g transform="translate(20,92)">
        <rect class="layer" width="280" height="50" rx="4" />
        <text class="lyr" x="18" y="32">upper/ &#8212; ext4</text>
      </g>
      <g transform="translate(20,150)">
        <rect class="layer dim" width="280" height="50" rx="4" />
        <text class="lyr muted" x="18" y="32">lower/ &#8212; fuse</text>
      </g>
      <text class="verdict" x="20" y="238">merge dwóch warstw</text>
    </g>

    <text class="arrow hit" x="740" y="175">&#8594;</text>

    <!-- stage 3: copy-up into normal fs, SUID survives (the bug) -->
    <g transform="translate(780,40)">
      <rect class="box bug" width="320" height="250" rx="6" />
      <text class="cap amber" x="20" y="38">copy-up &#8594; upper/</text>
      <text class="muted" x="20" y="68">zwykły fs (ext4)</text>
      <g transform="translate(20,96)">
        <rect class="file keep" width="280" height="64" rx="4" />
        <text class="mode" x="18" y="40">-rw<tspan class="bit-on">s</tspan>r-xr-x root</text>
      </g>
      <text class="verdict on" x="20" y="208">SUID zostaje = CVE</text>
    </g>

    <text class="arrow hit" x="1120" y="175">&#8594;</text>

    <!-- stage 4: exec → root -->
    <g transform="translate(1160,40)">
      <rect class="box root" width="260" height="250" rx="6" />
      <text class="cap red" x="20" y="38">./exp</text>
      <text class="muted" x="20" y="68">uruchom plik</text>
      <g transform="translate(20,110)">
        <text class="shell" x="0" y="0"># whoami</text>
        <text class="shell root-txt" x="0" y="46">root</text>
        <text class="shell root-txt" x="0" y="92">uid=0(root)</text>
      </g>
    </g>
  </svg>
</template>

<style scoped>
.copyup { width: 100%; height: auto; display: block; }
.copyup text { font-family: var(--mono); }
.box { fill: var(--bg-2); stroke: var(--grid); stroke-width: 1; }
.box.bug { stroke: var(--amber); }
.box.root { stroke: var(--red); }
.cap { fill: var(--fg); font-size: 26px; font-weight: 700; }
.cap.amber { fill: var(--amber); }
.cap.red { fill: var(--red); }
.muted { fill: var(--dim); font-size: 19px; }
.file { fill: #ffffff; stroke: var(--grid); }
.file.keep { stroke: var(--amber); }
.mode { fill: var(--fg); font-size: 24px; }
.bit-off { fill: var(--red); text-decoration: line-through; }
.bit-on { fill: var(--amber); font-weight: 800; }
.layer { fill: #ffffff; stroke: var(--grid); }
.layer.dim { opacity: 0.6; }
.lyr { fill: var(--fg); font-size: 22px; }
.lyr.muted { fill: var(--dim); }
.verdict { fill: var(--dim); font-size: 21px; }
.verdict.off { fill: var(--red); }
.verdict.on { fill: var(--amber); font-weight: 700; }
.arrow { fill: var(--dim); font-size: 48px; }
.arrow.hit { fill: var(--amber); }
.shell { fill: var(--dim); font-size: 24px; }
.shell.root-txt { fill: var(--green); font-weight: 700; font-size: 28px; }
</style>

# Photosphere

A code-less, attribute-driven visual OS prototype. The whole app is one file, `index.html`: no inline `<script>` or `<style>` blocks, only markup attributes plus `<script src>` and `<link href>` tags that load pinned CDN libraries.

コード不要・属性駆動のビジュアルOSのプロトタイプです。アプリ本体は `index.html` 1ファイルのみで、インラインの `<script>` / `<style>` はありません。

## Files

```
Photosphere/
├── index.html
└── README.md
```

## Run

1. Open `index.html` in a modern browser (internet access is needed to load the CDN libraries), or
2. Publish the repository with GitHub Pages and open the page URL.

## Features

- English / 日本語 switch (persisted)
- Eight colour themes including dark and light (persisted)
- CSS-only animated background (Animate.css and Tailwind animations)
- Network panel: online state, link type, downlink, RTT, host count, transferred size (Network Information API)
- Traffic inventory: host, initiator type, protocol, bytes, duration for every loaded resource (Resource Timing API), with live updates and host filter
- Security checks: secure context, plain-HTTP resources, framing, cross-origin isolation

## Libraries

Tailwind CSS (Play CDN) 3.4.17, daisyUI 4.12.14, Animate.css 4.1.1, Alpine.js 3.14.8 with the Persist and Collapse plugins.

## Scope and limits

A browser page cannot capture raw packets. This version reports what the browser exposes: connection hints and per-resource timing. Some fields (for example transfer size) are hidden for cross-origin resources that do not send `Timing-Allow-Origin`, and the Network Information API is unavailable in some browsers. The CDN scripts are version-pinned but have no Subresource Integrity hashes yet.

## Roadmap

Deeper packet-level analysis (for example via an external capture agent feeding Wireshark, Zeek or Suricata data into the page), WebSocket / WebTransport / WebRTC statistics, in-browser analytics with DuckDB-Wasm and Apache ECharts, local-first storage with IndexedDB and PouchDB, Web Crypto based integrity checks, and htmx / Datastar attribute vocabularies.

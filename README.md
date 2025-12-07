<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>KhanceptDesigns – Product Showcase</title>
<meta name="description" content="KhanceptDesigns professional product promotion and showcase. Browse featured products with accessible, responsive layout." />
<meta name="theme-color" content="#111111">

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;500;700&display=swap" rel="stylesheet">

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ItemList",
  "name": "KhanceptDesigns Featured Products",
  "itemListElement": [
    {
      "@type": "Product",
      "name": "Product Title",
      "url": "https://your-product-link.com",
      "description": "Your product caption or short description goes here."
    },
    {
      "@type": "Product",
      "name": "Another Product",
      "url": "https://your-product-link.com",
      "description": "Replace this with your own caption and link."
    }
  ]
}
</script>

<style>
    :root{
        --bg: #f5f5f5;
        --card-bg: #ffffff;
        --accent: #111;
        --accent-contrast: #ffffff;
        --muted: #666;
        --radius: 10px;
        --gap: 24px;
    }

    @media (prefers-color-scheme: dark) {
        :root {
            --bg: #0b0b0b;
            --card-bg: #0f0f0f;
            --accent: #f5f5f5;
            --accent-contrast: #0b0b0b;
            --muted: #bbb;
        }
    }

    body {
        font-family: 'Montserrat', sans-serif;
        margin: 0;
        background: var(--bg);
        color: var(--accent);
        line-height: 1.4;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
    }

    header {
        background: var(--accent);
        color: var(--accent-contrast);
        padding: 40px 20px;
        text-align: center;
    }

    header h1 {
        margin: 0;
        font-size: 2.4rem;
        letter-spacing: 1px;
    }

    header p {
        margin: 8px 0 0;
        opacity: 0.92;
        font-weight: 300;
    }

    .container {
        width: 94%;
        max-width: 1100px;
        margin: 36px auto;
    }

    .section-title {
        font-size: 1.75rem;
        margin-bottom: 14px;
        text-align: center;
        font-weight: 700;
    }

    /* Controls */
    .controls {
        display:flex;
        gap:12px;
        justify-content:center;
        align-items:center;
        margin-bottom:18px;
        flex-wrap:wrap;
    }

    .search {
        display:flex;
        gap:8px;
        align-items:center;
    }

    .search input[type="search"]{
        padding:10px 12px;
        border-radius: 8px;
        border: 1px solid rgba(0,0,0,0.08);
        min-width:220px;
        font-size:0.95rem;
    }

    .filter {
        display:flex;
        gap:8px;
        align-items:center;
    }

    .filter button {
        padding:8px 12px;
        background:transparent;
        border:1px solid rgba(0,0,0,0.08);
        border-radius:8px;
        cursor:pointer;
        font-size:0.9rem;
    }

    .filter button[aria-pressed="true"]{
        background: var(--accent);
        color: var(--accent-contrast);
        border-color: transparent;
    }

    /* Product grid */
    .product-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
        gap: var(--gap);
    }

    .product-card {
        background: var(--card-bg);
        border-radius: var(--radius);
        overflow: hidden;
        box-shadow: 0 3px 12px rgba(0,0,0,0.08);
        transition: transform 180ms ease, box-shadow 180ms ease;
        display:flex;
        flex-direction:column;
    }

    @media (prefers-reduced-motion: reduce) {
        .product-card { transition: none; }
    }

    .product-card:focus-within,
    .product-card:hover {
        transform: translateY(-6px);
        box-shadow: 0 10px 24px rgba(0,0,0,0.12);
    }

    .product-media {
        position:relative;
        overflow:hidden;
        display:block;
    }

    .product-media img {
        width:100%;
        height: 200px;
        object-fit:cover;
        display:block;
    }

    .product-info {
        padding: 14px;
        display:flex;
        flex-direction:column;
        gap:8px;
        flex:1 1 auto;
    }

    .product-info h3 {
        margin:0;
        font-size:1.05rem;
        font-weight:600;
    }

    .product-info p {
        font-size:0.92rem;
        margin:0;
        color:var(--muted);
        flex:1 1 auto;
    }

    .product-actions {
        display:flex;
        gap:10px;
        align-items:center;
        margin-top:10px;
    }

    .product-actions a,
    .product-actions button {
        padding:8px 12px;
        background: var(--accent);
        color: var(--accent-contrast);
        border-radius:8px;
        text-decoration:none;
        border: none;
        cursor:pointer;
        font-size:0.9rem;
    }

    .product-actions button {
        background:transparent;
        color:var(--accent);
        border:1px solid rgba(0,0,0,0.08);
    }

    footer {
        text-align:center;
        padding:20px;
        background:var(--accent);
        color:var(--accent-contrast);
        margin-top:40px;
    }

    /* Lightbox modal */
    .modal {
        position:fixed;
        inset:0;
        display:flex;
        align-items:center;
        justify-content:center;
        background:rgba(0,0,0,0.6);
        z-index:1000;
        padding:20px;
        visibility:hidden;
        opacity:0;
        transition:opacity 160ms ease, visibility 160ms ease;
    }

    .modal[open] {
        visibility:visible;
        opacity:1;
    }

    .modal-dialog {
        max-width:900px;
        width:100%;
        background:var(--card-bg);
        border-radius:10px;
        overflow:hidden;
        outline: none;
    }

    .modal-dialog img {
        width:100%;
        height:auto;
        display:block;
    }

    .modal-close {
        display:flex;
        justify-content:flex-end;
        padding:8px;
    }

    .sr-only {
        position:absolute;
        width:1px;
        height:1px;
        padding:0;
        margin:-1px;
        overflow:hidden;
        clip:rect(0,0,0,0);
        white-space:nowrap;
        border:0;
    }
</style>
</head>
<body>

<header>
    <h1>KhanceptDesigns</h1>
    <p>Professional Product Promotion & Showcase</p>
</header>

<main class="container" id="main" role="main">
    <h2 class="section-title">Featured Products</h2>

    <div class="controls" aria-hidden="false">
        <form class="search" role="search" aria-label="Search products" onsubmit="return false;">
           *


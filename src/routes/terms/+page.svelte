<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Viscosity Converter</title>
  <meta name="description" content="Read the terms and conditions for using the Viscosity Converter and understand your rights and responsibilities." />
  <meta property="og:title" content="Terms and Conditions | Viscosity Converter" />
  <meta property="og:description" content="Understand the terms governing the use of this viscosity conversion tool." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>
    
    <p class="post-meta">Effective Date: April 29, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By using the <strong>Viscosity Converter</strong>, you agree to these <strong>Terms and Conditions</strong>. If you do not agree, you should discontinue use of the tool.</p>

    <h2>2. Use of the Tool</h2>
    <p>This converter is provided for general informational and technical purposes. While it is designed to deliver accurate results, <strong>no guarantee is made regarding absolute accuracy</strong>. Users should verify results when used in critical applications.</p>

    <h2>3. No Liability</h2>
    <p>The tool is provided on an <strong>as is basis</strong>. We are not responsible for any loss, damage, or consequences resulting from the use of the converter. This includes errors, misinterpretations, or reliance on calculated values.</p>

    <h2>4. User Responsibility</h2>
    <p>You agree to use the converter responsibly. This includes:</p>
    <ul>
      <li>Ensuring values are entered correctly</li>
      <li>Verifying results for critical applications</li>
      <li>Using the tool in accordance with applicable standards</li>
    </ul>

    <h2>5. Intellectual Property</h2>
    <p>All content, design, and functionality of the converter are protected. You may use the tool freely, but you may not reproduce or redistribute it without permission.</p>

    <h2>6. Availability</h2>
    <p>We aim to keep the converter accessible at all times, but availability is not guaranteed. The tool may be updated, modified, or removed without notice.</p>

    <h2>7. Third Party Resources</h2>
    <p>The interface may rely on external styling resources. These do not affect the functionality or data handling of the converter.</p>

    <h2>8. Changes to Terms</h2>
    <p>These Terms may be updated periodically. Continued use of the converter indicates acceptance of any changes.</p>

    <h2>9. Governing Use</h2>
    <p>Use of the converter must comply with applicable laws and regulations. Any misuse may result in restricted access.</p>

    <p class="italic-note"><em>Use the tool with care and understanding. Accurate inputs and responsible use lead to reliable results.</em></p>
  </article>
</div>

<style>
  .post-layout { max-width: 800px; padding-top: 2rem; padding-bottom: 4rem; }
  .breadcrumbs { display: flex; gap: 0.5rem; margin-bottom: 1.5rem; font-size: 0.9rem; }
  .prose { line-height: 1.8; }
  .post-meta { font-size: 0.9rem; margin-bottom: 2rem; border-bottom: 1px solid #ddd; padding-bottom: 1rem; }
  h1, h2 { color: var(--brand-green); }
  .italic-note { text-align: center; margin-top: 3rem; }
</style>
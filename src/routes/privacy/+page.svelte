<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Viscosity Converter</title>
  <meta name="description" content="Learn how the Viscosity Converter protects your privacy with a fully client side and no data collection approach." />
  <meta property="og:title" content="Privacy Policy | Viscosity Converter" />
  <meta property="og:description" content="Understand how your data remains private with a fully local viscosity conversion tool." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>
    
    <p class="post-meta">Effective Date: April 29, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Viscosity Converter</strong>. This tool is designed with a strict <strong>privacy first approach</strong>, ensuring that your experience remains secure and free from data collection. This Privacy Policy explains how information is handled when using the converter.</p>

    <p>All functionality operates entirely within your browser. <strong>No personal data is collected, stored, or transmitted</strong>. Every value you enter remains on your device and is never shared externally.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>The converter is intentionally built to avoid collecting any form of user data. This includes:</p>
    <ul>
      <li><strong>Personal information</strong> such as names or contact details</li>
      <li><strong>Usage data</strong> including device, browser, or location details</li>
      <li><strong>Input values</strong> entered into the converter fields</li>
      <li><strong>Tracking data</strong> such as cookies or analytics</li>
    </ul>

    <p>Because the system is fully client side, your data remains private at all times.</p>

    <h2>3. How the Converter Operates</h2>
    <p>When using the tool, all actions are processed locally. This means:</p>
    <ul>
      <li>Values are entered directly into your browser</li>
      <li>Conversions are calculated instantly on your device</li>
      <li>No communication with external servers occurs</li>
    </ul>

    <p>This ensures <strong>complete control over your data</strong> and eliminates external risks.</p>

    <h2>4. External Resources</h2>
    <p>The interface uses styling resources such as Bootstrap delivered through public content networks. These resources do not interact with your input or collect identifiable data from your activity within the converter.</p>

    <h2>5. Cookies and Tracking</h2>
    <p>This tool does <strong>not use cookies or tracking technologies</strong>. Your session remains temporary and isolated within your browser.</p>

    <h2>6. Security</h2>
    <p>Since no data is collected or stored, the risk of data exposure is minimized. We recommend using updated browsers to ensure the best possible security experience.</p>

    <h2>7. Global Compliance</h2>
    <p>The converter aligns with privacy standards such as <strong>GDPR</strong> and <strong>CCPA</strong> by design, as it does not process personal information.</p>

    <h2>8. Updates</h2>
    <p>This Privacy Policy may be updated periodically. Changes will be reflected with a revised effective date.</p>

    <p class="italic-note"><em>Your privacy is preserved by design. No data collection means complete control stays with you.</em></p>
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
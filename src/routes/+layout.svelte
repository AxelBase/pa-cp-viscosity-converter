<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  import { onMount } from 'svelte';

  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;

  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }

  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar sticky-top bg-white shadow-sm">
  <nav class="container d-flex justify-content-between align-items-center py-2">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img" />
        <span class="brand-name ms-2">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2"
          on:click={toggleDropdown}
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
          </svg>
          <span class="d-none d-md-inline">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$3</span> <span>1 Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$5</span> <span>2 Coffees</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$10</span> <span>3 Coffees</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-link">
              Custom Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9" on:click={closeDropdown} class="crypto-link">
              Bitcoin (Crypto)
            </a>
          </div>
        {/if}
      </div>
    </div>

    <ul class="nav-links d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-fancy" href="{base}/">Home</a></li>
      <li><a class="nav-link-fancy" href="{base}/#about">About</a></li>
      <li><a class="nav-link-fancy" href="{base}/#how-to-use">How to use</a></li>
      <li><a class="nav-link-fancy" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-fancy" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main class="flex-grow-1">
  <slot />
</main>

<footer class="releative py-3 bg-white border-top">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
    <p class="m-0 text-muted">
      &copy; {currentYear} AxelBase Pa·s ↔ cP Viscosity Converter
    </p>
    <div class="d-flex gap-4">
      <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
      <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  .logo-img { height: 38px; transition: transform 0.3s ease; }
  .logo-img:hover { transform: rotate(10deg); }

  .brand-name {
    color: var(--capri-blue);
    font-weight: 700;
    font-size: 1.4rem;
    letter-spacing: -0.5px;
  }

  /* BMAC Button Styles */
  .bmac-button {
    background: var(--capri-blue);
    color: white;
    border: none;
    padding: 8px 20px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.9rem;
    transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    box-shadow: 0 4px 15px rgba(27, 85, 131, 0.2);
  }

  .bmac-button:hover {
    background: var(--capri-hover);
    transform: scale(1.05);
  }

  /* Fancy Dropdown */
  .bmac-dropdown {
    position: absolute;
    top: 100%;
    left: 0;
    width: 240px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
    padding: 10px;
    z-index: 1050;
    border: 1px solid rgba(0,0,0,0.05);
  }

  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 15px;
    color: #444;
    text-decoration: none;
    border-radius: 12px;
    transition: all 0.2s;
    font-weight: 500;
  }

  .bmac-dropdown a:hover {
    background: var(--capri-light);
    color: var(--capri-blue);
  }

  .amount {
    color: var(--capri-blue);
    font-weight: 700;
    font-size: 1.1rem;
  }

  .custom-link, .crypto-link {
    border-top: 1px solid #eee;
    margin-top: 5px;
    font-size: 0.9rem;
    justify-content: center !important;
  }

  /* Nav Links */
  .nav-link-fancy {
    text-decoration: none;
    color: #555;
    font-weight: 600;
    position: relative;
    padding: 5px 0;
    transition: color 0.3s;
  }

  .nav-link-fancy:hover { color: var(--capri-blue); }
  
  .nav-link-fancy::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0;
    width: 0; height: 2px;
    background: var(--capri-blue);
    transition: width 0.3s;
  }

  .nav-link-fancy:hover::after { width: 100%; }

  /* Footer Links */
  .footer-link {
    text-decoration: none;
    color: #777;
    font-size: 0.85rem;
    transition: color 0.2s;
  }
  .footer-link:hover { color: var(--capri-blue); }
</style>
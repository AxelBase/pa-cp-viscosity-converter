<script>
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  let pas = '';
  let cp = '';

  function updateFromPas() {
    if (pas === '' || isNaN(Number(pas))) {
      cp = '';
    } else {
      const value = Number(pas) * 1000;
      cp = Number(value.toFixed(5)).toString();
    }
  }

  function updateFromCp() {
    if (cp === '' || isNaN(Number(cp))) {
      pas = '';
    } else {
      const value = Number(cp) / 1000;
      pas = Number(value.toFixed(5)).toString();
    }
  }
</script>

<svelte:head>
  <title>Pa·s to cP Converter | High Precision Viscosity Conversion Tool</title>
  <meta name="description" content="Convert between Pascal seconds and centipoise instantly with high precision. Live bidirectional viscosity converter with 5 decimal accuracy." />
  <meta property="og:title" content="Pa·s to cP Converter | High Precision Tool" />
  <meta property="og:description" content="Accurate real time viscosity conversion between Pa·s and cP with consistent 5 decimal precision." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="page-wrapper">
  <section id="home" class="py-5" in:fade={{ duration: 800 }}>
    <div class="container">
      <div class="text-center mb-5">
        <h1 class="display-4 fw-bold mb-3" style="color: var(--capri-blue)">
          Viscosity Converter
        </h1>
        <p class="text-muted mx-auto" style="max-width: 600px;">
          Precision fluid dynamics tools by AxelBase. Convert between Pascal-seconds and centipoise instantly.
        </p>
      </div>

      <div class="row justify-content-center">
        <div class="col-12 col-md-8 col-lg-5">
          <div class="card p-4 p-md-5 hover-lift">
            <div class="mb-4">
              <label for="pas-input" class="form-label fw-bold text-secondary">Pascal-seconds (Pa·s)</label>
              <input
                id="pas-input"
                type="number"
                class="form-control form-control-lg text-center"
                placeholder="0.00000"
                bind:value={pas}
                on:input={updateFromPas}
              />
            </div>

            <div class="text-center my-3">
              <div class="swap-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m7 15 5 5 5-5"/><path d="m7 9 5-5 5 5"/></svg>
              </div>
            </div>

            <div class="mb-4">
              <label for="cp-input" class="form-label fw-bold text-secondary">Centipoise (cP)</label>
              <input
                id="cp-input"
                type="number"
                class="form-control form-control-lg text-center"
                placeholder="0.00000"
                bind:value={cp}
                on:input={updateFromCp}
              />
            </div>

            <div class="info-pill text-center">
              1 Pa·s = 1000 cP
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

<section id="about" class="py-5 bg-white">
  <div class="container py-4">
    <h2 class="fw-bold mb-4" style="color: var(--capri-blue)">About AxelBase</h2>

    <p class="lead text-muted">
      AxelBase focuses on delivering fast, accurate, and reliable engineering utilities designed for real world use.
    </p>

    <p>
      This viscosity converter is built around a simple but important goal: to provide consistent and precise conversion between Pascal seconds and centipoise without unnecessary complexity. In many technical fields, even small variations in numerical values can affect outcomes. Whether working with fluid analysis, material testing, or industrial systems, maintaining reliable data is essential. This tool ensures that conversions remain stable, predictable, and easy to interpret.
    </p>

    <p>
      The relationship between these two units is straightforward, but accuracy depends on how that relationship is applied. By using a fixed conversion ratio and controlled rounding, the converter delivers results that are both precise and readable. Each value is formatted to five decimal places, which provides enough detail for most engineering and laboratory applications while avoiding the clutter of excessive precision.
    </p>

    <p>
      One of the key advantages of this tool is its live bidirectional functionality. As values are entered, the corresponding unit updates instantly. This removes the need for manual calculation and reduces the risk of inconsistency when switching between units. The approach also prevents rounding drift, ensuring that repeated conversions remain stable over time.
    </p>

    <p>
      The converter operates entirely within your browser, meaning all calculations are performed locally. This results in faster response times and a more secure experience, as no data is transmitted or stored externally. The design is intentionally minimal, focusing on clarity, speed, and usability.
    </p>

    <p>
      AxelBase tools are developed with both professionals and learners in mind. Engineers benefit from reliable precision, while students gain a clearer understanding of how units relate to one another. By combining simplicity with technical accuracy, this converter supports a wide range of use cases without unnecessary overhead.
    </p>

    <p>
      Ultimately, the goal is to make accurate conversion effortless. By removing friction from the process and ensuring consistent results, this tool allows users to focus on their work rather than the mechanics of unit conversion.
    </p>
  </div>
</section>

<section id="how-to-use" class="py-5">
  <div class="container py-4">
    <h2 class="fw-bold mb-4" style="color: var(--capri-blue)">How to Use</h2>

    <p>
      Using the viscosity converter is designed to be straightforward while still maintaining a high level of accuracy. The interface focuses on simplicity, allowing you to enter values and receive results instantly without additional steps or configuration.
    </p>

    <p>
      To begin, locate the two input fields on the converter. One represents Pascal seconds, and the other represents centipoise. You only need to enter a value into one of these fields. As you type, the corresponding value in the other field will update automatically. This live behavior ensures that both values remain synchronized at all times.
    </p>

    <p>
      The conversion happens in real time, meaning there is no need to press a button or submit a form. This is particularly useful when testing multiple values or adjusting inputs quickly. The instant feedback helps you understand how changes in one unit affect the other without delay.
    </p>

    <p>
      All results are displayed with five decimal places. This level of precision provides a reliable balance between detail and readability. It ensures that values are accurate enough for most technical applications while remaining easy to interpret. The rounding is applied consistently, which prevents small discrepancies from appearing during repeated use.
    </p>

    <p>
      If you need to use the result elsewhere, you can simply copy the value directly from the field. The formatting is clean and ready for use in reports, calculations, or documentation. Because the conversion is handled locally, the response time remains fast even during rapid input.
    </p>

    <p>
      It is also important to note that the converter accepts only valid numeric input. If the field is cleared or an invalid value is entered, the corresponding field will reset to maintain stability. This prevents errors from propagating through the system.
    </p>

    <p>
      For best results, enter values carefully and verify units before use in critical applications. While the converter ensures consistency, understanding the context of your data will always improve accuracy. With its real time updates and controlled precision, the tool provides a reliable foundation for working with viscosity values efficiently.
    </p>
  </div>
</section>

<section id="faq" class="py-5 bg-white mb-5">
  <div class="container py-4">
    <h2 class="fw-bold mb-4" style="color: var(--capri-blue)">FAQ</h2>

    <div class="accordion accordion-flush" id="faqAccordion">

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            What is the relationship between Pascal seconds and centipoise
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            One Pascal second is equal to one thousand centipoise. This relationship is fixed and forms the basis of all conversions between these two units.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            Why is five decimal precision used
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Five decimal places provide a balance between accuracy and readability. This level of precision is sufficient for most engineering and laboratory applications while keeping values easy to interpret.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            How does live conversion improve accuracy
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Live conversion keeps both units synchronized at all times. This prevents inconsistencies that can occur when values are converted manually or in separate steps.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            Can rounding errors occur during repeated conversions
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Controlled rounding ensures that values remain stable. By applying the same precision consistently, the converter prevents rounding drift across repeated calculations.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            Is my data stored or tracked
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            No data is stored or transmitted. All calculations are performed locally in your browser, ensuring complete privacy and fast performance.
          </div>
        </div>
      </div>

    </div>
  </div>
</section> 
 
</div>

<style>
  .swap-icon {
    width: 50px;
    height: 50px;
    background: var(--capri-light);
    color: var(--capri-blue);
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 10px rgba(0,0,0,0.05);
  }

  .info-pill {
    background: var(--capri-light);
    color: var(--capri-blue);
    padding: 8px 20px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.85rem;
  }

  section { scroll-margin-top: 100px; }
</style>
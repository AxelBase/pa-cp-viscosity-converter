<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Why Accurate Viscosity Conversion Matters in Fluid Analysis', 
      description: 'Even minor rounding differences between Pa·s and cP can impact calculations in fluid dynamics, lubrication, and material processing. Learn why precision is critical.',
      category: 'Engineering' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Understanding the Relationship Between Pascal-Seconds and Centipoise', 
      description: 'A clear breakdown of how SI and CGS viscosity units relate, including where each unit is commonly used in science and industry.',
      category: 'Education'
    },
    { 
      href: '/blog/posts/post3', 
      title: 'How Live Bidirectional Conversion Improves Measurement Consistency', 
      description: 'Explore how real-time updates in both directions ensure stable results and eliminate discrepancies when switching between viscosity units.',
      category: 'Tech'
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Why Five Decimal Precision Is Enough for Most Applications', 
      description: 'Understand the balance between readability and accuracy, and why five decimal places provide reliable results without unnecessary complexity.',
      category: 'Precision'
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Common Use Cases: From Oils to Industrial Fluids', 
      description: 'Discover where viscosity conversion is used in real-world scenarios, including lubrication systems, food processing, and chemical engineering.',
      category: 'Applications'
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Preventing Rounding Errors in Repeated Conversions', 
      description: 'Learn how consistent conversion ratios and controlled rounding prevent cumulative errors when values are converted multiple times.',
      category: 'Math'
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Best Practices for Reading and Interpreting Viscosity Values', 
      description: 'Tips for accurately understanding viscosity data, avoiding misinterpretation, and ensuring correct unit usage in technical contexts.',
      category: 'Guides'
    }
  ];
</script>

<svelte:head>
  <title>Blog | Viscosity Insights</title>
  <meta name="description" content="In-depth articles about viscosity units, precision conversion, and best practices." />
</svelte:head>

<div class="blog-wrapper">
  <div class="container py-5">
    <header class="blog-header text-center" in:fade={{ duration: 800 }}>
      <span class="badge-accent mb-3">Knowledge Hub</span>
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-green)">
        Viscosity Insights
      </h1>
      <p class="subtitle lead text-muted mx-auto" style="max-width: 650px;">
        Technical explanations and practical guidance for converting between Pascal-seconds (Pa·s) and centipoise (cP).
      </p>
    </header>

    <div class="posts-grid">
      {#each posts as post, i}
        <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
          <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
            <div class="card-body d-flex flex-column p-4">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <span class="post-category">{post.category}</span>
                <span class="dot"></span>
              </div>
              <h2 class="post-title">{post.title}</h2>
              <p class="post-description flex-grow-1">{post.description}</p>
              <div class="read-more-group">
                <span class="read-more">Read Article</span>
                <span class="arrow">→</span>
              </div>
            </div>
          </a>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  .blog-wrapper {
    background: linear-gradient(180deg, #e9f7ef 0%, #fafafa 300px);
    min-height: 100vh;
  }

  .blog-header {
    margin-bottom: 5rem;
    padding-top: 2rem;
  }

  .badge-accent {
    display: inline-block;
    background: rgba(25, 135, 84, 0.1);
    color: var(--brand-green);
    padding: 6px 16px;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  .post-card {
    border: 1px solid rgba(25, 135, 84, 0.05);
    border-radius: 28px;
    background: white;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.03);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(25, 135, 84, 0.1);
    border-color: rgba(25, 135, 84, 0.2);
  }

  .post-category {
    font-size: 0.7rem;
    font-weight: 800;
    color: var(--brand-green);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .dot {
    height: 6px;
    width: 6px;
    background-color: var(--brand-green);
    border-radius: 50%;
    opacity: 0.3;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: #1a1a1a;
    margin-bottom: 1rem;
    line-height: 1.3;
    transition: color 0.3s;
  }

  .post-card:hover .post-title {
    color: var(--brand-green);
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more-group {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: auto;
  }

  .read-more {
    font-weight: 700;
    color: var(--brand-green);
    font-size: 0.9rem;
  }

  .arrow {
    color: var(--brand-green);
    transition: transform 0.3s ease;
  }

  .post-card:hover .arrow {
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
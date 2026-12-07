---
layout: default
title: About the Small Team Behind Our Free Cost Calculators
meta_title: "About the Small Team Behind Our Free Cost Calculators"
meta_description: "About How Much Does It Cost USA: free cost calculators and guides that show what home, car, and moving jobs cost across the USA, with price ranges."
permalink: /about/
breadcrumb: About
schema: |
  {
    "@context": "https://schema.org",
    "@type": "AboutPage",
    "name": "About How Much Does It Cost USA",
    "url": "https://howmuchdoesitcostusa.com/about/",
    "description": "How Much Does It Cost USA publishes free cost calculators and guides that show what home, car, and moving jobs cost in the USA."
  }
---

<section class="hero page-hero">
  <div class="wrap">
    <nav class="breadcrumb"><a href="/">Home</a> / <span aria-current="page">About</span></nav>
    <div class="hero-badge"><span class="hero-badge-dot"></span>About How Much Does It Cost USA</div>
    <h1>About How Much Does It Cost <span class="accent">USA</span></h1>
    <p class="hero-copy">How Much Does It Cost USA is a small team that builds free online tools. We make cost calculators and guides that show what home, car, and moving jobs cost in the USA, in plain English, with no sign-up and no guesswork.</p>
    <div class="hero-actions">
      <a class="btn btn-primary" href="{{ '/tools/' | relative_url }}">Browse All Calculators</a>
      <a class="btn btn-secondary" href="{{ '/contact/' | relative_url }}">Contact Us</a>
    </div>
    <ul class="trust-row">
      <li>Free forever</li>
      <li>No sign-up</li>
      <li>USA prices</li>
    </ul>
  </div>
</section>

<section class="summary-section">
  <div class="summary-grid">
    <div class="summary-card">
      <div class="summary-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M8.5 12.5l2.5 2.5 4.5-5"/></svg></div>
      <h2>Free forever</h2>
      <p>Every calculator and guide is free, with no paywall and no trial.</p>
    </div>
    <div class="summary-card">
      <div class="summary-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M5 20c0-3.5 3-5.5 7-5.5s7 2 7 5.5"/><line x1="4" y1="4" x2="20" y2="20"/></svg></div>
      <h2>No sign-up</h2>
      <p>No account, no email, no sign-up. Just open a page and get your price.</p>
    </div>
    <div class="summary-card">
      <div class="summary-icon" aria-hidden="true"><span style="font-weight:800">$</span></div>
      <h2>USA prices</h2>
      <p>Every price is a sample estimated USA range, in plain English.</p>
    </div>
  </div>
</section>

<section class="wrap">
  {% assign calc_count = site.pages | where_exp: "p", "p.url contains 'cost-calculator'" | size %}
  {% assign guide_count = site.posts | size %}
  {% assign page_count = calc_count | plus: site.posts.size | plus: 6 %}
  <div class="counters stats-band reveal">
    <div class="counter">
      <div class="num"><span class="count" data-count="{{ calc_count }}">{{ calc_count }}</span></div>
      <div class="cap">Calculators</div>
    </div>
    <div class="counter">
      <div class="num"><span class="count" data-count="{{ guide_count }}">{{ guide_count }}</span></div>
      <div class="cap">Guides</div>
    </div>
    <div class="counter">
      <div class="num"><span class="count" data-count="{{ page_count }}">{{ page_count }}</span></div>
      <div class="cap">Pages</div>
    </div>
    <div class="counter">
      <div class="num"><span class="count" data-count="1240" data-prefix="$">$1,240</span></div>
      <div class="cap">Typical move</div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-wrap two-column">
    <div class="copy-block">
      <p class="eyebrow">What We Are</p>
      <h2>A focused resource for everyday cost questions</h2>
      <p>Our mission is simple: give every American a straight, honest price before they hire someone. A roof, a fence, a move, or a repaint should not start with a guess or a sales call. It should start with a number you can check, a breakdown you can read, and sources you can open. That is what we build, one calculator and one guide at a time.</p>
      <p>The site covers the jobs Americans price most often before they hire someone. On the home side, that means roof replacement, fences, central air installation, and house painting. On the car side, it means oil changes, car wraps, and car painting. For moving, it means local and long distance moves by home size and distance. Each job has its own calculator and most have a matching guide, so you can get a number fast and then read the detail behind it.</p>
    </div>
    <aside class="visual-card">
      <p class="visual-label">Our approach</p>
      <h3>Useful tools should explain the price, not just display a number.</h3>
      <ul class="visual-list">
        <li><span class="visual-check">&#10003;</span>Simple inputs that match the information you usually have</li>
        <li><span class="visual-check">&#10003;</span>Visible breakdowns and guidance for interpreting the result</li>
        <li><span class="visual-check">&#10003;</span>Layouts that work on phones, tablets and desktop screens</li>
      </ul>
    </aside>
  </div>
</section>

<section class="section alt">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">Who Writes This</p>
      <h2>Written by Daniel Carter, our cost researcher</h2>
      <p class="section-copy">Daniel Carter is the pen name of the lead researcher behind How Much Does It Cost USA. He reads the published price data for every job on this site, checks each figure against named public sources before it goes live, and updates a page when its source changes its prices. The work is research, not guesswork, and it is the same method behind every calculator and guide here.</p>
    </div>
    <div class="cards-grid">
      <div class="info-card">
        <h3>Reads the sources first</h3>
        <p>Every price starts from published US data: Angi, HomeAdvisor, This Old House, the US Bureau of Labor Statistics, HUD, and retailer pricing from Home Depot and Lowes.</p>
      </div>
      <div class="info-card">
        <h3>Checks every figure</h3>
        <p>No number goes live unchecked. Ranges are compared across sources, disagreements are shown with their source and scope, and nothing is merged into a single invented figure.</p>
      </div>
      <div class="info-card">
        <h3>Updates when prices move</h3>
        <p>When a source updates its prices, the page follows. The piano moving range was updated the same week Angi revised its page, and the fence calculator was realigned when its guide was re-verified.</p>
      </div>
      <div class="info-card">
        <h3>Independent of the sellers</h3>
        <p>Daniel does not sell the services priced here and takes no payment from the companies named in the guides, so the numbers stay independent of any quote or sales call.</p>
      </div>
    </div>
  </div>
</section>

<section class="section alt">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">Who We Help</p>
      <h2>Built for people comparing options and checking prices</h2>
      <p class="section-copy">The tools support quick price checks across home, car and moving jobs.</p>
    </div>
    <div class="cards-grid">
      <div class="info-card">
        <div class="card-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 11l9-8 9 8"/><path d="M5 10v10h14V10"/></svg></div>
        <h3>Home jobs</h3>
        <p>Roof replacement, fences, central air installation, and house painting.</p>
      </div>
      <div class="info-card">
        <div class="card-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M5 16l1.5-5h11L19 16"/><path d="M3 16h18v3h-2.5"/><circle cx="7.5" cy="19" r="1.5"/><circle cx="16.5" cy="19" r="1.5"/></svg></div>
        <h3>Car jobs</h3>
        <p>Oil changes, car wraps, and car painting.</p>
      </div>
      <div class="info-card">
        <div class="card-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M2 7h11v9H2z"/><path d="M13 10h5l3 3v3h-8"/><circle cx="6.5" cy="18" r="1.5"/><circle cx="17" cy="18" r="1.5"/></svg></div>
        <h3>Moving</h3>
        <p>Local and long distance moves by home size and distance.</p>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">How We Build a Price</p>
      <h2>A practical review process for prices, inputs and results</h2>
      <p class="section-copy">Our mission is simple: give every American a straight, honest price before they hire someone. A roof, a fence, a move, or a repaint should not start with a guess or a sales call. It should start with a number you can check, a breakdown you can read, and sources you can open.</p>
    </div>
    <div class="process-grid">
      <div class="process-card">
        <h3>Start with a typical USA job</h3>
        <p>We start with a typical USA job for the work you want priced.</p>
      </div>
      <div class="process-card">
        <h3>Break it into parts</h3>
        <p>We break it into material, labor, supplies, and equipment.</p>
      </div>
      <div class="process-card">
        <h3>Show low, typical, and high bands</h3>
        <p>We show a low, typical, and high band for each part. The totals you see are the sum of those parts, so you can check our math line by line.</p>
      </div>
      <div class="process-card">
        <h3>Check against sources</h3>
        <p>Our prices are sample estimated USA ranges built from typical material and labor costs, checked against named public sources such as the US Bureau of Labor Statistics, HUD, Harvard JCHS, Home Depot, and Lowes.</p>
      </div>
    </div>
    <p class="methodology-note">Every calculator page names its own sources in the references section, so you can see where the figures came from. We do not copy prices from other websites and present them as our own. See <a href="{{ '/tools/' | relative_url }}">all cost calculators</a> to check a price.</p>
  </div>
</section>

<section class="section alt">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">Accuracy and Responsibility</p>
      <h2>Clear prices with clear limitations</h2>
      <p class="section-copy">A useful calculator should help you make sense of a price without pretending to replace a written quote.</p>
    </div>
    <div class="standards-grid">
      <div class="standards-card">
        <h3>What you can expect</h3>
        <ul class="standards-list">
          <li>A breakdown you can read, with low, typical, and high bands you can check line by line</li>
          <li>Mobile-friendly interfaces that work on phones, tablets and desktop screens</li>
          <li>Corrections when issues are reported: found a wrong price or a broken calculator? Contact us and we will check it</li>
          <li>Links to related calculators and guides, so you can read the detail behind each number</li>
        </ul>
      </div>
      <div class="standards-card">
        <h3>What prices do not replace</h3>
        <ul class="standards-list">
          <li>A written quote from a local pro</li>
          <li>Your exact size and material</li>
          <li>Local labor rates</li>
          <li>A final hiring decision</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">Privacy and Access</p>
      <h2>Use the tools without creating an account</h2>
      <p class="section-copy">Every price is a sample estimated USA range, not a quote. Your real price depends on your size, your materials, and where you live, so always get 3 quotes from local pros before you hire anyone.</p>
    </div>
    <div class="cards-grid">
      <div class="info-card">
        <div class="card-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M5 20c0-3.5 3-5.5 7-5.5s7 2 7 5.5"/><line x1="4" y1="4" x2="20" y2="20"/></svg></div>
        <h3>No account required</h3>
        <p>No account, no email, no sign-up. Just open a page and get your price.</p>
      </div>
      <div class="info-card">
        <div class="card-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="10" width="14" height="10" rx="2"/><path d="M8 10V7a4 4 0 018 0v3"/></svg></div>
        <h3>Calculator entries stay local</h3>
        <p>All calculations happen in your browser, and nothing you type into a calculator is sent to our servers or stored.</p>
      </div>
      <div class="info-card">
        <div class="card-icon" aria-hidden="true"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 7l9 6 9-6"/></svg></div>
        <h3>Separate support contact</h3>
        <p>You can reach the team through the <a href="{{ '/contact/' | relative_url }}">contact page</a> or by email at <a href="mailto:support&#64;howmuchdoesitcostusa.com">support&#64;howmuchdoesitcostusa.com</a>.</p>
      </div>
    </div>
  </div>
</section>

<section class="section alt">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">Who We Are</p>
      <h2>A small team behind the tools and guides</h2>
      <p class="section-copy">How Much Does It Cost USA is run by a small site team, not a large company. The team builds the calculators, writes the guides, checks the prices against the sources, and reads every message readers send.</p>
    </div>
    <div class="standards-grid">
      <div class="standards-card">
        <h3>How our guides are written</h3>
        <ul class="standards-list">
          <li>Every guide opens with a direct answer</li>
          <li>Every guide shows a price table and links to the matching calculator</li>
          <li>Sources are named on each page</li>
        </ul>
      </div>
      <div class="standards-card">
        <h3>Updates and corrections</h3>
        <ul class="standards-list">
          <li>Prices are checked against named public sources</li>
          <li>Reported errors are checked and corrected</li>
          <li>Corrections via <a href="mailto:support&#64;howmuchdoesitcostusa.com">support&#64;howmuchdoesitcostusa.com</a></li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section class="section section-tight-b">
  <div class="section-wrap">
    <div class="section-head">
      <p class="eyebrow">Our Calculators</p>
      <h2>All calculators, free forever</h2>
      <p class="section-copy">All calculators are free, with no sign-up. Each one shows a low, typical, and high price for a typical USA job, with an itemized breakdown on its own page.</p>
    </div>
    <div class="calc-mini-grid reveal">
      <a class="calc-mini-card" href="{{ '/movers-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/movers-card.webp' | relative_url }}" alt="Two professional movers carrying cardboard boxes in a bright room on moving day" loading="lazy">
        <div class="mini-body">
          <h3>Movers Cost Calculator</h3>
          <p class="mini-price">Typical $1,240</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/roof-replacement-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/roof-card.webp' | relative_url }}" alt="Roofer installing asphalt shingles on a residential roof with a nail gun" loading="lazy">
        <div class="mini-body">
          <h3>Roof Replacement Cost Calculator</h3>
          <p class="mini-price">Typical $9,180</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/fence-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/fence-card.webp' | relative_url }}" alt="Wooden fence and gate beside a stone path in a sunny backyard" loading="lazy">
        <div class="mini-body">
          <h3>Fence Cost Calculator</h3>
          <p class="mini-price">Typical $5,250</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/oil-change-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/oil-change-card.webp' | relative_url }}" alt="Mechanic pouring engine oil into a car engine in a garage" loading="lazy">
        <div class="mini-body">
          <h3>Oil Change Cost Calculator</h3>
          <p class="mini-price">Typical $75</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/central-ac-installation-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/central-ac-card.webp' | relative_url }}" alt="HVAC technician servicing an outdoor air conditioner condenser unit with pressure gauges" loading="lazy">
        <div class="mini-body">
          <h3>Central AC Installation Cost Calculator</h3>
          <p class="mini-price">Typical $6,800</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/car-wrap-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/car-wrap-card.webp' | relative_url }}" alt="Worker applying white vinyl wrap to a car hood with a heat gun in a workshop" loading="lazy">
        <div class="mini-body">
          <h3>Car Wrap Cost Calculator</h3>
          <p class="mini-price">Typical $3,500</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/paint-a-car-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/car-paint-card.webp' | relative_url }}" alt="Technician spray painting a car body with a paint spray gun in a spray booth" loading="lazy">
        <div class="mini-body">
          <h3>Paint a Car Cost Calculator</h3>
          <p class="mini-price">Typical $3,500</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
      <a class="calc-mini-card" href="{{ '/house-painting-cost-calculator/' | relative_url }}">
        <img class="mini-photo" src="{{ '/assets/images/house-painting-card.webp' | relative_url }}" alt="Man painting the exterior wall of a house with a roller on a ladder" loading="lazy">
        <div class="mini-body">
          <h3>House Painting Cost Calculator</h3>
          <p class="mini-price">Typical $4,200</p>
          <span class="pill-btn">Get your price &rarr;</span>
        </div>
      </a>
    </div>
    <div class="see-all-cta">
      <a class="btn btn-orange" href="{{ '/tools/' | relative_url }}">See all cost calculators &rarr;</a>
      <a class="btn btn-white" href="{{ '/blog/' | relative_url }}">Read the cost guides &rarr;</a>
    </div>
  </div>
</section>

<section class="section section-tight-t">
  <div class="section-wrap">
    <div class="contact-card">
      <h3>Contact How Much Does It Cost USA</h3>
      <p>Found a wrong price or a broken calculator? Contact us and we will check it. Include the calculator name, the values you entered, the result shown and the result you expected.</p>
      <p><a class="email-link" href="mailto:support@howmuchdoesitcostusa.com">support@howmuchdoesitcostusa.com</a></p>
    </div>
  </div>
</section>

<section class="cta-wrap">
  <div class="wrap">
    <div class="cta-banner reveal">
      <div class="eyebrow"><span class="e-icon">&#9733;</span> Free forever</div>
      <h2>Get your <span class="accent">price</span> in seconds</h2>
      <p>Free forever, no sign-up, USA prices.</p>
      <div class="btn-row">
        <a class="btn btn-orange" href="{{ '/tools/' | relative_url }}">Get a Price &rarr;</a>
        <a class="btn btn-white" href="{{ '/blog/' | relative_url }}">Read the Guides &rarr;</a>
      </div>
    </div>
  </div>
</section>

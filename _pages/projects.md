---
layout: default
title: Projects
description: Third-party funded research projects at the LION Lab.
permalink: /projects/
---

{% include page-styles.html %}

<style>
  .project-entry {
    padding: 2.5rem 0 3rem;
    border-bottom: 1px solid var(--lion-border);
  }

  .project-entry:first-of-type { border-top: 1px solid var(--lion-border); }

  /* Figure and its details on the left, title and prose on the right. 40% is
     the narrowest the column can be before the figure's own labels stop being
     readable at a typical desktop width. */
  .project-split {
    display: grid;
    grid-template-columns: 40% 1fr;
    gap: 2.5rem;
    align-items: start;
  }

  .project-figure img {
    width: 100%;
    height: auto;
    display: block;
  }

  /* Details as hairline rows rather than a filled panel. */
  .project-rows { margin: 1.8rem 0 0; }

  .project-row {
    display: grid;
    grid-template-columns: 6.5rem 1fr;
    gap: 1rem;
    padding: 0.6rem 0;
    border-top: 1px solid var(--lion-border);
  }

  .project-row:last-child { border-bottom: 1px solid var(--lion-border); }

  .project-row dt {
    font-family: var(--lion-caps-font, 'Amasis MT Pro', Georgia, serif);
    font-size: 0.66rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--lion-faint);
    padding-top: 0.4em;
  }

  .project-row dd {
    font-family: 'Lora', Georgia, serif;
    font-size: 0.88rem;
    color: var(--lion-body);
    line-height: 1.6;
    margin: 0;
  }

  .project-funder {
    font-family: var(--lion-caps-font, 'Amasis MT Pro', Georgia, serif);
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--lion-dark);
    margin: 0 0 0.6rem;
  }

  .project-name {
    font-family: var(--lion-heading-font);
    font-size: 1.5rem;
    font-weight: 400;
    color: var(--lion-ink);
    line-height: 1.25;
    margin: 0 0 1.2rem;
  }

  .project-body {
    font-family: 'Lora', Georgia, serif;
    font-size: 0.95rem;
    color: var(--lion-body);
    line-height: 1.8;
  }

  .project-body p { margin: 0 0 1.1rem; }
  .project-body p:last-child { margin-bottom: 0; }

  .project-body a,
  .project-row dd a {
    color: var(--lion-dark);
    text-decoration: none;
    border-bottom: 1px solid var(--lion-dark);
    transition: opacity 0.2s;
  }

  .project-body a:hover,
  .project-row dd a:hover { opacity: 0.7; }

  @media (max-width: 760px) {
    .project-split { grid-template-columns: 1fr; gap: 1.75rem; }
    /* The figure follows the text on a narrow screen: the title should still be
       the first thing read. */
    .project-split .project-aside { order: 2; }
    .project-row { grid-template-columns: 1fr; gap: 0.15rem; }
  }
</style>

<div class="lion-page">

  <div class="lion-page-header">
    <h1>Projects</h1>
    <div class="lion-page-rule"></div>
  </div>

  <div class="project-entry">
    <div class="project-split">

      <div class="project-aside">
        <div class="lion-photo-frame project-figure">
          <img src="{{ '/assets/img/projects/ai4pf.png' | relative_url }}"
               alt="Schematic of the project: candidate binders are passed through a fine-tuned classifier, which rules out the immunogenic regions of the design space and keeps the non-immunogenic designs for experimental validation">
        </div>
        <dl class="project-rows">
          <div class="project-row">
            <dt>Funder</dt>
            <dd>
              <a href="https://www.dfg.de/en" target="_blank" rel="noopener">German Research Foundation</a>
              (DFG), Priority Programme
              <a href="https://www.dfg.de/en/news/news-topics/announcements-proposals/2025/ifr-25-82" target="_blank" rel="noopener">AI4PF (SPP 2546)</a>
            </dd>
          </div>
          <div class="project-row">
            <dt>Duration</dt>
            <dd>Three years, from January 2027</dd>
          </div>
          <div class="project-row">
            <dt>With</dt>
            <dd>
              <a href="https://www.schoederlab.org/" target="_blank" rel="noopener">Schoeder Lab</a>,
              Institute for Drug Discovery
            </dd>
          </div>
          <div class="project-row">
            <dt>Team</dt>
            <dd>TBD</dd>
          </div>
        </dl>
      </div>

      <div>
        <p class="project-funder">German Research Foundation · SPP 2546</p>
        <h2 class="project-name">
          Overcoming immunogenic signals in de novo proteins using interpretable and
          steerable protein language models
        </h2>
        <div class="project-body">
          <p>
            De novo proteins with sequence identities &lt;30% to natural proteins are a
            new avenue to protein therapeutics. However, their immunogenicity and
            toxicity profiles have not been systematically analysed and are of concern
            for clinical development.
          </p>
          <p>
            We propose an interdisciplinary project combining computational protein
            design and natural language processing (NLP) to manage protein
            immunogenicity. By optimising protein language models (pLMs) for
            immunogenicity detection and profiling de novo proteins in vitro, we aim to
            enable pLM-assisted de novo protein generation with precise immunogenicity
            control for therapeutics.
          </p>
        </div>
      </div>

    </div>
  </div>

  <!-- Add further projects above in the same format. -->

</div>

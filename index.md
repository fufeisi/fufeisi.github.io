---
layout: default
home: true
---

<main class="home-page">
  <section class="home-profile" aria-label="Profile">
    <img class="home-portrait" src="/Feisi_Fu.JPG" alt="Portrait of Feisi Fu" width="256" height="256">
    <div class="home-intro">
      <h1>Feisi Fu</h1>
      <p class="home-role">Machine Learning Engineer<br><span>TikTok E-commerce Search</span></p>
    </div>

    <aside class="home-interests" aria-labelledby="interests-title">
      <h2 id="interests-title">Beyond Work</h2>
      <ul>
        <li>
          <span class="home-hobby-icon home-hobby-ski" aria-hidden="true"><svg><use xlink:href="/assets/fontawesome/icons.svg#skiing"></use></svg></span>
          <span>Skiing</span>
        </li>
        <li>
          <span class="home-hobby-icon home-hobby-sail" aria-hidden="true"><svg><use xlink:href="/assets/fontawesome/icons.svg#ship"></use></svg></span>
          <span>Sailing</span>
        </li>
        <li>
          <span class="home-hobby-icon home-hobby-poker" aria-hidden="true"><svg><use xlink:href="/assets/fontawesome/icons.svg#clone"></use></svg></span>
          <span>Texas Hold'em Poker</span>
        </li>
      </ul>
    </aside>

  </section>

  <section class="home-experience" aria-labelledby="current-work-title">
    <p class="home-work-label">Current Work</p>
    <h2 id="current-work-title">E-commerce Search</h2>
    <div class="home-work-grid">
      <section class="home-work-item">
        <h3><a href="{{ '/resources/search-retrieval/' | relative_url }}">Retrieval Models <span aria-hidden="true">&rarr;</span></a></h3>
        <p>Built a high-throughput retrieval system handling 1K+ QPS for e-commerce search, retrieving relevant products, videos, and LIVE shopping streams for personalized queries and feeding candidates into downstream ranking models.</p>
      </section>
      <section class="home-work-item">
        <h3><a href="{{ '/resources/search-relevance/' | relative_url }}">Relevance Models <span aria-hidden="true">&rarr;</span></a></h3>
        <p>Developed SLM-based relevance models for e-commerce search ranking to predict product relevance through deep semantic understanding of query-item similarity, surfacing products that better match user search intent.</p>
      </section>
    </div>
  </section>

</main>

class HomeMatchHomepage extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: "open" });

    this._state = {
      language: "nl",
      heroImageUrl: "",
      neighborhoodImages: {
        berchem: "",
        deurne: "",
        linkeroever: ""
      },
      propertyImages: {
        berchem: "",
        deurne: "",
        linkeroever: ""
      },
      routes: {}
    };

    this._activeResult = 0;
    this._touchStartX = 0;
    this._touchStartY = 0;
    this._touchCurrentX = 0;
    this._touchCurrentY = 0;
    this._isTouchingResults = false;
  }

  static get observedAttributes() {
    return ["state"];
  }

  connectedCallback() {
    this._onLanguageChange = (event) => {
      const language =
        event && event.detail
          ? event.detail.language
          : null;

      if (
        !["nl", "en", "fr"].includes(language) ||
        language === this._state.language
      ) {
        return;
      }

      this._state.language = language;
      this.render();
    };

    window.addEventListener(
      "homematchLanguageChange",
      this._onLanguageChange
    );

    if (!this._hasRendered) {
      this.render();
    }
  }

  disconnectedCallback() {
    if (this._onLanguageChange) {
      window.removeEventListener(
        "homematchLanguageChange",
        this._onLanguageChange
      );
    }
  }

  attributeChangedCallback(name, oldValue, newValue) {
    if (name !== "state" || oldValue === newValue || !newValue) {
      return;
    }

    try {
      const nextState = JSON.parse(newValue);
      const mergedState = {
        ...this._state,
        ...nextState,
        neighborhoodImages: {
          ...this._state.neighborhoodImages,
          ...(nextState.neighborhoodImages || {})
        },
        propertyImages: {
          ...this._state.propertyImages,
          ...(nextState.propertyImages || {})
        },
        routes: {
          ...this._state.routes,
          ...(nextState.routes || {})
        }
      };

      const shouldRender =
        !this._hasRendered ||
        JSON.stringify(mergedState) !== JSON.stringify(this._state);

      this._state = mergedState;

      if (shouldRender) {
        this.render();
      }
    } catch (error) {
      console.error("hm-homepage: invalid state", error);
    }
  }

  _translations() {
    return {
      nl: {
        region: "Actief in Antwerpen",
        titleOne: "De buurt die",
        titleTwo: "bij jouw leven past.",
        heroCopy: "Ontdek in 3 minuten welke buurten het beste aansluiten bij jouw levensstijl, budget en dagelijkse verplaatsingen.",
        heroCta: "Ontdek jouw woonmatch",
        free: "Gratis",
        minutes: "3 minuten",
        save: "Resultaten opslaan",
        bestMatch: "Jouw beste match",
        howTitle: "Zo werkt Nestellen",
        steps: [
          "Beantwoord enkele vragen",
          "Ontdek jouw best passende buurten",
          "Ontdek hoe goed een woning die je online vindt bij jou past",
          "Maak met vertrouwen de juiste keuze"
        ],
        resultsTitle: "Jouw mogelijke resultaten",
        resultsSubtitle: "Voorbeeld na de quiz",
        match: "match",
        propertyMatch: "woningmatch",
        bedrooms: "slaapkamers",
        garden: "Tuin",
        terrace: "Terras",
        propertyTypes: ["Halfopen woning", "Appartement", "Rijwoning"],
        tags: [
          ["Rust", "Groen", "Bereikbaarheid"],
          ["Gezinsvriendelijk", "Bereikbaar", "Betaalbaar"],
          ["Ruimte", "Groen", "Rust"]
        ],
        bullets: [
          ["Sterke buurtmatch", "Binnen het gekozen budget", "Goede bereikbaarheid"],
          ["Interessant prijsniveau", "Goede verbindingen", "Alle nodige voorzieningen dichtbij"],
          ["Veel groen en open ruimte", "Rustige omgeving", "Makkelijke verbinding naar centrum"]
        ],
        ctaTitle: "Ontdek welke buurten en woningen bij jou passen.",
        ctaCopy: "Start de quiz en krijg jouw persoonlijke woonmatch in slechts 3 minuten.",
        ctaButton: "Start mijn woonmatch"
      },
      en: {
        region: "Active in Antwerp",
        titleOne: "The neighborhood",
        titleTwo: "that fits your life.",
        heroCopy: "Discover in 3 minutes which neighborhoods best match your lifestyle, budget, and daily travel.",
        heroCta: "Discover your home match",
        free: "Free",
        minutes: "3 minutes",
        save: "Save results",
        bestMatch: "Your best match",
        howTitle: "How Nestellen works",
        steps: [
          "Answer a few questions",
          "Discover your best-matching neighborhoods",
          "See how well an online property fits you",
          "Make the right choice with confidence"
        ],
        resultsTitle: "Your possible results",
        resultsSubtitle: "Example after the quiz",
        match: "match",
        propertyMatch: "property match",
        bedrooms: "bedrooms",
        garden: "Garden",
        terrace: "Terrace",
        propertyTypes: ["Semi-detached house", "Apartment", "Terraced house"],
        tags: [
          ["Quiet", "Green", "Accessible"],
          ["Family-friendly", "Accessible", "Affordable"],
          ["Space", "Green", "Quiet"]
        ],
        bullets: [
          ["Strong neighborhood match", "Within your selected budget", "Good accessibility"],
          ["Attractive price level", "Good connections", "All daily amenities nearby"],
          ["Plenty of green and open space", "Quiet surroundings", "Easy connection to the city center"]
        ],
        ctaTitle: "Discover which neighborhoods and homes fit you.",
        ctaCopy: "Start the quiz and get your personal home match in just 3 minutes.",
        ctaButton: "Start my home match"
      },
      fr: {
        region: "Actif à Anvers",
        titleOne: "Le quartier",
        titleTwo: "qui correspond à votre vie.",
        heroCopy: "Découvrez en 3 minutes quels quartiers correspondent le mieux à votre style de vie, votre budget et vos déplacements quotidiens.",
        heroCta: "Découvrir mon match logement",
        free: "Gratuit",
        minutes: "3 minutes",
        save: "Enregistrer les résultats",
        bestMatch: "Votre meilleur match",
        howTitle: "Comment fonctionne Nestellen",
        steps: [
          "Répondez à quelques questions",
          "Découvrez les quartiers qui vous correspondent le mieux",
          "Voyez si un logement trouvé en ligne vous convient",
          "Faites le bon choix en toute confiance"
        ],
        resultsTitle: "Vos résultats possibles",
        resultsSubtitle: "Exemple après le quiz",
        match: "match",
        propertyMatch: "match logement",
        bedrooms: "chambres",
        garden: "Jardin",
        terrace: "Terrasse",
        propertyTypes: ["Maison jumelée", "Appartement", "Maison mitoyenne"],
        tags: [
          ["Calme", "Verdure", "Accessibilité"],
          ["Familial", "Accessible", "Abordable"],
          ["Espace", "Verdure", "Calme"]
        ],
        bullets: [
          ["Excellent match de quartier", "Dans votre budget", "Bonne accessibilité"],
          ["Niveau de prix intéressant", "Bonnes connexions", "Toutes les commodités à proximité"],
          ["Beaucoup de verdure et d’espace", "Environnement calme", "Connexion facile avec le centre-ville"]
        ],
        ctaTitle: "Découvrez les quartiers et logements qui vous correspondent.",
        ctaCopy: "Commencez le quiz et obtenez votre match logement personnalisé en seulement 3 minutes.",
        ctaButton: "Commencer mon match logement"
      }
    };
  }

  _t() {
    const translations = this._translations();
    return translations[this._state.language] || translations.nl;
  }

  _emit(action, payload = {}) {
    this.dispatchEvent(
      new CustomEvent("homepageAction", {
        detail: { action, ...payload },
        bubbles: true,
        composed: true
      })
    );
  }

  _imageStyle(url) {
    return url
      ? `style="background-image:url('${String(url).replace(/'/g, "%27")}')"`
      : "";
  }

  render() {
    this._hasRendered = true;
    const t = this._t();
    const cards = [
      {
        name: "Berchem",
        match: 93,
        type: t.propertyTypes[0],
        price: "€485.000",
        details: `3 ${t.bedrooms} · ${t.garden} · EPC B`,
        propertyMatch: 91,
        tags: t.tags[0],
        bullets: t.bullets[0],
        neighborhoodImage: this._state.neighborhoodImages.berchem,
        propertyImage: this._state.propertyImages.berchem
      },
      {
        name: "Deurne-Zuid",
        match: 89,
        type: t.propertyTypes[1],
        price: "€349.000",
        details: `2 ${t.bedrooms} · ${t.terrace} · EPC C`,
        propertyMatch: 87,
        tags: t.tags[1],
        bullets: t.bullets[1],
        neighborhoodImage: this._state.neighborhoodImages.deurne,
        propertyImage: this._state.propertyImages.deurne
      },
      {
        name: "Linkeroever",
        match: 86,
        type: t.propertyTypes[2],
        price: "€419.000",
        details: `3 ${t.bedrooms} · ${t.garden} · EPC B`,
        propertyMatch: 84,
        tags: t.tags[2],
        bullets: t.bullets[2],
        neighborhoodImage: this._state.neighborhoodImages.linkeroever,
        propertyImage: this._state.propertyImages.linkeroever
      }
    ];

    this.shadowRoot.innerHTML = `
      <style>
        :host {
          display: block;
          width: 100%;
          font-family: Inter, Arial, Helvetica, sans-serif;
          color: #111513;
          --green: #14562f;
          --cream: #fbfaf6;
        }

        * { box-sizing: border-box; }
        button { font: inherit; }

        h1, h2, h3 {
          font-family: Georgia, "Times New Roman", serif;
          color: #123f29;
          margin: 0;
        }

        .hero {
          position: relative;
          min-height: 462px;
          overflow: hidden;
          background: #fff;
        }

        .hero-image {
          position: absolute;
          inset: 0 0 0 38%;
          background-color: #e7edf0;
          background-size: cover;
          background-position: center;
        }

        .hero::after {
          content: "";
          position: absolute;
          inset: 0;
          background: linear-gradient(90deg, #fff 0%, rgba(255,255,255,.98) 34%, rgba(255,255,255,.62) 50%, rgba(255,255,255,0) 67%);
        }

        .hero-content {
          position: relative;
          z-index: 2;
          width: min(640px, 58%);
          padding: 45px 0 36px 50px;
        }

        .region-pill {
          width: max-content;
          display: inline-flex;
          align-items: center;
          gap: 8px;
          padding: 7px 12px;
          border-radius: 999px;
          background: #f4f3ed;
          font-size: 13px;
        }

        .region-dot {
          width: 9px;
          height: 9px;
          border-radius: 50%;
          background: #86a84f;
        }

        h1 {
          margin-top: 23px;
          font-size: clamp(50px, 5vw, 66px);
          line-height: 0.99;
          letter-spacing: -2.2px;
        }

        .highlight {
          position: relative;
          z-index: 1;
        }

        .highlight::after {
          content: "";
          position: absolute;
          z-index: -1;
          left: -3px;
          right: -3px;
          bottom: 4px;
          height: 12px;
          background: #dfecc0;
          border-radius: 50%;
        }

        .hero-copy {
          max-width: 500px;
          margin: 27px 0 0;
          font-size: 17px;
          line-height: 1.55;
        }

        .primary-button,
        .cta-button {
          border: 0;
          border-radius: 7px;
          background: linear-gradient(180deg, #176337 0%, #12522e 100%);
          color: #fff;
          font-weight: 600;
          cursor: pointer;
        }

        .primary-button {
          min-height: 52px;
          margin-top: 25px;
          padding: 0 29px;
          font-size: 16px;
        }

        .benefits {
          display: flex;
          gap: 28px;
          margin-top: 25px;
          font-size: 13px;
        }

        .hero-match-card {
          position: absolute;
          z-index: 3;
          top: 146px;
          right: 16%;
          width: 315px;
          padding: 22px 20px 16px;
          border-radius: 10px;
          background: rgba(255,255,255,.96);
          box-shadow: 0 8px 24px rgba(29,46,35,.16);
        }

        .match-row {
          display: grid;
          grid-template-columns: 1fr auto;
          align-items: end;
        }

        .match-name {
          font-family: Georgia, "Times New Roman", serif;
          font-size: 19px;
          font-weight: 700;
        }

        .match-label {
          margin-top: 4px;
          font-size: 12px;
          color: #4a4e49;
        }

        .match-score {
          font-family: Georgia, "Times New Roman", serif;
          font-size: 33px;
          font-weight: 700;
          color: var(--green);
        }

        .progress {
          height: 8px;
          margin-top: 14px;
          border-radius: 999px;
          background: #e7eadf;
          overflow: hidden;
        }

        .progress span {
          display: block;
          width: 93%;
          height: 100%;
          background: var(--green);
        }

        .section {
          padding: 34px 46px 0;
        }

        .section-title {
          text-align: center;
          font-size: 29px;
        }

        .section-subtitle {
          margin-top: 6px;
          text-align: center;
          font-size: 13px;
        }

        .steps {
          max-width: 1010px;
          margin: 28px auto 0;
          display: grid;
          grid-template-columns: repeat(4, 1fr);
          gap: 30px;
        }

        .step {
          text-align: center;
        }

        .step-number {
          width: 66px;
          height: 66px;
          margin: 0 auto 12px;
          border-radius: 50%;
          display: grid;
          place-items: center;
          background: #f1f1e7;
          color: var(--green);
          font-family: Georgia, "Times New Roman", serif;
          font-size: 28px;
          font-weight: 700;
        }

        .step-copy {
          font-size: 13px;
          line-height: 1.55;
        }

        .results {
          padding-bottom: 30px;
        }

        .results-grid {
          max-width: 1170px;
          margin: 18px auto 0;
          display: grid;
          grid-template-columns: repeat(3, minmax(0, 1fr));
          gap: 16px;
          touch-action: pan-y;
        }

        .result-card {
          overflow: hidden;
          border: 1px solid #ece7dd;
          border-radius: 12px;
          background: #fff;
          box-shadow: 0 3px 13px rgba(44,53,46,.08);
        }

        .result-image {
          position: relative;
          height: 151px;
          background: #dde3d7 center / cover;
        }

        .match-pill {
          position: absolute;
          top: 13px;
          right: 13px;
          padding: 8px 11px;
          border-radius: 8px;
          background: #fff;
          color: #183f27;
          font-size: 12px;
          font-weight: 700;
        }

        .result-body {
          padding: 15px;
        }

        .result-name {
          font-size: 20px;
        }

        .tags {
          margin-top: 6px;
          font-size: 11px;
        }

        .property-box {
          margin-top: 15px;
          padding: 10px;
          border-radius: 9px;
          display: grid;
          grid-template-columns: 104px 1fr;
          gap: 13px;
          background: #faf8f3;
        }

        .property-image {
          min-height: 99px;
          border-radius: 7px;
          background: #e1e4dd center / cover;
        }

        .property-type { font-size: 14px; font-weight: 600; }
        .property-price { margin-top: 4px; font-size: 15px; font-weight: 700; }
        .property-details { margin-top: 6px; font-size: 10px; line-height: 1.45; }

        .property-match {
          width: max-content;
          margin-top: 8px;
          padding: 5px 9px;
          border-radius: 7px;
          background: #e7efd9;
          color: #21422a;
          font-size: 11px;
          font-weight: 700;
        }

        .bullets {
          display: grid;
          gap: 8px;
          margin-top: 14px;
          font-size: 11px;
        }

        .bullet::before {
          content: "✓";
          display: inline-grid;
          place-items: center;
          width: 14px;
          height: 14px;
          margin-right: 8px;
          border-radius: 50%;
          background: #2d6a34;
          color: #fff;
          font-size: 9px;
        }

        .dots { display: none; }

        .cta-panel {
          max-width: 1170px;
          margin: 23px auto 16px;
          min-height: 86px;
          border-radius: 11px;
          display: grid;
          grid-template-columns: 1fr auto;
          align-items: center;
          gap: 20px;
          padding: 20px 34px;
          background: #f7f3e9;
        }

        .cta-title {
          font-family: Georgia, "Times New Roman", serif;
          color: #193d28;
          font-size: 20px;
          font-weight: 700;
        }

        .cta-copy {
          margin-top: 4px;
          font-size: 13px;
        }

        .cta-button {
          min-height: 46px;
          padding: 0 28px;
          font-size: 14px;
        }

        @media (max-width: 820px) {
          .hero {
            min-height: 630px;
          }

          .hero-image {
            inset: 0;
            background-position: 64% center;
          }

          .hero::after {
            background: linear-gradient(90deg, rgba(255,255,255,.98), rgba(255,255,255,.88) 54%, rgba(255,255,255,.15));
          }

          .hero-content {
            width: 100%;
            padding: 22px 29px;
          }

          h1 {
            max-width: 570px;
            font-size: 47px;
          }

          .hero-copy {
            max-width: 480px;
            font-size: 16px;
          }

          .hero-match-card {
            top: auto;
            left: 29px;
            right: auto;
            bottom: 34px;
            width: 405px;
            max-width: calc(100% - 58px);
          }

          .section {
            padding-left: 24px;
            padding-right: 24px;
          }

          .steps {
            gap: 14px;
          }

          .step-copy {
            font-size: 12px;
          }

          .results-grid {
            display: block;
          }

          .result-card {
            display: none;
          }

          .result-card.active {
            display: grid;
            grid-template-columns: 44% 56%;
          }

          .result-image {
            height: auto;
            min-height: 220px;
          }

          .bullets {
            display: none;
          }

          .dots {
            display: flex;
            justify-content: center;
            gap: 8px;
            margin-top: 13px;
          }

          .dot {
            width: 10px;
            height: 10px;
            border: 0;
            border-radius: 50%;
            background: #e0e2d8;
          }

          .dot.active {
            width: 18px;
            border-radius: 999px;
            background: var(--green);
          }
        }

        @media (max-width: 600px) {
          .hero-content {
            padding-left: 24px;
            padding-right: 24px;
          }

          h1 {
            max-width: 340px;
            font-size: 43px;
          }

          .hero-copy {
            font-size: 15px;
          }

          .benefits {
            gap: 14px;
            font-size: 11px;
          }

          .steps {
            grid-template-columns: repeat(2, 1fr);
          }

          .result-card.active {
            display: block;
          }

          .cta-panel {
            grid-template-columns: 1fr;
            margin-left: 18px;
            margin-right: 18px;
          }
        }
      </style>

      <main>
        <section class="hero">
          <div class="hero-image" ${this._imageStyle(this._state.heroImageUrl)}></div>

          <div class="hero-content">
            <div class="region-pill">
              <span class="region-dot"></span>
              <span>${t.region}</span>
            </div>

            <h1>
              ${t.titleOne}<br />
              <span class="highlight">${t.titleTwo}</span>
            </h1>

            <p class="hero-copy">${t.heroCopy}</p>

            <button class="primary-button" type="button" data-action="start">${t.heroCta}</button>

            <div class="benefits">
              <span>✓ ${t.free}</span>
              <span>◷ ${t.minutes}</span>
              <span>▣ ${t.save}</span>
            </div>
          </div>

          <div class="hero-match-card">
            <div class="match-row">
              <div>
                <div class="match-name">Berchem</div>
                <div class="match-label">${t.bestMatch}</div>
              </div>
              <div class="match-score">93%</div>
            </div>
            <div class="progress"><span></span></div>
          </div>
        </section>

        <section class="section">
          <h2 class="section-title">${t.howTitle}</h2>

          <div class="steps">
            ${t.steps.map((step, index) => `
              <div class="step">
                <div class="step-number">${index + 1}</div>
                <div class="step-copy">${step}</div>
              </div>
            `).join("")}
          </div>
        </section>

        <section class="section results">
          <h2 class="section-title">${t.resultsTitle}</h2>
          <div class="section-subtitle">${t.resultsSubtitle}</div>

          <div class="results-grid">
            ${cards.map((card, index) => `
              <article class="result-card ${index === this._activeResult ? "active" : ""}">
                <div class="result-image" ${this._imageStyle(card.neighborhoodImage)}>
                  <div class="match-pill">${card.match}% ${t.match}</div>
                </div>

                <div class="result-body">
                  <h3 class="result-name">${card.name}</h3>
                  <div class="tags">${card.tags.join(" · ")}</div>

                  <div class="property-box">
                    <div class="property-image" ${this._imageStyle(card.propertyImage)}></div>
                    <div>
                      <div class="property-type">${card.type}</div>
                      <div class="property-price">${card.price}</div>
                      <div class="property-details">${card.details}</div>
                      <div class="property-match">${card.propertyMatch}% ${t.propertyMatch}</div>
                    </div>
                  </div>

                  <div class="bullets">
                    ${card.bullets.map((bullet) => `<div class="bullet">${bullet}</div>`).join("")}
                  </div>
                </div>
              </article>
            `).join("")}
          </div>

          <div class="dots">
            ${cards.map((card, index) => `
              <button
                class="dot ${index === this._activeResult ? "active" : ""}"
                type="button"
                data-index="${index}"
                aria-label="${card.name}"
              ></button>
            `).join("")}
          </div>

          <div class="cta-panel">
            <div>
              <div class="cta-title">${t.ctaTitle}</div>
              <div class="cta-copy">${t.ctaCopy}</div>
            </div>

            <button class="cta-button" type="button" data-action="start">
              ${t.ctaButton} →
            </button>
          </div>
        </section>
      </main>
    `;

    this._bindEvents();
  }

  _bindEvents() {
    this.shadowRoot.querySelectorAll('[data-action="start"]').forEach((button) => {
      button.addEventListener("click", () => {
        this._emit("start", { routeKey: "start" });
      });
    });

    this.shadowRoot.querySelectorAll("[data-index]").forEach((button) => {
      button.addEventListener("click", () => {
        this._activeResult = Number(button.getAttribute("data-index"));
        this.render();
      });
    });

    const grid = this.shadowRoot.querySelector(".results-grid");

    if (!grid) {
      return;
    }

    grid.addEventListener("touchstart", (event) => {
      if (!event.touches || event.touches.length !== 1) {
        return;
      }

      const touch = event.touches[0];
      this._touchStartX = touch.clientX;
      this._touchStartY = touch.clientY;
      this._touchCurrentX = touch.clientX;
      this._touchCurrentY = touch.clientY;
      this._isTouchingResults = true;
    }, { passive: true });

    grid.addEventListener("touchmove", (event) => {
      if (!this._isTouchingResults || !event.touches || event.touches.length !== 1) {
        return;
      }

      this._touchCurrentX = event.touches[0].clientX;
      this._touchCurrentY = event.touches[0].clientY;
    }, { passive: true });

    grid.addEventListener("touchend", () => {
      if (!this._isTouchingResults) {
        return;
      }

      const deltaX = this._touchCurrentX - this._touchStartX;
      const deltaY = this._touchCurrentY - this._touchStartY;

      if (Math.abs(deltaX) >= 45 && Math.abs(deltaX) > Math.abs(deltaY)) {
        this._activeResult =
          deltaX < 0
            ? (this._activeResult + 1) % 3
            : (this._activeResult + 2) % 3;

        this.render();
      }

      this._isTouchingResults = false;
    }, { passive: true });
  }
}

if (!customElements.get("hm-homepage")) {
  customElements.define("hm-homepage", HomeMatchHomepage);
}

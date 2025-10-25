# Mapungubwe-Virtual-Tour
Mapungubwe Cultural Landscape Virtual tour and incons     
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Mapungubwe Virtual Kingdom — Virtual Tour</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --bg-color: #0b0b0b;
      --accent: #1e90ff;
      --muted: #f5f5f5;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: var(--bg-color);
      color: var(--muted);
      overflow-x: hidden;
    }
    header {
      padding: 12px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: linear-gradient(90deg, rgba(0,0,0,0.9), rgba(10,10,10,0.6));
      border-bottom: 2px solid #111;
    }
    header h1 { margin: 0; font-size: 22px; }
    .controls { display: flex; gap: 8px; align-items: center; }
    .controls button, .controls .cta {
      background: transparent;
      border: 1px solid var(--muted);
      color: var(--muted);
      padding: 8px 12px;
      cursor: pointer;
      border-radius: 6px;
      transition: all 0.2s;
    }
    .controls .cta {
      background: var(--accent);
      color: #fff;
      text-decoration: none;
    }
    .controls button:hover, .controls .cta:hover {
      background: var(--accent);
      color: #fff;
    }

    main {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      padding: 16px;
    }
    #viewer {
      position: relative;
      flex: 1;
      min-height: 600px;
      border-radius: 8px;
      overflow: hidden;
      background: #000;
      box-shadow: 0 6px 18px rgba(0,0,0,0.6);
    }
    #viewer img#bgImage {
      width: 100%;
      height: 100%;
      object-fit: cover;
      filter: brightness(0.6);
      display: block;
    }

    .icon {
      position: absolute;
      transform: translate(-50%, -50%);
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.15);
      padding: 8px;
      border-radius: 10px;
      color: #fff;
      width: 120px;
      text-align: center;
      cursor: pointer;
      transition: all 0.3s;
    }
    .icon:hover { transform: translate(-50%, -50%) scale(1.08); background: rgba(255,255,255,0.15); }
    .icon img { width: 100%; height: 70px; object-fit: cover; border-radius: 6px; }
    .icon span { display: block; margin-top: 6px; font-size: 14px; }

    #modal {
      position: fixed;
      inset: 0;
      display: none;
      justify-content: center;
      align-items: center;
      background: rgba(0,0,0,0.6);
      z-index: 50;
    }
    #modal[aria-hidden="false"] { display: flex; }
    #modalContent {
      background: #fff;
      color: #000;
      width: 80%;
      max-width: 900px;
      padding: 20px;
      border-radius: 10px;
      position: relative;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
      animation: fadeIn 0.3s ease;
    }
    @keyframes fadeIn { from {opacity: 0; transform: scale(0.9);} to {opacity: 1; transform: scale(1);} }
    #closeModal {
      position: absolute; right: 12px; top: 8px;
      border: none; background: transparent; font-size: 28px; cursor: pointer;
    }
    #modalMedia img { max-width: 100%; height: auto; border-radius: 6px; }
    #modalText { margin-top: 12px; line-height: 1.6; }

    #sidebar {
      width: 320px;
      background: linear-gradient(180deg, rgba(255,255,255,0.05), rgba(255,255,255,0.02));
      padding: 12px;
      border-radius: 8px;
      height: calc(100vh - 110px);
      overflow: auto;
    }
    #sidebar h3 { margin-top: 0; }
    #stopList li { margin: 8px 0; cursor: pointer; }
    #stopList li:hover { color: var(--accent); }

    footer {
      padding: 12px 20px;
      text-align: center;
      font-size: 13px;
      color: #bbb;
      border-top: 1px solid rgba(255,255,255,0.1);
      margin-top: 10px;
    }
    @media (max-width: 900px) {
      main { flex-direction: column; }
      #sidebar { width: 100%; height: auto; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Mapungubwe Virtual Kingdom — Virtual Tour</h1>
    <div class="controls">
      <button id="guidedBtn">Guided Tour</button>
      <button id="freeBtn">Free Explore</button>
      <a id="startBtn" class="cta">Start Tour</a>
    </div>
  </header>

  <main>
    <section id="viewer" aria-label="Virtual tour viewer">
      <img id="bgImage" src="https://pin.it/7IEUvruC8" alt="Mapungubwe landscape" />
      <button class="icon" id="iconRoyal" style="left:40%; top:35%">
        <img src="https://pin.it/21vduK04E" alt="Royal Hill" />
        <span>Royal Hill</span>
      </button>
      <button class="icon" id="iconVillage" style="left:62%; top:55%">
        <img src="https://pin.it/17ag6yXGz" alt="Village Life" />
        <span>Village Life</span>
      </button>
      <button class="icon" id="iconArtifact" style="left:28%; top:62%">
        <img src="https://pin.it/7uTNUxQSV" alt="Artifacts" />
        <span>Artifacts</span>
      </button>
      <button class="icon" id="iconTrade" style="left:15%; top:30%">
        <img src="https://pin.it/5zlWRqU1D" alt="Trade Network" />
        <span>Trade Network</span>
      </button>
      <button class="icon" id="iconCulture" style="left:78%; top:28%">
        <img src="" alt="Cultural Practices" />
        <span>Cultural Practices</span>
      </button>
    </section>

    <div id="modal" role="dialog" aria-hidden="true">
      <button id="closeModal">×</button>
      <div id="modalContent">
        <h2 id="modalTitle"></h2>
        <div id="modalMedia"></div>
        <div id="modalText"></div>
        <div id="modalActions" style="margin-top:10px;">
          <button id="prevBtn">Prev</button>
          <button id="nextBtn">Next</button>
        </div>
      </div>
    </div>

    <aside id="sidebar">
      <h3>Tour Outline</h3>
      <ol id="stopList">
        <li data-id="iconRoyal">Royal Hill</li>
        <li data-id="iconVillage">Village Life</li>
        <li data-id="iconArtifact">Artifacts</li>
        <li data-id="iconTrade">Trade Network</li>
        <li data-id="iconCulture">Cultural Practices</li>
      </ol>
      <div class="contact">
        <h4>Contact</h4>
        <p>Instagram: <a href="#">@MapungubweVirtual</a></p>
        <p>LinkedIn: <a href="#">Mapungubwe Heritage Project</a></p>
        <p>Location: University of Johannesburg</p>
      </div>
    </aside>
  </main>

  <footer>
    <p>Conceptual prototype for academic presentation — developed for UJ Virtual Lab collaboration.</p>
  </footer>

  <script>
    const modal = document.getElementById('modal');
    const modalTitle = document.getElementById('modalTitle');
    const modalMedia = document.getElementById('modalMedia');
    const modalText = document.getElementById('modalText');
    const closeModal = document.getElementById('closeModal');

    const stops = [
      {
        id: 'iconRoyal',
        title: 'Royal Hill — Political & Ceremonial Centre',
        img: 'https://pin.it/21vduK04E',
        text: `Royal Hill was the political and ceremonial heart of the Mapungubwe Kingdom. Here, leaders conducted governance and ritual ceremonies. This stop highlights the Golden Rhino, royal burials, and elite dwellings.`
      },
      {
        id: 'iconVillage',
        title: 'Village Life — Daily & Craft Practices',
        img: 'https://pin.it/17ag6yXGz',
        text: `Explore the homes and workshops of Mapungubwe’s villagers. Discover pottery-making, beadwork, and the economic and social lives of artisans and traders.`
      },
      {
        id: 'iconArtifact',
        title: 'Artifacts — Material Culture & Craftsmanship',
        img: 'https://pin.it/7uTNUxQSV',
        text: `Artifacts tell the story of Mapungubwe’s craftsmanship and long-distance trade. Examine digital replicas of pottery, beads, and the iconic Golden Rhino.`
      },
      {
        id: 'iconTrade',
        title: 'Trade Network — Regional and Transcontinental Links',
        img: 'https://pin.it/5zlWRqU1D',
        text: `Animated visualizations reveal Mapungubwe’s extensive trade connections across Southern Africa and the Indian Ocean. Learn how gold, ivory, and beads connected the kingdom to far-reaching markets.`
      },
      {
        id: 'iconCulture',
        title: 'Cultural Practices — Oral Histories & Rituals',
        img: '',
        text: `Hear traditional songs, storytelling, and ritual practices. This stop preserves the intangible heritage and voices of Mapungubwe’s descendants.`
      }
    ];

    function openStop(id) {
      const s = stops.find(st => st.id === id);
      if (!s) return;
      modalTitle.innerText = s.title;
      modalMedia.innerHTML = s.img ? '<img src="'+s.img+'" alt="'+s.title+'">' : '';
      modalText.innerText = s.text;
      modal.setAttribute('aria-hidden','false');
    }

    document.querySelectorAll('.icon').forEach(btn => {
      btn.addEventListener('click', () => openStop(btn.id));
    });
    document.querySelectorAll('#stopList li').forEach(li => {
      li.addEventListener('click', () => openStop(li.dataset.id));
    });

    closeModal.addEventListener('click', () => modal.setAttribute('aria-hidden','true'));
    modal.addEventListener('click', e => { if (e.target === modal) modal.setAttribute('aria-hidden','true'); });

    let guidedIndex = 0;
    document.getElementById('guidedBtn').addEventListener('click', () => {
      guidedIndex = 0; openStop(stops[guidedIndex].id);
    });
    document.getElementById('nextBtn').addEventListener('click', () => {
      guidedIndex = Math.min(guidedIndex + 1, stops.length - 1);
      openStop(stops[guidedIndex].id);
    });
    document.getElementById('prevBtn').addEventListener('click', () => {
      guidedIndex = Math.max(guidedIndex - 1, 0);
      openStop(stops[guidedIndex].id);
    });
    document.getElementById('freeBtn').addEventListener('click', () => {
      alert('Free Explore Mode: Click icons to explore Mapungubwe.');
    });
  </script>
</body>
</html>

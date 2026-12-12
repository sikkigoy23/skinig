<!DOCTYPE html>
<html lang="hr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DUGOROČNO PAMĆENJE: SLUČAJNI ODABIR</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; min-height: 100vh; display: grid; place-items: center;
    padding: 24px; overflow-x: hidden;
    font-family: "Trebuchet MS", Arial, sans-serif; text-align: center;
    color: #242044;
    background: linear-gradient(135deg,#ffb6dc,#b9a7ff,#8ee9dc,#ffe58f);
  }
  main { width: min(940px,100%); }
  h1 {
    margin: 0 0 16px; font-size: clamp(2.1rem,7vw,4.7rem);
    line-height: 1.08; font-weight: 1000; text-transform: uppercase;
    color: white; text-shadow: 4px 5px 0 #7545d5,7px 8px 0 #242044;
  }
  .stage {
    position: relative; width: min(760px,100%); height: 285px;
    margin: 0 auto 4px; display: flex; flex-direction: column;
    align-items: center; justify-content: flex-start;
  }
  .brain-area {
    position: relative; z-index: 3; width: 270px; height: 205px;
    display: grid; place-items: center; margin-top: 0;
    flex: 0 0 auto;
  }
  .stage #spinButton { position: relative; z-index: 4; margin-top: -2px; }
  .brain-svg { width: 100%; height: 100%; overflow: visible; filter: drop-shadow(0 9px 0 #24204422); }
  .left-half,.right-half { transition: transform .8s cubic-bezier(.2,.8,.2,1); transform-box: fill-box; }
  .left-half { transform-origin: right center; }
  .right-half { transform-origin: left center; }
  .stage.open .left-half { transform: translate(-76px,-13px) rotate(-23deg); }
  .stage.open .right-half { transform: translate(76px,-13px) rotate(23deg); }

  .roulette-window {
    position: absolute; z-index: 2; top: 135px; left: 50%;
    transform: translateX(-50%) scale(.25); opacity: 0;
    width: min(680px,96vw); height: 104px; overflow: hidden;
    border: 4px solid #242044; border-radius: 17px;
    background: #fff8df; box-shadow: 0 8px 0 #242044;
    transition: transform .55s cubic-bezier(.2,.8,.2,1), opacity .3s;
  }
  .stage.open .roulette-window {
    position: fixed; z-index: 31; top: 50%; left: 50%;
    transform: translate(-50%,-50%) scale(1); opacity: 1;
  }
  .roulette-window::before {
    content: ""; position: absolute; z-index: 5; top: 0; bottom: 0;
    left: 50%; width: 4px; transform: translateX(-50%);
    background: #ff3e8b; box-shadow: 0 0 0 3px #fff;
  }
  .roulette-window::after {
    content: ""; position: absolute; z-index: 6; inset: 0;
    pointer-events: none; background: linear-gradient(90deg,#fff8df 0%,transparent 12%,transparent 88%,#fff8df 100%);
  }
  .track { height: 100%; display: flex; align-items: center; gap: 9px; padding: 8px; width: max-content; }
  .name-card {
    flex: 0 0 122px; height: 72px; display: grid; place-items: center;
    border: 3px solid #242044; border-radius: 12px;
    font-size: 1.05rem; font-weight: 1000; color: #242044;
    background: linear-gradient(145deg,#ffe47a,#ff9ec8);
    white-space: nowrap;
  }
  .name-card:nth-child(3n) { background: linear-gradient(145deg,#a8f0db,#55c9ef); }
  .name-card:nth-child(3n + 1) { background: linear-gradient(145deg,#cbbaff,#ffb6dc); }
  .name-card.winner { background: #ffe45e; box-shadow: inset 0 0 0 4px #ff5ca8; }
  button {
    padding: 17px 38px; border: 4px solid #242044; border-radius: 20px;
    background: #ff5ca8; color: white; font-size: 1.3rem;
    font-weight: 1000; letter-spacing: 1px; cursor: pointer;
    box-shadow: 6px 7px 0 #242044; transition: transform .15s,box-shadow .15s;
  }
  button:hover { transform: translateY(-2px); }
  button:active { transform: translate(4px,5px); box-shadow: 2px 2px 0 #242044; }
  button:disabled { opacity: .75; cursor: wait; }
  #result { min-height: 36px; margin: 14px 0 0; font-size: 1.2rem; font-weight: 1000; color: #5530b3; }

  .winner-overlay {
    position: fixed; inset: 0; z-index: 20; display: grid; place-items: center;
    padding: 20px; overflow: hidden; opacity: 0; visibility: hidden;
    background: radial-gradient(circle at center,#fff4a8 0%,#ff7ac0 38%,#7545d5 100%);
    transition: opacity .35s ease, visibility .35s ease;
  }
  .winner-overlay.show { opacity: 1; visibility: visible; }
  .winner-overlay::before, .winner-overlay::after {
    content: "✦  ✧  ★  ✦  ★  ✧  ✦  ★  ✧  ✦";
    position: absolute; left: -10%; width: 120%;
    color: #fff; font-size: clamp(2rem,7vw,5rem); letter-spacing: 18px;
    white-space: nowrap; animation: sparkle-drift 3s linear infinite;
    text-shadow: 0 0 18px #fff;
  }
  .winner-overlay::before { top: 8%; }
  .winner-overlay::after { bottom: 8%; animation-direction: reverse; }
  .winner-content { position: relative; z-index: 2; }
  .winner-label {
    color: white; font-size: clamp(1.1rem,3vw,2rem); font-weight: 1000;
    letter-spacing: .22em; text-shadow: 2px 3px 0 #242044;
    animation: pop-in .7s both;
  }
  .winner-name {
    margin: 18px 0; color: #fff36a;
    font-size: clamp(3.2rem,15vw,10rem); line-height: .95;
    font-weight: 1000; text-transform: uppercase; overflow-wrap: anywhere;
    -webkit-text-stroke: 3px #242044;
    text-shadow: 5px 7px 0 #ff3e8b, 10px 12px 0 #242044, 0 0 35px white;
    animation: winner-pop 1s cubic-bezier(.15,1.6,.35,1) both, winner-glow 1.3s 1s ease-in-out infinite alternate;
  }
  .winner-subtitle {
    color: white; font-size: clamp(1rem,3vw,1.7rem); font-weight: 900;
    text-shadow: 2px 3px 0 #242044; animation: pop-in .8s .25s both;
  }
  .close-winner {
    margin-top: 24px; padding: 12px 24px; font-size: 1rem;
    background: #fff36a; color: #242044; animation: pop-in .8s .4s both;
  }
  .confetti {
    position: absolute; top: -30px; width: 12px; height: 20px;
    background: var(--c); left: var(--x); opacity: .95;
    transform: rotate(var(--r)); animation: confetti-fall var(--d) linear var(--delay) infinite;
  }
  @keyframes winner-pop {
    0% { transform: scale(.08) rotate(-18deg); opacity: 0; }
    65% { transform: scale(1.15) rotate(4deg); opacity: 1; }
    100% { transform: scale(1) rotate(0); opacity: 1; }
  }
  @keyframes winner-glow { from { filter: drop-shadow(0 0 5px #fff); } to { filter: drop-shadow(0 0 30px #fff); } }
  @keyframes pop-in { from { transform: translateY(25px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
  @keyframes sparkle-drift { from { transform: translateX(-4%); } to { transform: translateX(4%); } }
  @keyframes confetti-fall { to { transform: translateY(115vh) rotate(900deg); } }
  @media(max-width:520px) {
    .stage { height: 255px; }
    .brain-area { width: 225px; height: 180px; }
    .stage #spinButton { margin-top: 0; }
    .roulette-window { height: 90px; }
    .name-card { flex-basis: 105px; height: 62px; font-size: .95rem; }
    .stage.open .left-half { transform: translate(-57px,-10px) rotate(-23deg); }
    .stage.open .right-half { transform: translate(57px,-10px) rotate(23deg); }
  }
  @media(prefers-reduced-motion:reduce) {
    *,*::before,*::after { animation-duration: .01ms !important; transition-duration: .01ms !important; }
  }

/* Dramatični fokus na vrtnju: ostatak ekrana se zatamni. */
body.spinning::before {
  content: "";
  position: fixed;
  inset: 0;
  background: rgba(5, 5, 18, .78);
  backdrop-filter: blur(7px);
  z-index: 30;
  animation: darkenStage .45s ease-out both;
  pointer-events: none;
}
body.spinning .roulette-window {
  position: fixed;
  z-index: 32;
  top: 50%;
  left: 50%;
  transform: translate(-50%,-50%) scale(1);
  opacity: 1;
  box-shadow: 0 0 0 5px #fff, 0 18px 55px rgba(0,0,0,.65);
}
@keyframes darkenStage {
  from { opacity: 0; }
  to { opacity: 1; }
}

</style>
</head>
<body>
<main>
  <h1>DUGOROČNO PAMĆENJE: SLUČAJNI ODABIR</h1>
  <section class="stage" id="stage" aria-label="Otvaranje mozga i rulet s imenima">
    <div class="brain-area">
      <svg class="brain-svg" viewBox="0 0 320 230" role="img" aria-label="Šareni mozak koji se otvara">
        <defs>
          <linearGradient id="pink" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#ffb1d6"/><stop offset="1" stop-color="#ff4f91"/></linearGradient>
          <linearGradient id="purple" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#c9b8ff"/><stop offset="1" stop-color="#7654e8"/></linearGradient>
        </defs>
        <g class="left-half">
          <path d="M158 35 C143 12 111 15 100 35 C73 22 47 43 53 69 C25 83 29 116 48 130 C32 158 52 185 78 184 C88 211 125 213 158 190 Z" fill="url(#pink)" stroke="#242044" stroke-width="7" stroke-linejoin="round"/>
          <g fill="none" stroke="#242044" stroke-width="6" stroke-linecap="round">
            <path d="M102 39 C82 49 91 70 111 72 C128 74 132 93 115 104"/>
            <path d="M54 91 C76 79 91 98 82 115 C75 130 93 143 111 133"/>
            <path d="M75 157 C96 142 117 155 110 174"/>
            <path d="M133 34 C119 49 130 62 146 63"/>
          </g>
        </g>
        <g class="right-half">
          <path d="M162 35 C177 12 209 15 220 35 C247 22 273 43 267 69 C295 83 291 116 272 130 C288 158 268 185 242 184 C232 211 195 213 162 190 Z" fill="url(#purple)" stroke="#242044" stroke-width="7" stroke-linejoin="round"/>
          <g fill="none" stroke="#242044" stroke-width="6" stroke-linecap="round">
            <path d="M218 39 C238 49 229 70 209 72 C192 74 188 93 205 104"/>
            <path d="M266 91 C244 79 229 98 238 115 C245 130 227 143 209 133"/>
            <path d="M245 157 C224 142 203 155 210 174"/>
            <path d="M187 34 C201 49 190 62 174 63"/>
          </g>
        </g>
        <path d="M160 35 V190" stroke="#242044" stroke-width="5" stroke-dasharray="7 7" opacity=".65"/>
        <path d="M137 188 C137 211 147 220 160 220 C173 220 183 211 183 188" fill="#ffd84d" stroke="#242044" stroke-width="6"/>
        <circle cx="40" cy="175" r="8" fill="#42b9ed" stroke="#242044" stroke-width="4"/>
        <circle cx="280" cy="175" r="8" fill="#63d9a1" stroke="#242044" stroke-width="4"/>
      </svg>
    </div>
    <button id="spinButton" type="button">KLIKNI ME</button>
    <div class="roulette-window" id="rouletteWindow"><div class="track" id="track"></div></div>
  </section>
  <p id="result" aria-live="polite"></p>
</main>

<div class="winner-overlay" id="winnerOverlay" role="dialog" aria-modal="true" aria-labelledby="winnerName">
  <div class="winner-content">
    <div class="winner-label">🎉 POBJEDNIK JE 🎉</div>
    <div class="winner-name" id="winnerName">ROGOŠIĆ</div>
    
    <button class="close-winner" id="closeWinner" type="button">ZATVORI</button>
  </div>
</div>

<script>
  const names = [
    "Ana","Klara","Vid","Laura","Lucija","Karmela","Vlatka","Roko",
    "Luka","Ante","Petar","Ivano","Cvita","Mareta","Marin","Ivano",
    "Nikolina","Šime","Nikša","Anđela","Irma","Majce","Rogošić",
    "Ana Boban","Ivan Z."
  ];
  const stage = document.getElementById("stage");
  const track = document.getElementById("track");
  const button = document.getElementById("spinButton");
  const result = document.getElementById("result");
  const overlay = document.getElementById("winnerOverlay");
  const winnerNameDisplay = document.getElementById("winnerName");
  const closeWinner = document.getElementById("closeWinner");
  let spinning = false;
  let hasSpunOnce = false;

  function makeCard(name) {
    const card = document.createElement("div");
    card.className = "name-card";
    card.textContent = name;
    return card;
  }

  function showWinner() {
    document.body.classList.remove('spinning');
    stage.classList.remove("open");
    overlay.classList.add("show");
    // Šareni konfeti padaju preko cijelog zaslona.
    overlay.querySelectorAll(".confetti").forEach(el => el.remove());
    const colors = ["#fff36a","#ff5ca8","#54d8ff","#70efb2","#ffffff","#9b78ff"];
    for (let i = 0; i < 75; i++) {
      const piece = document.createElement("i");
      piece.className = "confetti";
      piece.style.setProperty("--x", Math.random() * 100 + "%");
      piece.style.setProperty("--c", colors[i % colors.length]);
      piece.style.setProperty("--r", Math.random() * 360 + "deg");
      piece.style.setProperty("--d", (2.5 + Math.random() * 3) + "s");
      piece.style.setProperty("--delay", (Math.random() * 1.8) + "s");
      overlay.appendChild(piece);
    }
    closeWinner.focus();
  }

  function spin() {
    if (spinning) return;
    spinning = true;
    button.disabled = true;
    button.textContent = "VRTE SE...";
    result.textContent = "";
    overlay.classList.remove("show");
    stage.classList.add("open");

    // Prva vrtnja uvijek bira Rogošića; svaka sljedeća je nasumična.
    const chosenIndex = hasSpunOnce
      ? Math.floor(Math.random() * names.length)
      : names.indexOf("Rogošić");
    hasSpunOnce = true;
    const winnerName = names[chosenIndex];
    winnerNameDisplay.textContent = winnerName;
    const sequence = [];
    for (let i = 0; i < 5; i++) sequence.push(...names);
    const targetIndex = names.length * 3 + chosenIndex;

    track.innerHTML = "";
    sequence.forEach(name => track.appendChild(makeCard(name)));
    document.body.classList.add('spinning');
    track.style.transition = "none";
    track.style.transform = "translateX(0px)";

    window.setTimeout(() => {
      const windowWidth = document.getElementById("rouletteWindow").clientWidth;
      const cardWidth = track.querySelector(".name-card").getBoundingClientRect().width;
      const gap = 9;
      const itemCenter = 8 + targetIndex * (cardWidth + gap) + cardWidth / 2;
      const destination = windowWidth / 2 - itemCenter + 34;
      track.style.transition = "transform 9.5s cubic-bezier(.08,.72,.16,1)";
      track.style.transform = `translateX(${destination}px)`;

      window.setTimeout(() => {
        const cards = track.querySelectorAll(".name-card");
        cards[targetIndex].classList.add("winner");
        result.textContent = `🎉 Odabrano ime: ${winnerName}!`;
        button.disabled = false;
        button.textContent = "KLIKNI ME";
        spinning = false;
        showWinner();
      }, 9650);
    }, 750);
  }

  button.addEventListener("click", spin);
  closeWinner.addEventListener("click", () => {
    overlay.classList.remove("show");
    document.body.classList.remove("spinning");
    stage.classList.remove("open");
  });
  document.body.classList.remove('spinning');
  document.addEventListener("keydown", event => {
    if (event.key === "Escape") {
      overlay.classList.remove("show");
      document.body.classList.remove("spinning");
      stage.classList.remove("open");
    }
  });
</script>
</body>
</html>

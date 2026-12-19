<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 280" width="100%">
  <defs>
    <radialGradient id="bg" cx="50%" cy="50%" r="75%">
      <stop offset="0%" stop-color="#14123a"/>
      <stop offset="100%" stop-color="#05050f"/>
    </radialGradient>
    <linearGradient id="beam" x1="0" x2="0" y1="0" y2="1">
      <stop offset="0%" stop-color="#00f7ff" stop-opacity="0"/>
      <stop offset="50%" stop-color="#00f7ff" stop-opacity="0.35"/>
      <stop offset="100%" stop-color="#00f7ff" stop-opacity="0"/>
    </linearGradient>
    <pattern id="grid" width="30" height="30" patternUnits="userSpaceOnUse">
      <path d="M30 0H0V30" fill="none" stroke="#00f7ff" stroke-opacity="0.07"/>
    </pattern>
    <filter id="glow" x="-20%" y="-50%" width="140%" height="200%">
      <feGaussianBlur stdDeviation="5" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <rect width="900" height="280" fill="url(#bg)"/>
  <rect width="900" height="280" fill="url(#grid)"/>

  <!-- stars -->
  <g fill="#fff">
    <circle cx="60" cy="40" r="1.4"><animate attributeName="opacity" values="1;0.1;1" dur="3s" repeatCount="indefinite"/></circle>
    <circle cx="180" cy="220" r="1"><animate attributeName="opacity" values="0.2;1;0.2" dur="2.2s" repeatCount="indefinite"/></circle>
    <circle cx="300" cy="60" r="1.2"><animate attributeName="opacity" values="1;0.2;1" dur="4s" repeatCount="indefinite"/></circle>
    <circle cx="620" cy="30" r="1.5"><animate attributeName="opacity" values="0.3;1;0.3" dur="2.8s" repeatCount="indefinite"/></circle>
    <circle cx="760" cy="230" r="1.1"><animate attributeName="opacity" values="1;0.1;1" dur="3.4s" repeatCount="indefinite"/></circle>
    <circle cx="850" cy="80" r="1.3"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" repeatCount="indefinite"/></circle>
    <circle cx="480" cy="250" r="1"><animate attributeName="opacity" values="1;0.2;1" dur="3.7s" repeatCount="indefinite"/></circle>
  </g>

  <!-- rotating HUD rings -->
  <g transform="translate(450 140)" fill="none" stroke="#00f7ff">
    <circle r="125" stroke-opacity="0.25" stroke-dasharray="4 10">
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="40s" repeatCount="indefinite"/>
    </circle>
    <circle r="105" stroke-opacity="0.5" stroke-dasharray="60 20 10 20">
      <animateTransform attributeName="transform" type="rotate" from="360" to="0" dur="18s" repeatCount="indefinite"/>
    </circle>
    <circle r="85" stroke="#ff2bd6" stroke-opacity="0.45" stroke-dasharray="2 8">
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="12s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- scanning beam -->
  <rect x="0" y="-60" width="900" height="60" fill="url(#beam)">
    <animate attributeName="y" from="-60" to="280" dur="4s" repeatCount="indefinite"/>
  </rect>

  <!-- corner brackets -->
  <g stroke="#00f7ff" stroke-width="2" fill="none" opacity="0.8">
    <path d="M15 45V15H45"/><path d="M855 15H885V45"/>
    <path d="M15 235V265H45"/><path d="M885 235V265H855"/>
  </g>

  <!-- text -->
  <text x="450" y="148" text-anchor="middle" font-family="Courier New, monospace" font-size="58" font-weight="bold" fill="#00f7ff" filter="url(#glow)" letter-spacing="8">LAZYONE-CAT
    <animate attributeName="opacity" values="1;1;0.85;1;1;0.9;1" dur="5s" repeatCount="indefinite"/>
  </text>
  <text x="450" y="182" text-anchor="middle" font-family="Courier New, monospace" font-size="15" fill="#ff2bd6" letter-spacing="6">[ NEURAL INTERFACE ONLINE ]</text>
  <text x="30" y="30" font-family="Courier New, monospace" font-size="11" fill="#00f7ff" opacity="0.7">SYS.ID // LZ-CAT-01</text>
  <text x="870" y="262" text-anchor="end" font-family="Courier New, monospace" font-size="11" fill="#00f7ff" opacity="0.7">SECTOR: BHUBANESWAR // STATUS: ACTIVE</text>
</svg>

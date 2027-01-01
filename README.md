
<svg xmlns="http://www.w3.org/2000/svg"
     width="900" height="230" viewBox="0 0 900 230">

  <defs>
    <linearGradient id="green" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#3fb950"/>
      <stop offset="50%" stop-color="#58a6ff"/>
      <stop offset="100%" stop-color="#3fb950"/>
      <animateTransform attributeName="gradientTransform"
        type="translate" from="-1 0" to="1 0"
        dur="5s" repeatCount="indefinite"/>
    </linearGradient>

    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <clipPath id="reveal">
      <rect x="0" y="0" width="900" height="65">
        <animate attributeName="width"
          values="0;900;900" keyTimes="0;0.7;1"
          dur="3s" repeatCount="indefinite"/>
      </rect>
    </clipPath>
  </defs>

  <!-- Small terminal label -->
  <text x="12" y="25"
        fill="#3fb950" font-family="monospace"
        font-size="13" letter-spacing="3">
    &gt; DEVELOPER_PROFILE / 2027
  </text>

  <!-- Main name -->
  <g clip-path="url(#reveal)">
    <text x="10" y="105"
          fill="#e6edf3"
          font-family="Arial, Helvetica, sans-serif"
          font-size="58" font-weight="bold"
          letter-spacing="1">
      DEVANSH HALDER
    </text>
  </g>

  <!-- Blinking cursor -->
  <rect x="620" y="61" width="4" height="48"
        fill="#3fb950">
    <animate attributeName="opacity"
      values="1;0;1" dur="0.8s"
      repeatCount="indefinite"/>
  </rect>

  <!-- Animated underline -->
  <rect x="12" y="125" width="430" height="3"
        rx="2" fill="url(#green)" filter="url(#glow)">
    <animate attributeName="width"
      values="0;430;430" dur="2s"
      repeatCount="indefinite"/>
  </rect>

  <!-- Professional identity -->
  <text x="12" y="165"
        fill="#c9d1d9"
        font-family="Arial, Helvetica, sans-serif"
        font-size="19">
    Computer Science Undergraduate
  </text>

  <text x="12" y="195"
        fill="#8b949e"
        font-family="Arial, Helvetica, sans-serif"
        font-size="15">
    Software Engineering  •  Applied AI  •  Full-Stack Development
  </text>

  <!-- Animated status indicator -->
  <circle cx="15" cy="220" r="4" fill="#3fb950">
    <animate attributeName="opacity"
      values="1;0.3;1" dur="1.5s"
      repeatCount="indefinite"/>
  </circle>

  <text x="27" y="224"
        fill="#3fb950"
        font-family="monospace"
        font-size="11" letter-spacing="1">
    ALWAYS BUILDING • ALWAYS LEARNING
  </text>
</svg>



## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/devanshhalder) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:devansh.halder01@gmail.com) 

<p align="center">
  <img src="https://raw.githubusercontent.com/Devanshhalder/Devanshhalder/main/robot.svg?v=3" width="150" alt="Green animated robot"/>
</p>

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->

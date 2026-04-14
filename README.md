<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Morgan Stanley Space 60</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:wght@400;700&family=DM+Sans:wght@300;400;500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #ffffff;
    --panel: #f7f8fc;
    --border: #e2e6f0;
    --text: #0d1526;
    --muted: #7a8099;
    --card: #f0f3fa;
    --card-hover: #e8ecf7;
  }

- { margin: 0; padding: 0; box-sizing: border-box; }

body {
background: var(–bg);
color: var(–text);
font-family: ‘DM Sans’, sans-serif;
min-height: 100vh;
padding: 48px 36px 64px;
}

.wrapper { position: relative; max-width: 1200px; margin: 0 auto; }

/* Header */
header { text-align: center; margin-bottom: 52px; }

.eyebrow {
font-family: ‘Space Mono’, monospace;
font-size: 10px;
letter-spacing: 4px;
color: #3b5bdb;
text-transform: uppercase;
margin-bottom: 14px;
opacity: 0.85;
}

h1 {
font-family: ‘Bebas Neue’, sans-serif;
font-size: clamp(64px, 9vw, 108px);
letter-spacing: 8px;
background: linear-gradient(135deg, #0d1526 0%, #3b5bdb 55%, #6c3de8 100%);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
background-clip: text;
line-height: 0.92;
margin-bottom: 14px;
}

.subtitle {
font-size: 13px;
color: var(–muted);
letter-spacing: 0.5px;
font-weight: 400;
}

.subtitle strong { color: #3b5bdb; font-weight: 600; }

.divider {
width: 60px;
height: 2px;
background: linear-gradient(90deg, #3b5bdb, #6c3de8);
margin: 18px auto 0;
border-radius: 2px;
}

/* Categories grid */
.categories-grid {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 32px 44px;
}

.full-width { grid-column: 1 / -1; }

.category-section { }

.cat-header {
display: flex;
align-items: center;
gap: 12px;
margin-bottom: 14px;
padding-bottom: 10px;
border-bottom: 2px solid var(–border);
}

.cat-icon {
font-size: 18px;
width: 36px;
height: 36px;
border-radius: 8px;
display: flex;
align-items: center;
justify-content: center;
flex-shrink: 0;
}

.cat-title {
font-family: ‘Space Mono’, monospace;
font-size: 10px;
letter-spacing: 2.5px;
text-transform: uppercase;
font-weight: 700;
}

.cat-count {
margin-left: auto;
font-family: ‘Space Mono’, monospace;
font-size: 9px;
color: var(–muted);
border: 1px solid var(–border);
padding: 2px 8px;
border-radius: 20px;
background: var(–panel);
}

/* Ticker chips */
.ticker-grid {
display: flex;
flex-wrap: wrap;
gap: 7px;
}

.ticker-chip {
display: flex;
align-items: center;
gap: 8px;
background: var(–card);
border: 1px solid var(–border);
border-radius: 8px;
padding: 7px 12px 7px 7px;
cursor: pointer;
transition: all 0.18s ease;
user-select: none;
}

.ticker-chip:hover {
background: var(–card-hover);
border-color: var(–chip-accent, #3b5bdb);
transform: translateY(-2px);
box-shadow: 0 4px 16px rgba(59, 91, 219, 0.12);
}

.ticker-chip:active { transform: translateY(0px); }

.logo-box {
width: 28px;
height: 28px;
border-radius: 6px;
display: flex;
align-items: center;
justify-content: center;
font-family: ‘Space Mono’, monospace;
font-size: 8px;
font-weight: 700;
letter-spacing: 0px;
flex-shrink: 0;
color: #fff;
}

.ticker-label {
font-family: ‘Space Mono’, monospace;
font-size: 10px;
font-weight: 700;
letter-spacing: 0.3px;
color: var(–text);
}

.ticker-sub {
font-size: 9px;
color: var(–muted);
font-weight: 400;
line-height: 1.2;
max-width: 88px;
}

/* Footer */
footer {
text-align: center;
margin-top: 52px;
padding-top: 20px;
border-top: 1px solid var(–border);
font-family: ‘Space Mono’, monospace;
font-size: 9px;
color: var(–muted);
letter-spacing: 2px;
}

footer span { color: #3b5bdb; }

/* ── MODAL ── */
.modal-overlay {
display: none;
position: fixed;
inset: 0;
background: rgba(13, 21, 38, 0.5);
backdrop-filter: blur(4px);
z-index: 1000;
align-items: center;
justify-content: center;
padding: 24px;
}

.modal-overlay.active { display: flex; }

.modal {
background: #fff;
border-radius: 16px;
padding: 32px;
max-width: 420px;
width: 100%;
box-shadow: 0 24px 64px rgba(13, 21, 38, 0.2);
position: relative;
animation: modalIn 0.22s ease;
}

@keyframes modalIn {
from { opacity: 0; transform: scale(0.95) translateY(8px); }
to   { opacity: 1; transform: scale(1) translateY(0); }
}

.modal-close {
position: absolute;
top: 16px; right: 16px;
background: var(–card);
border: 1px solid var(–border);
border-radius: 6px;
width: 28px; height: 28px;
cursor: pointer;
font-size: 16px;
display: flex; align-items: center; justify-content: center;
color: var(–muted);
transition: background 0.15s;
}

.modal-close:hover { background: var(–border); color: var(–text); }

.modal-header {
display: flex;
align-items: center;
gap: 14px;
margin-bottom: 18px;
}

.modal-logo {
width: 48px; height: 48px;
border-radius: 10px;
display: flex; align-items: center; justify-content: center;
font-family: ‘Space Mono’, monospace;
font-size: 12px;
font-weight: 700;
color: #fff;
flex-shrink: 0;
}

.modal-ticker {
font-family: ‘Space Mono’, monospace;
font-size: 18px;
font-weight: 700;
color: var(–text);
line-height: 1;
margin-bottom: 4px;
}

.modal-company {
font-size: 13px;
color: var(–muted);
font-weight: 400;
}

.modal-cat-badge {
display: inline-block;
font-family: ‘Space Mono’, monospace;
font-size: 8px;
letter-spacing: 2px;
text-transform: uppercase;
padding: 3px 10px;
border-radius: 20px;
margin-bottom: 14px;
font-weight: 700;
}

.modal-role {
font-size: 13px;
font-weight: 600;
color: var(–text);
margin-bottom: 10px;
padding-bottom: 10px;
border-bottom: 1px solid var(–border);
}

.modal-desc {
font-size: 13px;
color: #3d4a6b;
line-height: 1.65;
font-weight: 400;
}

@media (max-width: 700px) {
.categories-grid { grid-template-columns: 1fr; }
body { padding: 28px 16px 44px; }
}
</style>

</head>
<body>
<div class="wrapper">

  <header>
    <div class="eyebrow">Morgan Stanley · Equity Research · 2026</div>
    <h1>SPACE 60</h1>
    <p class="subtitle">The complete supply chain — <strong>60 publicly traded names</strong> across the space ecosystem<br>
    <span style="font-size:11px; opacity:0.7;">Tocá cualquier acción para ver de qué se trata la empresa</span></p>
    <div class="divider"></div>
  </header>

  <div class="categories-grid" id="grid"></div>

  <footer>
    SOURCE: <span>MORGAN STANLEY EQUITY RESEARCH</span> &nbsp;·&nbsp; SPACE 60 LIST &nbsp;·&nbsp; <span>@MrMimoArgento</span>
  </footer>
</div>

<!-- Modal -->

<div class="modal-overlay" id="modalOverlay" onclick="closeModal(event)">
  <div class="modal" id="modal">
    <button class="modal-close" onclick="closeModalDirect()">✕</button>
    <div class="modal-header">
      <div class="modal-logo" id="modalLogo"></div>
      <div>
        <div class="modal-ticker" id="modalTicker"></div>
        <div class="modal-company" id="modalCompany"></div>
      </div>
    </div>
    <div class="modal-cat-badge" id="modalBadge"></div>
    <div class="modal-role" id="modalRole"></div>
    <div class="modal-desc" id="modalDesc"></div>
  </div>
</div>

<script>
const CATEGORIES = [
  {
    id: 'materials', title: 'Materials & Metals', icon: '⚗️',
    color: '#b45309', bg: 'rgba(180,83,9,0.1)', full: false,
    tickers: [
      { t:'MP',    c:'MP Materials',       role:'Tierras raras',            color:'#1a6b3a', desc:'Operador de la mina de Mountain Pass en California, la única mina de tierras raras a gran escala en producción en EE.UU. Sus minerales son críticos para imanes de neodimio usados en motores de cohetes y sistemas de guía.' },
      { t:'ALM',   c:'Almonty Industries', role:'Tungsteno',                color:'#4a3500', desc:'Minera canadiense enfocada en tungsteno, metal de altísimo punto de fusión usado en toberas de cohetes, blindajes y electrónica de alta temperatura en entornos espaciales.' },
      { t:'FCX',   c:'Freeport-McMoRan',   role:'Cu / Mo / Re / Au / Ag',   color:'#7a4500', desc:'Uno de los mayores productores mundiales de cobre (cableado eléctrico), molibdeno (aleaciones de alta resistencia) y renio (superaleaciones para motores de cohetes y turbinas).' },
      { t:'AA',    c:'Alcoa',              role:'Aluminio / Galio',         color:'#1a4a7a', desc:'Líder global en aluminio, material clave para estructuras de lanzadores y satélites por su relación resistencia/peso. También produce galio, semiconductor crítico para electrónica espacial.' },
      { t:'TECK',  c:'Teck Resources',     role:'Cu / Ge / In / Cd',        color:'#0f5a3a', desc:'Minera canadiense diversificada. Además de cobre, produce germanio e indio, semiconductores raros esenciales para células solares espaciales de alta eficiencia y detectores infrarrojos.' },
      { t:'CRS',   c:'Carpenter Technology',role:'Aleaciones especiales',   color:'#5a1a00', desc:'Fabrica aleaciones metálicas de precisión incluyendo aceros inoxidables de alto rendimiento, superaleaciones de níquel y titanio usadas en componentes estructurales y de propulsión.' },
      { t:'ATI',   c:'ATI Inc.',           role:'Aleaciones especiales',    color:'#3a003a', desc:'Produce materiales de alta performance como titanio, superaleaciones de níquel y aleaciones de zirconio usadas en motores de cohetes, estructuras de satélites y sistemas de reentrada.' },
    ]
  },
  {
    id: 'advmat', title: 'Materiales Avanzados & Óptica', icon: '🔬',
    color: '#0f7a5a', bg: 'rgba(15,122,90,0.1)', full: false,
    tickers: [
      { t:'MTRN',  c:'Materion Corp.',     role:'Berilio / Espejos / Lentes',color:'#005a3a', desc:'Especialista en berilio y sus aleaciones, materiales ultralivianos y rígidos usados en estructuras de telescopios espaciales, espejos de precisión y componentes ópticos para satélites.' },
      { t:'GLW',   c:'Corning',            role:'Vidrio / Lentes / Espejos', color:'#003a5a', desc:'Líder mundial en vidrio de especialidad. Fabrica los sustratos de vidrio para espejos de telescopios, fibra óptica y materiales avanzados para instrumentación científica espacial.' },
      { t:'HXL',   c:'Hexcel',             role:'Materiales compuestos',    color:'#2a4a00', desc:'Fabricante líder de fibra de carbono y materiales compuestos de alta performance para estructuras de cohetes y satélites, reduciendo el peso sin sacrificar resistencia estructural.' },
      { t:'PKE',   c:'Park Aerospace',     role:'Compuestos / Ensambles',   color:'#4a0028', desc:'Produce preimpregnados de fibra de carbono y vidrio (prepregs) para estructuras aeroespaciales. Sus materiales son usados en paneles, radomes y componentes de satélites.' },
      { t:'COHR',  c:'Coherent Corp.',     role:'Óptica láser',             color:'#2a1a4a', desc:'Líder en materiales y componentes ópticos avanzados. Fabrica cristales, sustratos y componentes para láseres de potencia usados en comunicaciones ópticas intersatelitales y sistemas LIDAR.' },
    ]
  },
  {
    id: 'gases', title: 'Gases Industriales & Propelentes', icon: '💨',
    color: '#0284c7', bg: 'rgba(2,132,199,0.1)', full: false,
    tickers: [
      { t:'LIN',   c:'Linde plc',          role:'LH₂ / LOX / He / Kr / Xe', color:'#005a8a', desc:'Mayor empresa industrial de gases del mundo. Provee hidrógeno líquido y oxígeno líquido como propelentes para cohetes, helio para presurizar tanques y gases nobles como xenón para propulsión iónica de satélites.' },
      { t:'APD',   c:'Air Products',       role:'LH₂ / LOX / LN₂ / CH₄',   color:'#0f3a6a', desc:'Suministra gases criogénicos críticos para el lanzamiento de cohetes: hidrógeno y oxígeno líquido para etapas principales, metano para motores Raptor/BE-4, y nitrógeno líquido para purgas de sistemas.' },
      { t:'AI-FR', c:'Air Liquide',        role:'LH₂ / LOX / He / Ar',      color:'#0f4a2a', desc:'Empresa francesa, uno de los tres grandes de gases industriales mundiales. Proveedor histórico de propelentes criogénicos para programas espaciales europeos (Ariane) y clientes globales.' },
      { t:'NEU',   c:'NewMarket Corp.',    role:'Hidrazina / Perclorato de amonio', color:'#5a2a00', desc:'A través de su subsidiaria Chemring Nobel, produce hidrazina (propelente para maniobras orbitales de satélites) y perclorato de amonio, oxidante sólido clave para boosters de cohetes como el SLS.' },
    ]
  },
  {
    id: 'semis', title: 'Semiconductores Rad-Hard & RF', icon: '💡',
    color: '#7c3aed', bg: 'rgba(124,58,237,0.1)', full: false,
    tickers: [
      { t:'ADI',   c:'Analog Devices',     role:'Semis rad-hardened',       color:'#4a1a6a', desc:'Fabrica convertidores A/D, amplificadores y procesadores de señal endurecidos contra radiación para operar en el espacio, donde la radiación cósmica puede dañar componentes electrónicos convencionales.' },
      { t:'STM',   c:'STMicroelectronics', role:'Semis rad-hardened',       color:'#5a3a00', desc:'Proveedor europeo de microcontroladores, memorias y componentes analógicos calificados para espacio. Sus chips operan bajo radiación intensa en órbita sin fallos, con ciclos de calificación extremadamente rigurosos.' },
      { t:'IFX-DE',c:'Infineon',           role:'Semis rad-hardened',       color:'#003a5a', desc:'Produce MOSFETs, IGBTs y controladores de potencia endurecidos para aplicaciones espaciales. Sus componentes manejan la distribución eléctrica en satélites y la electrónica de control de actitud.' },
      { t:'MCHP',  c:'Microchip Technology',role:'Semis rad-hardened',     color:'#3a004a', desc:'Fabrica microcontroladores, FPGAs y memorias en versiones space-grade. Sus procesadores rad-hard controlan sistemas de vuelo, gestión de energía y comunicaciones en satélites y sondas espaciales.' },
      { t:'QRVO',  c:'Qorvo',              role:'RF / Amplificadores',      color:'#4a2a00', desc:'Líder en semiconductores de radiofrecuencia. Fabrica amplificadores de potencia, filtros y módulos RF para sistemas de comunicaciones de satélites, radar y terminales de usuario en tierra.' },
      { t:'MRCY',  c:'Mercury Systems',    role:'RF / Procesamiento',       color:'#003a2a', desc:'Especialista en electrónica de señal y procesamiento RF para aplicaciones de defensa y espacio. Integra componentes en módulos de procesamiento de alta performance para sistemas de radar y comunicaciones.' },
      { t:'AVGO',  c:'Broadcom',           role:'Networking / ASICs',       color:'#1a1a4a', desc:'Sus ASICs de networking de alta velocidad y transceptores ópticos son usados en los backbones de data centers terrestres que soportan la infraestructura de control y datos de constelaciones satelitales.' },
    ]
  },
  {
    id: 'optics', title: 'PCB, Óptica Láser & Imaging', icon: '🔭',
    color: '#059669', bg: 'rgba(5,150,105,0.1)', full: false,
    tickers: [
      { t:'TTMI',  c:'TTM Technologies',   role:'PCBs',                     color:'#005a2a', desc:'Fabricante líder de circuitos impresos de alta complejidad. Sus PCBs calificados para espacio son usados en computadoras de vuelo, sistemas de comunicaciones y electrónica de control de satélites.' },
      { t:'LITE',  c:'Lumentum',           role:'Óptica láser',             color:'#2a4a00', desc:'Produce componentes ópticos y láseres de alta potencia para comunicaciones ópticas en espacio libre (inter-satellite links), sistemas LIDAR y comunicaciones de fibra óptica en estaciones terrestres.' },
      { t:'TDY',   c:'Teledyne Technologies',role:'Imaging / Cámaras IR',  color:'#0f1a4a', desc:'Sus sensores de imagen y cámaras infrarrojas son el "ojo" de muchos satélites: detectores CCD/CMOS para observación terrestre, cámaras IR para detección de misiles y sensores científicos en telescopios espaciales.' },
      { t:'NVDA',  c:'NVIDIA',             role:'Computación espacial',     color:'#1a4a00', desc:'Sus GPUs y plataformas de cómputo (como Jetson) están siendo integradas en satélites para procesamiento de IA a bordo: análisis de imágenes en tiempo real, reducción de datos y autonomía en órbita.' },
    ]
  },
  {
    id: 'hardware', title: 'Hardware & Componentes', icon: '⚙️',
    color: '#dc2626', bg: 'rgba(220,38,38,0.1)', full: false,
    tickers: [
      { t:'RBC',   c:'RBC Bearings',       role:'Rodamientos de precisión', color:'#6a0000', desc:'Fabrica rodamientos y componentes de movimiento de ultra-precisión para aplicaciones aeroespaciales. Sus rodamientos están en sistemas de orientación de antenas, mecanismos de despliegue solar y actuadores de satélites.' },
      { t:'PH',    c:'Parker Hannifin',    role:'Válvulas / Fluid control',  color:'#003a6a', desc:'Proveedor global de sistemas de control de fluidos. Sus válvulas regulan el flujo de propelentes en motores de cohetes, sistemas de presurización de tanques y control de actitud por gas frío en satélites.' },
      { t:'AME',   c:'Ametek Inc.',        role:'Sensores / Propulsión',    color:'#005a3a', desc:'Fabrica instrumentación de precisión, sensores de presión/temperatura y subsistemas de propulsión para aplicaciones espaciales. Sus productos están en sistemas de monitoreo de propelentes y electrónica de vuelo.' },
      { t:'APH',   c:'Amphenol',           role:'Conectores / Arneses',     color:'#3a003a', desc:'Líder mundial en conectores eléctricos de alta performance. Sus conectores mil/space-grade son usados en todos los sistemas electrónicos de cohetes y satélites para garantizar conexiones confiables bajo vibraciones extremas.' },
      { t:'APTV',  c:'Aptiv',              role:'Arneses / Software',       color:'#4a3a00', desc:'Produce arneses de cableado de alta complejidad y arquitecturas eléctricas para vehículos espaciales. Su expertise en integración eléctrica y software de señal es transferido de automoción a aplicaciones aeroespaciales.' },
      { t:'MOG.A', c:'Moog Inc.',          role:'Actuadores de precisión',  color:'#003a3a', desc:'Especialista en sistemas de control de movimiento. Sus actuadores electrohidráulicos y electromecánicos orientan toberas de cohetes (TVC), despliegan paneles solares y apuntan antenas con precisión de arcosegundos.' },
      { t:'GHM',   c:'Graham Corporation', role:'Bombas / Equipo criogénico',color:'#2a4a00', desc:'Fabrica bombas de vacío, eyectores y equipos de transferencia de calor para procesos criogénicos. Su tecnología es clave para las plantas de licuefacción de propelentes (LH₂/LOX) en instalaciones de lanzamiento.' },
      { t:'KRMN',  c:'Karman Holdings',    role:'Componentes de propulsión', color:'#4a0a2a', desc:'Fabrica componentes de propulsión de ingeniería avanzada: toberas, cámaras de combustión y componentes estructurales de motores de cohetes para clientes como ULA, Northrop y programas militares.' },
      { t:'HON',   c:'Honeywell',          role:'Aviónica / Navegación',    color:'#001a3a', desc:'Proveedor líder de aviónica, sistemas de navegación inercial (IMU/INS) y computadoras de gestión de vuelo para cohetes y satélites. Sus unidades de medición inercial guían lanzadores desde el despegue hasta la separación.' },
      { t:'RDW',   c:'Redwire Space',      role:'Paneles solares / Estructuras', color:'#4a4a00', desc:'Especialista en paneles solares plegables de alta potencia (roll-out solar arrays), estructuras desplegables y manufactura en espacio. Sus paneles solares están en la ISS y múltiples misiones comerciales.' },
    ]
  },
  {
    id: 'launch', title: 'Launch Vehicles, Plataformas & Estructuras', icon: '🚀',
    color: '#ea580c', bg: 'rgba(234,88,12,0.1)', full: true,
    tickers: [
      { t:'RKLB',  c:'Rocket Lab',         role:'Lanzadores / Satélites',   color:'#5a1a00', desc:'Operador de Electron (lanzador pequeño) y en desarrollo de Neutron (lanzador mediano). También fabrica buses de satélites (Photon) y componentes de propulsión. Una de las empresas de lanzamiento más activas del mundo.' },
      { t:'BA',    c:'Boeing',             role:'Plataformas / Lanzamiento', color:'#00205b', desc:'Histórico contratista aeroespacial. Fabrica el cohete SLS para la NASA, satélites geoestacionarios y estructuras para la ISS y la futura Gateway lunar. Su división space enfrenta competencia de actores privados.' },
      { t:'NOC',   c:'Northrop Grumman',   role:'Plataformas / Lanzamiento', color:'#1a0050', desc:'Fabrica el vehículo Antares/Cygnus para resupply de la ISS, sólidos boosters para el SLS y múltiples plataformas de satélites militares. También produce el propulsor Castor y sistemas de defensa antimisiles.' },
      { t:'MDA',   c:'MDA Space',          role:'Plataformas / Robótica',   color:'#003a5a', desc:'Empresa canadiense que fabrica el icónico Canadarm (brazo robótico de la ISS), antenas de satélites SAR (RADARSAT) y subsistemas de satélites. Lidera el desarrollo del Canadarm3 para la estación Gateway lunar.' },
      { t:'YSS',   c:'York Space Systems', role:'Estructuras satelitales',  color:'#3a3a00', desc:'Fabricante de buses de satélites estandarizados de bajo costo para constelaciones LEO. Su plataforma S-CLASS busca reducir costos y tiempos de producción mediante manufactura en serie de estructuras satelitales.' },
      { t:'LMT',   c:'Lockheed Martin',    role:'Estructuras / Misiles',    color:'#0a2a4a', desc:'Principal contratista de defensa y espacio. Fabrica el A2100 (bus GEO), la sonda Orion para misiones lunares, satélites GPS, SBIRS y sistemas de misiles. Controla la joint venture ULA junto con Boeing.' },
      { t:'KTOS',  c:'Kratos Defense',     role:'Sistemas terrestres',      color:'#1a3a1a', desc:'Produce sistemas de control en tierra para satélites, drones de alta performance y electrónica de defensa. Su software de gestión de constelaciones y terminales de ground station es crítico para operaciones satelitales.' },
      { t:'FLY',   c:'Firefly Aerospace',  role:'Lanzadores / Lunar',       color:'#3a0000', desc:'Startup de lanzamiento con el cohete Alpha (LEO) y en desarrollo de Medium Launch Vehicle. También fabrica landers lunares (Blue Ghost) para la NASA bajo el programa CLPS y buses de satélites.' },
      { t:'VOYG',  c:'Voyager Space',      role:'Estaciones espaciales',    color:'#0f1a3a', desc:'Desarrolla Starlab, una estación espacial comercial en colaboración con Airbus, prevista como sucesora de la ISS. También integra sistemas y plataformas para misiones en órbita baja y exploración.' },
      { t:'LUNR',  c:'Intuitive Machines', role:'Landers lunares',          color:'#1f0f3a', desc:'Operador de landers lunares robóticos. Su IM-1 Nova-C fue el primer aterrizaje lunar privado de EE.UU. Provee servicios de transporte lunar para la NASA (CLPS) y desarrolla infraestructura en la superficie lunar.' },
      { t:'RTX',   c:'RTX Corp.',          role:'Plataformas / Aviónica',   color:'#0f2a1a', desc:'Holding de Raytheon, Collins Aerospace y Pratt & Whitney. Fabrica satélites militares, sistemas de misiles avanzados, aviónica para cohetes y motores para múltiples aplicaciones aeroespaciales y de defensa.' },
    ]
  },
  {
    id: 'comms', title: 'Operadores Satélites de Comunicaciones', icon: '📡',
    color: '#7c3aed', bg: 'rgba(124,58,237,0.08)', full: false,
    tickers: [
      { t:'GILT',  c:'Gilat Satellite',    role:'Ground systems',           color:'#003a5a', desc:'Proveedor de tecnología de redes satelitales: terminales VSAT, sistemas de banda ancha y soluciones de conectividad rural. Sus sistemas en tierra son clave para distribuir señal satelital a regiones remotas.' },
      { t:'VSAT',  c:'Viasat',             role:'Operador / Ground',        color:'#1a003a', desc:'Opera satélites de banda ancha de alta capacidad (ViaSat-3) y produce las terminales en tierra. Provee internet satelital para aviación, barcos, defensa y zonas sin cobertura terrestre.' },
      { t:'ASTS',  c:'AST SpaceMobile',    role:'Banda ancha directa a celular', color:'#003a1a', desc:'Pionero en conectividad directa satelite-a-smartphone sin hardware especial. Sus BlueWalker/BlueBird en LEO permiten conectar teléfonos móviles convencionales a internet desde el espacio.' },
      { t:'SESG-FR',c:'SES',              role:'Operador GEO/MEO',         color:'#1a1a00', desc:'Operador luxemburgués con flota en órbita GEO y MEO (O3b mPOWER). Provee servicios de TV, datos y conectividad de baja latencia para ISPs, aerolíneas y aplicaciones críticas de gobiernos.' },
      { t:'ETL-FR', c:'Eutelsat',          role:'Operador GEO/LEO',         color:'#3a0010', desc:'Operador europeo con flota GEO y acceso a OneWeb (constelación LEO). Provee conectividad de banda ancha, distribución de TV y servicios gubernamentales globales desde múltiples órbitas.' },
      { t:'IRDM',  c:'Iridium',            role:'Constelación LEO global',  color:'#003a3a', desc:'Opera la única constelación de 66 satélites con cobertura polar 100% de la Tierra. Provee comunicaciones de voz, datos y rastreo para sectores marítimo, aéreo, militares y respuesta a emergencias.' },
      { t:'AMZN',  c:'Amazon / Kuiper',    role:'Constelación LEO Kuiper',  color:'#001a1a', desc:'Project Kuiper es la apuesta de Amazon para lanzar +3,200 satélites en LEO y competir con Starlink. Iniciados los primeros lanzamientos en 2024, con servicios comerciales previstos para 2025-2026.' },
      { t:'GSAT',  c:'Globalstar',         role:'Operador LEO',             color:'#1a2a00', desc:'Opera satélites para comunicaciones de voz y datos en zonas remotas. Provee el servicio Emergency SOS de Apple iPhone, dando a millones de usuarios acceso a conectividad satelital de emergencia.' },
      { t:'TSAT',  c:'Telesat',            role:'Operador / Lightspeed LEO',color:'#2a1a00', desc:'Operador canadiense con flota GEO y en desarrollo de Telesat Lightspeed, constelación LEO de baja latencia para empresas y gobiernos, con foco en conectividad de alta calidad para aplicaciones críticas.' },
    ]
  },
  {
    id: 'earth', title: 'Observación Terrestre', icon: '🌍',
    color: '#16a34a', bg: 'rgba(22,163,74,0.1)', full: false,
    tickers: [
      { t:'PL',    c:'Planet Labs',        role:'Constelación EO',          color:'#005a1a', desc:'Opera la mayor constelación de satélites de observación terrestre (~200 Doves). Captura imágenes de toda la superficie terrestre diariamente, vendiendo datos a gobiernos, agricultores, analistas de mercado e inteligencia.' },
      { t:'BKSY',  c:'BlackSky Technology',role:'EO / Analítica geoespacial',color:'#0f1a4a', desc:'Opera satélites de observación de alta revisita para monitoreo en tiempo casi real de instalaciones críticas, puertos y actividad militar. Combina imágenes satelitales con IA para entregar inteligencia geoespacial.' },
      { t:'SPIR',  c:'Spire Global',       role:'EO / Datos atmosféricos',  color:'#1a3a00', desc:'Opera constelación de ~100 nanosatélites que colectan datos de radio occultation para pronóstico meteorológico, rastreo AIS de barcos, ADS-B de aviones y datos de ionosfera para clientes globales.' },
    ]
  },
];

function renderGrid() {
  const grid = document.getElementById('grid');
  CATEGORIES.forEach(cat => {
    const sec = document.createElement('div');
    sec.className = 'category-section' + (cat.full ? ' full-width' : '');
    sec.innerHTML = `
      <div class="cat-header">
        <div class="cat-icon" style="background:${cat.bg};">${cat.icon}</div>
        <div class="cat-title" style="color:${cat.color};">${cat.title}</div>
        <div class="cat-count">${cat.tickers.length} nombres</div>
      </div>
      <div class="ticker-grid">
        ${cat.tickers.map(tk => `
          <div class="ticker-chip" style="--chip-accent:${cat.color};" onclick="openModal('${tk.t}','${tk.c.replace(/'/g,"\\'")}','${tk.role.replace(/'/g,"\\'")}','${tk.desc.replace(/'/g,"\\'")}','${cat.title}','${cat.color}','${cat.bg}','${tk.color}')">
            <div class="logo-box" style="background:${tk.color};">${tk.t.length > 4 ? tk.t.substring(0,4) : tk.t}</div>
            <div>
              <div class="ticker-label">${tk.t}</div>
              <div class="ticker-sub">${tk.role}</div>
            </div>
          </div>
        `).join('')}
      </div>
    `;
    grid.appendChild(sec);
  });
}

function openModal(ticker, company, role, desc, catTitle, catColor, catBg, logoColor) {
  document.getElementById('modalLogo').textContent = ticker.length > 4 ? ticker.substring(0,4) : ticker;
  document.getElementById('modalLogo').style.background = logoColor;
  document.getElementById('modalTicker').textContent = ticker;
  document.getElementById('modalCompany').textContent = company;
  document.getElementById('modalRole').textContent = '📌 ' + role;
  document.getElementById('modalDesc').textContent = desc;
  const badge = document.getElementById('modalBadge');
  badge.textContent = catTitle;
  badge.style.background = catBg;
  badge.style.color = catColor;
  badge.style.border = '1px solid ' + catColor + '44';
  document.getElementById('modalOverlay').classList.add('active');
}

function closeModal(e) {
  if (e.target === document.getElementById('modalOverlay')) closeModalDirect();
}

function closeModalDirect() {
  document.getElementById('modalOverlay').classList.remove('active');
}

document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModalDirect(); });

renderGrid();
</script>

</body>
</html>

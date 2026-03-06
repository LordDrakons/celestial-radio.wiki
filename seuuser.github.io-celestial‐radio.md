Welcome to the celestial-radio wiki!
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>✨ Celestial Radio TV Web - A Rádio do Céu na Terra</title>
    <meta name="description" content="Celestial Radio TV Web - Música 24h, programação especial, ao vivo pela internet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800;900&family=Poppins:wght@300;400;500;600;700;800&family=Montserrat:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    
    <style>
/* =============================================
   ✨ CELESTIAL RADIO TV WEB - CSS COMPLETO 3D
   ============================================= */

* { margin: 0; padding: 0; box-sizing: border-box; }

:root {
    --celestial-1: #7B2FBE;
    --celestial-2: #3B82F6;
    --celestial-3: #06B6D4;
    --celestial-4: #8B5CF6;
    --gold: #FFD700;
    --gold-light: #FFED4A;
    --neon-pink: #FF006E;
    --neon-blue: #00D4FF;
    --neon-purple: #B24BF3;
    --dark-bg: #030014;
    --dark-card: #0A0A1A;
    --dark-surface: #111127;
    --glass: rgba(255, 255, 255, 0.03);
    --glass-border: rgba(255, 255, 255, 0.08);
    --text-primary: #FFFFFF;
    --text-secondary: rgba(255, 255, 255, 0.6);
    --gradient-main: linear-gradient(135deg, #7B2FBE, #3B82F6, #06B6D4);
    --gradient-gold: linear-gradient(135deg, #FFD700, #FF8C00, #FFD700);
    --gradient-neon: linear-gradient(135deg, #FF006E, #B24BF3, #00D4FF);
    --shadow-glow: 0 0 40px rgba(123, 47, 190, 0.3);
    --shadow-gold: 0 0 30px rgba(255, 215, 0, 0.3);
}

body {
    font-family: 'Poppins', sans-serif;
    background: var(--dark-bg);
    color: var(--text-primary);
    overflow-x: hidden;
    scroll-behavior: smooth;
}

/* Scrollbar */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: var(--dark-bg); }
::-webkit-scrollbar-thumb { background: var(--celestial-1); border-radius: 3px; }

::selection { background: var(--celestial-1); color: white; }

a { text-decoration: none; color: inherit; }
.container { max-width: 1300px; margin: 0 auto; padding: 0 20px; }

/* ===== STARS BACKGROUND ===== */
.stars-bg {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    z-index: 0;
    pointer-events: none;
    overflow: hidden;
}

.stars-bg .star {
    position: absolute;
    background: white;
    border-radius: 50%;
    animation: twinkle var(--duration) ease-in-out infinite;
}

@keyframes twinkle {
    0%, 100% { opacity: 0.2; transform: scale(0.8); }
    50% { opacity: 1; transform: scale(1.2); }
}

/* ===== NEBULA EFFECTS ===== */
.nebula {
    position: fixed;
    border-radius: 50%;
    filter: blur(80px);
    z-index: 0;
    pointer-events: none;
    animation: nebula-float 20s ease-in-out infinite;
}

.nebula-1 {
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(123, 47, 190, 0.15), transparent);
    top: -200px; right: -200px;
}

.nebula-2 {
    width: 500px; height: 500px;
    background: radial-gradient(circle, rgba(59, 130, 246, 0.1), transparent);
    bottom: -200px; left: -200px;
    animation-delay: -10s;
}

.nebula-3 {
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(6, 182, 212, 0.08), transparent);
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    animation-delay: -5s;
}

@keyframes nebula-float {
    0%, 100% { transform: translate(0, 0) scale(1); }
    33% { transform: translate(30px, -20px) scale(1.1); }
    66% { transform: translate(-20px, 30px) scale(0.95); }
}

/* ===== HEADER ===== */
.header {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 1000;
    padding: 12px 0;
    transition: all 0.4s ease;
    background: rgba(3, 0, 20, 0.6);
    backdrop-filter: blur(30px);
    -webkit-backdrop-filter: blur(30px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.header.scrolled {
    padding: 8px 0;
    background: rgba(3, 0, 20, 0.95);
    box-shadow: 0 5px 30px rgba(0, 0, 0, 0.5);
}

.header .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo-area {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo-icon {
    width: 55px; height: 55px;
    border-radius: 15px;
    background: var(--gradient-main);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
    position: relative;
    box-shadow: var(--shadow-glow);
    animation: logo-pulse 3s ease-in-out infinite;
    transform: perspective(500px) rotateY(-5deg);
}

@keyframes logo-pulse {
    0%, 100% { box-shadow: 0 0 20px rgba(123, 47, 190, 0.4); }
    50% { box-shadow: 0 0 40px rgba(123, 47, 190, 0.7), 0 0 80px rgba(59, 130, 246, 0.3); }
}

.logo-text h1 {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.1rem;
    font-weight: 800;
    background: var(--gradient-main);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1.2;
    letter-spacing: 2px;
}

.logo-text span {
    font-size: 0.6rem;
    color: var(--gold);
    letter-spacing: 4px;
    text-transform: uppercase;
    font-weight: 600;
}

.nav { display: flex; gap: 8px; }

.nav a {
    padding: 8px 18px;
    border-radius: 25px;
    font-size: 0.85rem;
    font-weight: 500;
    color: var(--text-secondary);
    transition: all 0.3s;
    position: relative;
}

.nav a:hover, .nav a.active {
    color: white;
    background: rgba(123, 47, 190, 0.2);
}

.nav a.active::after {
    content: '';
    position: absolute;
    bottom: -2px;
    left: 50%; transform: translateX(-50%);
    width: 20px; height: 3px;
    background: var(--gradient-main);
    border-radius: 2px;
}

.menu-toggle {
    display: none;
    font-size: 1.5rem;
    cursor: pointer;
    color: white;
    background: none; border: none;
    padding: 5px;
}

/* ===== HERO 3D ===== */
.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    position: relative;
    z-index: 1;
    padding: 120px 20px 80px;
    perspective: 1000px;
}

.hero-content {
    max-width: 900px;
    animation: hero-appear 1.5s ease-out;
}

@keyframes hero-appear {
    from { opacity: 0; transform: translateY(50px) scale(0.95); }
    to { opacity: 1; transform: translateY(0) scale(1); }
}

.hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 20px;
    border-radius: 50px;
    background: rgba(255, 215, 0, 0.1);
    border: 1px solid rgba(255, 215, 0, 0.3);
    color: var(--gold);
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 30px;
    animation: badge-glow 2s ease-in-out infinite;
}

@keyframes badge-glow {
    0%, 100% { box-shadow: 0 0 10px rgba(255, 215, 0, 0.1); }
    50% { box-shadow: 0 0 25px rgba(255, 215, 0, 0.2); }
}

.hero-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 4.5rem;
    font-weight: 900;
    line-height: 1.1;
    margin-bottom: 15px;
    letter-spacing: 3px;
}

.hero-title .gradient-text {
    background: var(--gradient-main);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    display: block;
}

.hero-title .gold-text {
    background: var(--gradient-gold);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    font-size: 2rem;
    display: block;
    margin-top: 10px;
    letter-spacing: 8px;
}

.hero-subtitle {
    font-size: 1.2rem;
    color: var(--text-secondary);
    margin-bottom: 40px;
    max-width: 600px;
    margin-left: auto;
    margin-right: auto;
    line-height: 1.8;
}

.hero-stats {
    display: flex;
    justify-content: center;
    gap: 40px;
    margin-bottom: 40px;
    flex-wrap: wrap;
}

.hero-stat {
    text-align: center;
    padding: 20px 30px;
    border-radius: 20px;
    background: var(--glass);
    border: 1px solid var(--glass-border);
    backdrop-filter: blur(10px);
    min-width: 140px;
    transition: all 0.3s;
    transform: perspective(500px) rotateX(2deg);
}

.hero-stat:hover {
    transform: perspective(500px) rotateX(0deg) translateY(-5px);
    border-color: var(--celestial-1);
    box-shadow: var(--shadow-glow);
}

.hero-stat .stat-number {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.8rem;
    font-weight: 800;
    background: var(--gradient-main);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

.hero-stat .stat-label {
    font-size: 0.75rem;
    color: var(--text-secondary);
    margin-top: 5px;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.hero-buttons {
    display: flex;
    gap: 15px;
    justify-content: center;
    flex-wrap: wrap;
}

.btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 16px 40px;
    border-radius: 50px;
    background: var(--gradient-main);
    color: white;
    font-family: 'Poppins', sans-serif;
    font-size: 1rem;
    font-weight: 600;
    border: none;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 5px 30px rgba(123, 47, 190, 0.4);
    position: relative;
    overflow: hidden;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.btn-primary::before {
    content: '';
    position: absolute;
    top: 0; left: -100%;
    width: 100%; height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
    transition: left 0.5s;
}

.btn-primary:hover::before { left: 100%; }

.btn-primary:hover {
    transform: translateY(-3px) scale(1.02);
    box-shadow: 0 10px 40px rgba(123, 47, 190, 0.6);
}

.btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 16px 40px;
    border-radius: 50px;
    background: transparent;
    color: white;
    font-family: 'Poppins', sans-serif;
    font-size: 1rem;
    font-weight: 600;
    border: 2px solid rgba(255, 255, 255, 0.2);
    cursor: pointer;
    transition: all 0.3s;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.btn-secondary:hover {
    border-color: var(--celestial-1);
    background: rgba(123, 47, 190, 0.1);
    transform: translateY(-3px);
}

/* ===== 3D ORB ===== */
.hero-3d-orb {
    position: absolute;
    width: 300px; height: 300px;
    right: 5%;
    top: 50%;
    transform: translateY(-50%);
    z-index: -1;
    opacity: 0.6;
}

.orb-sphere {
    width: 100%; height: 100%;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, 
        rgba(123, 47, 190, 0.6), 
        rgba(59, 130, 246, 0.4), 
        rgba(6, 182, 212, 0.2), 
        transparent);
    box-shadow: 
        inset 0 0 60px rgba(123, 47, 190, 0.3),
        0 0 80px rgba(123, 47, 190, 0.2),
        0 0 120px rgba(59, 130, 246, 0.1);
    animation: orb-rotate 15s linear infinite;
    position: relative;
}

.orb-ring {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%) rotateX(75deg);
    width: 350px; height: 350px;
    border: 2px solid rgba(123, 47, 190, 0.3);
    border-radius: 50%;
    animation: ring-spin 10s linear infinite;
}

.orb-ring-2 {
    animation: ring-spin 15s linear infinite reverse;
    width: 400px; height: 400px;
    border-color: rgba(59, 130, 246, 0.2);
    transform: translate(-50%, -50%) rotateX(75deg) rotateZ(45deg);
}

@keyframes orb-rotate {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

@keyframes ring-spin {
    from { transform: translate(-50%, -50%) rotateX(75deg) rotateZ(0deg); }
    to { transform: translate(-50%, -50%) rotateX(75deg) rotateZ(360deg); }
}

/* ===== PLAYER SECTION ===== */
.player-section {
    position: relative;
    z-index: 10;
    margin-top: -60px;
    padding-bottom: 40px;
}

.player-card {
    background: linear-gradient(145deg, rgba(10, 10, 30, 0.9), rgba(20, 10, 40, 0.95));
    border: 1px solid var(--glass-border);
    border-radius: 30px;
    padding: 40px;
    backdrop-filter: blur(30px);
    box-shadow: 0 25px 80px rgba(0, 0, 0, 0.5);
    position: relative;
    overflow: hidden;
    transform: perspective(1000px) rotateX(1deg);
    transition: transform 0.5s;
}

.player-card:hover {
    transform: perspective(1000px) rotateX(0deg);
}

.player-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--gradient-main);
}

.player-card::after {
    content: '';
    position: absolute;
    top: -50%; right: -50%;
    width: 100%; height: 100%;
    background: radial-gradient(circle, rgba(123, 47, 190, 0.05), transparent);
    pointer-events: none;
}

.player-layout {
    display: flex;
    align-items: center;
    gap: 30px;
    position: relative;
    z-index: 2;
}

.album-art-3d {
    width: 140px; height: 140px;
    border-radius: 25px;
    background: var(--gradient-main);
    display: flex; align-items: center; justify-content: center;
    font-size: 3.5rem;
    flex-shrink: 0;
    position: relative;
    transform: perspective(500px) rotateY(-10deg) rotateX(5deg);
    box-shadow: 
        -10px 10px 30px rgba(0, 0, 0, 0.4),
        0 0 40px rgba(123, 47, 190, 0.3);
    transition: transform 0.5s;
    animation: art-float 4s ease-in-out infinite;
}

.album-art-3d.playing {
    animation: art-float 4s ease-in-out infinite, art-spin 8s linear infinite;
}

@keyframes art-float {
    0%, 100% { transform: perspective(500px) rotateY(-10deg) rotateX(5deg) translateY(0); }
    50% { transform: perspective(500px) rotateY(-5deg) rotateX(2deg) translateY(-10px); }
}

@keyframes art-spin {
    from { border-radius: 25px; }
    25% { border-radius: 35px; }
    50% { border-radius: 50%; }
    75% { border-radius: 35px; }
    to { border-radius: 25px; }
}

.album-art-3d .glow-ring {
    position: absolute;
    width: 110%; height: 110%;
    border: 2px solid rgba(123, 47, 190, 0.4);
    border-radius: inherit;
    animation: glow-pulse 2s ease-in-out infinite;
}

@keyframes glow-pulse {
    0%, 100% { transform: scale(1); opacity: 0.5; }
    50% { transform: scale(1.1); opacity: 0; }
}

.track-details { flex: 1; }

.live-indicator {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 5px 15px;
    border-radius: 20px;
    background: rgba(255, 0, 0, 0.15);
    border: 1px solid rgba(255, 0, 0, 0.3);
    margin-bottom: 12px;
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 2px;
    font-weight: 700;
    color: #ff4444;
}

.live-dot {
    width: 8px; height: 8px;
    background: #ff4444;
    border-radius: 50%;
    animation: blink 1s infinite;
}

@keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
}

.track-title {
    font-family: 'Montserrat', sans-serif;
    font-size: 1.8rem;
    font-weight: 800;
    color: white;
    margin-bottom: 5px;
}

.track-artist {
    font-size: 1rem;
    color: var(--text-secondary);
    margin-bottom: 5px;
}

.track-program {
    font-size: 0.8rem;
    color: var(--neon-blue);
    font-weight: 600;
}

.player-controls {
    display: flex;
    align-items: center;
    gap: 25px;
    flex-shrink: 0;
}

.play-btn {
    width: 75px; height: 75px;
    border-radius: 50%;
    border: none;
    background: var(--gradient-main);
    color: white;
    font-size: 1.6rem;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 5px 30px rgba(123, 47, 190, 0.5);
    display: flex; align-items: center; justify-content: center;
    position: relative;
}

.play-btn::before {
    content: '';
    position: absolute;
    width: 100%; height: 100%;
    border-radius: 50%;
    border: 2px solid rgba(123, 47, 190, 0.5);
    animation: play-ring 2s ease-in-out infinite;
    opacity: 0;
}

.play-btn.active::before { opacity: 1; }

@keyframes play-ring {
    0% { transform: scale(1); opacity: 0.5; }
    100% { transform: scale(1.5); opacity: 0; }
}

.play-btn:hover {
    transform: scale(1.1);
    box-shadow: 0 10px 50px rgba(123, 47, 190, 0.7);
}

.volume-area {
    display: flex;
    align-items: center;
    gap: 10px;
}

.volume-area i { color: var(--celestial-2); cursor: pointer; font-size: 1.1rem; }

.volume-slider {
    -webkit-appearance: none;
    width: 120px; height: 5px;
    border-radius: 3px;
    background: rgba(255, 255, 255, 0.1);
    outline: none;
}

.volume-slider::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 16px; height: 16px;
    border-radius: 50%;
    background: var(--celestial-2);
    cursor: pointer;
    box-shadow: 0 0 10px rgba(59, 130, 246, 0.5);
}

.vol-value {
    font-size: 0.75rem;
    color: var(--text-secondary);
    min-width: 30px;
}

/* EQUALIZER 3D */
.equalizer-3d {
    display: flex;
    align-items: flex-end;
    gap: 3px;
    height: 50px;
    position: absolute;
    right: 40px; bottom: 40px;
    opacity: 0.4;
    transition: opacity 0.3s;
    transform: perspective(300px) rotateX(10deg);
}

.equalizer-3d.active { opacity: 1; }

.eq-bar {
    width: 4px;
    border-radius: 2px;
    background: var(--gradient-main);
    animation: eq-dance 0.8s ease-in-out infinite paused;
}

.equalizer-3d.active .eq-bar { animation-play-state: running; }

@keyframes eq-dance {
    0%, 100% { height: 5px; }
    25% { height: 35px; }
    50% { height: 15px; }
    75% { height: 28px; }
}

/* ===== SECTIONS GLOBAL ===== */
.section {
    padding: 100px 0;
    position: relative;
    z-index: 1;
}

.section-header {
    text-align: center;
    margin-bottom: 60px;
}

.section-badge {
    display: inline-block;
    padding: 6px 20px;
    border-radius: 50px;
    background: rgba(123, 47, 190, 0.1);
    border: 1px solid rgba(123, 47, 190, 0.3);
    color: var(--celestial-4);
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 15px;
}

.section-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 2.5rem;
    font-weight: 800;
    margin-bottom: 10px;
    background: var(--gradient-main);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

.section-subtitle {
    color: var(--text-secondary);
    font-size: 1rem;
    max-width: 500px;
    margin: 0 auto;
}

/* ===== CARDS 3D ===== */
.card-3d {
    background: linear-gradient(145deg, rgba(15, 15, 35, 0.8), rgba(10, 10, 25, 0.9));
    border: 1px solid var(--glass-border);
    border-radius: 24px;
    padding: 30px;
    transition: all 0.4s ease;
    position: relative;
    overflow: hidden;
    transform: perspective(800px) rotateX(2deg) rotateY(0deg);
}

.card-3d:hover {
    transform: perspective(800px) rotateX(0deg) rotateY(-2deg) translateY(-10px);
    border-color: var(--celestial-1);
    box-shadow: var(--shadow-glow);
}

.card-3d::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: var(--gradient-main);
    opacity: 0;
    transition: opacity 0.3s;
}

.card-3d:hover::before { opacity: 1; }

/* ===== PROGRAMAÇÃO ===== */
.programacao-section { background: transparent; }

.programacao-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 20px;
}

.programa-time {
    font-family: 'Orbitron', sans-serif;
    font-size: 0.85rem;
    font-weight: 700;
    padding: 6px 16px;
    border-radius: 20px;
    background: var(--gradient-main);
    display: inline-block;
    margin-bottom: 15px;
}

.programa-name {
    font-family: 'Montserrat', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    color: white;
    margin-bottom: 8px;
}

.programa-desc {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 12px;
    line-height: 1.6;
}

.programa-host {
    display: flex;
    align-items: center;
    gap: 8px;
    color: var(--neon-blue);
    font-size: 0.85rem;
    font-weight: 600;
}

.programa-live {
    position: absolute;
    top: 15px; right: 15px;
    padding: 4px 12px;
    border-radius: 20px;
    background: rgba(255, 0, 0, 0.15);
    border: 1px solid rgba(255, 0, 0, 0.3);
    color: #ff4444;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 1px;
    animation: blink 2s infinite;
}

/* ===== LOCUTORES ===== */
.locutores-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 25px;
}

.locutor-card {
    text-align: center;
    padding: 40px 20px;
}

.locutor-avatar {
    width: 100px; height: 100px;
    border-radius: 50%;
    background: var(--gradient-main);
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 20px;
    font-size: 2.5rem;
    box-shadow: 0 10px 30px rgba(123, 47, 190, 0.3);
    position: relative;
    transform: perspective(500px) rotateX(5deg);
}

.locutor-avatar::after {
    content: '';
    position: absolute;
    width: 110%; height: 110%;
    border-radius: 50%;
    border: 2px solid rgba(123, 47, 190, 0.3);
    animation: glow-pulse 3s ease-in-out infinite;
}

.locutor-name {
    font-family: 'Montserrat', sans-serif;
    font-weight: 700;
    color: white;
    font-size: 1.1rem;
    margin-bottom: 5px;
}

.locutor-role {
    color: var(--text-secondary);
    font-size: 0.8rem;
    margin-bottom: 15px;
}

.locutor-social {
    display: flex;
    justify-content: center;
    gap: 8px;
}

.locutor-social a {
    width: 35px; height: 35px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid var(--glass-border);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.85rem;
    transition: all 0.3s;
}

.locutor-social a:hover {
    background: var(--celestial-1);
    border-color: var(--celestial-1);
    transform: translateY(-3px);
}

/* ===== PEDIDOS ===== */
.pedido-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
}

.form-group { margin-bottom: 15px; }

.form-group label {
    display: block;
    font-size: 0.8rem;
    color: var(--text-secondary);
    margin-bottom: 8px;
    font-weight: 500;
}

.form-group label i { color: var(--celestial-2); margin-right: 5px; }

.form-input {
    width: 100%;
    padding: 14px 18px;
    border: 1px solid var(--glass-border);
    border-radius: 14px;
    background: rgba(255, 255, 255, 0.03);
    color: white;
    font-family: 'Poppins', sans-serif;
    font-size: 0.9rem;
    outline: none;
    transition: border-color 0.3s, box-shadow 0.3s;
}

.form-input:focus {
    border-color: var(--celestial-1);
    box-shadow: 0 0 20px rgba(123, 47, 190, 0.15);
}

.form-input::placeholder { color: rgba(255, 255, 255, 0.2); }

textarea.form-input { resize: vertical; min-height: 80px; }

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}

.submit-btn {
    width: 100%;
    padding: 16px;
    border: none;
    border-radius: 14px;
    background: var(--gradient-main);
    color: white;
    font-family: 'Poppins', sans-serif;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 5px 25px rgba(123, 47, 190, 0.3);
    text-transform: uppercase;
    letter-spacing: 1px;
}

.submit-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 40px rgba(123, 47, 190, 0.5);
}

.pedidos-lista { max-height: 450px; overflow-y: auto; }

.pedido-item {
    padding: 15px;
    border-bottom: 1px solid var(--glass-border);
    transition: background 0.3s;
}

.pedido-item:hover { background: rgba(255, 255, 255, 0.02); }

.pedido-item strong { color: var(--neon-blue); font-size: 0.9rem; }
.pedido-item p { color: white; margin: 5px 0; font-size: 0.9rem; }
.pedido-item small { color: var(--text-secondary); font-style: italic; font-size: 0.8rem; }

/* ===== TOP MÚSICAS ===== */
.top-list { max-width: 750px; margin: 0 auto; }

.top-item {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 18px 25px;
    margin-bottom: 10px;
    border-radius: 16px;
    background: var(--glass);
    border: 1px solid var(--glass-border);
    transition: all 0.3s;
    transform: perspective(600px) rotateX(1deg);
}

.top-item:hover {
    transform: perspective(600px) rotateX(0deg) translateX(15px);
    border-color: var(--celestial-1);
    box-shadow: var(--shadow-glow);
}

.top-rank {
    width: 45px; height: 45px;
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Orbitron', sans-serif;
    font-weight: 900;
    font-size: 1.1rem;
    color: white;
    flex-shrink: 0;
}

.top-item:nth-child(1) .top-rank { background: linear-gradient(135deg, #FFD700, #FF8C00); }
.top-item:nth-child(2) .top-rank { background: linear-gradient(135deg, #C0C0C0, #888); }
.top-item:nth-child(3) .top-rank { background: linear-gradient(135deg, #CD7F32, #8B4513); }
.top-item:nth-child(n+4) .top-rank { background: var(--gradient-main); }

.top-info { flex: 1; }
.top-info strong { display: block; color: white; font-size: 1rem; }
.top-info span { color: var(--text-secondary); font-size: 0.85rem; }

.top-bar {
    width: 150px; height: 5px;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 3px;
    overflow: hidden;
}

.top-fill {
    height: 100%;
    background: var(--gradient-main);
    border-radius: 3px;
}

/* ===== STATS ===== */
.stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 25px;
}

.stat-card {
    text-align: center;
    padding: 40px 20px;
}

.stat-icon {
    width: 70px; height: 70px;
    border-radius: 20px;
    background: var(--gradient-main);
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 20px;
    font-size: 1.8rem;
    box-shadow: 0 10px 30px rgba(123, 47, 190, 0.3);
    transform: perspective(400px) rotateX(5deg);
}

.stat-number {
    font-family: 'Orbitron', sans-serif;
    font-size: 2.2rem;
    font-weight: 800;
    background: var(--gradient-main);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 5px;
}

.stat-label {
    color: var(--text-secondary);
    font-size: 0.85rem;
}

/* ===== CONTATO ===== */
.contato-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
}

.contato-item {
    display: flex;
    align-items: center;
    gap: 15px;
    margin-bottom: 25px;
}

.contato-icon {
    width: 50px; height: 50px;
    border-radius: 15px;
    background: var(--gradient-main);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem;
    flex-shrink: 0;
}

.contato-item h4 { color: white; font-size: 0.95rem; margin-bottom: 3px; }
.contato-item p { color: var(--text-secondary); font-size: 0.85rem; }

.social-grid {
    display: flex;
    gap: 12px;
    margin-top: 25px;
    flex-wrap: wrap;
}

.social-link {
    width: 50px; height: 50px;
    border-radius: 15px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem;
    color: white;
    transition: all 0.3s;
    transform: perspective(400px) rotateX(5deg);
}

.social-link:hover {
    transform: perspective(400px) rotateX(0deg) translateY(-5px);
}

.social-link.fb { background: #1877F2; }
.social-link.ig { background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888); }
.social-link.tw { background: #000; border: 1px solid rgba(255,255,255,0.2); }
.social-link.yt { background: #FF0000; }
.social-link.tt { background: #000; border: 1px solid rgba(255,255,255,0.2); }
.social-link.wa { background: #25D366; }

/* ===== CHAT ===== */
.chat-widget {
    position: fixed;
    bottom: 80px; right: 20px;
    width: 360px;
    z-index: 999;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
    border: 1px solid var(--glass-border);
}

.chat-head {
    background: var(--gradient-main);
    padding: 15px 20px;
    display: flex; align-items: center; gap: 10px;
    cursor: pointer;
    font-weight: 600;
}

.chat-head .chat-status { margin-left: auto; font-size: 0.7rem; display: flex; align-items: center; gap: 5px; }

.chat-content {
    background: rgba(5, 0, 15, 0.98);
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s ease;
}

.chat-content.open { max-height: 400px; }

.chat-msgs {
    height: 250px;
    overflow-y: auto;
    padding: 15px;
}

.chat-msg-bubble {
    margin-bottom: 12px;
    padding: 10px 15px;
    border-radius: 12px;
    background: rgba(255, 255, 255, 0.03);
    font-size: 0.85rem;
}

.chat-msg-bubble .sender {
    color: var(--neon-blue);
    font-weight: 600;
    font-size: 0.75rem;
    display: block;
    margin-bottom: 3px;
}

.chat-msg-bubble.sys {
    background: rgba(123, 47, 190, 0.1);
    text-align: center;
    color: var(--celestial-4);
    font-size: 0.8rem;
}

.chat-inputs {
    padding: 10px 15px;
    border-top: 1px solid var(--glass-border);
}

.chat-inputs input {
    width: 100%;
    padding: 10px;
    border: 1px solid var(--glass-border);
    border-radius: 10px;
    background: rgba(255, 255, 255, 0.03);
    color: white;
    font-family: 'Poppins', sans-serif;
    font-size: 0.8rem;
    outline: none;
    margin-bottom: 8px;
}

.chat-send-row {
    display: flex;
    gap: 8px;
}

.chat-send-row input { flex: 1; margin-bottom: 0; }

.chat-send-btn {
    width: 42px; height: 42px;
    border: none;
    border-radius: 10px;
    background: var(--gradient-main);
    color: white;
    cursor: pointer;
    transition: transform 0.2s;
    display: flex; align-items: center; justify-content: center;
}

.chat-send-btn:hover { transform: scale(1.05); }

/* ===== FOOTER ===== */
.footer {
    position: relative;
    z-index: 1;
    border-top: 1px solid var(--glass-border);
    padding: 60px 0 20px;
    background: rgba(3, 0, 15, 0.8);
}

.footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 40px;
    margin-bottom: 40px;
}

.footer-col h4 {
    font-family: 'Montserrat', sans-serif;
    color: white;
    margin-bottom: 20px;
    font-size: 1rem;
}

.footer-col p { color: var(--text-secondary); line-height: 1.8; font-size: 0.9rem; }

.footer-col a {
    display: block;
    color: var(--text-secondary);
    margin-bottom: 10px;
    font-size: 0.9rem;
    transition: color 0.3s;
}

.footer-col a:hover { color: var(--celestial-2); }

.footer-bottom {
    text-align: center;
    padding-top: 20px;
    border-top: 1px solid var(--glass-border);
    color: rgba(255, 255, 255, 0.3);
    font-size: 0.8rem;
}

/* ===== MINI PLAYER ===== */
.mini-player {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    background: rgba(5, 0, 15, 0.98);
    backdrop-filter: blur(30px);
    border-top: 1px solid var(--glass-border);
    padding: 10px 20px;
    display: flex; align-items: center; justify-content: space-between;
    z-index: 1001;
}

.mini-info {
    display: flex; align-items: center; gap: 10px;
    font-size: 0.85rem;
}

.mini-btn {
    width: 40px; height: 40px;
    border-radius: 50%;
    border: none;
    background: var(--gradient-main);
    color: white;
    font-size: 1rem;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
    .footer-grid { grid-template-columns: 1fr 1fr; }
    .hero-3d-orb { display: none; }
}

@media (max-width: 768px) {
    .nav { 
        display: none;
        position: absolute;
        top: 80px; left: 0; right: 0;
        background: rgba(5, 0, 15, 0.98);
        flex-direction: column;
        padding: 20px;
        gap: 5px;
        border-bottom: 1px solid var(--glass-border);
    }
    .nav.active { display: flex; }
    .menu-toggle { display: block; }
    .hero-title { font-size: 2.5rem; }
    .hero-title .gold-text { font-size: 1.2rem; }
    .player-layout { flex-direction: column; text-align: center; }
    .player-controls { justify-content: center; flex-wrap: wrap; }
    .equalizer-3d { display: none; }
    .programacao-grid { grid-template-columns: 1fr; }
    .locutores-grid { grid-template-columns: repeat(2, 1fr); }
    .pedido-grid, .contato-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
    .chat-widget { width: calc(100% - 40px); right: 20px; }
    .hero-stats { gap: 15px; }
    .hero-stat { min-width: 120px; padding: 15px 20px; }
    .footer-grid { grid-template-columns: 1fr; }
    .top-bar { display: none; }
}

@media (max-width: 480px) {
    .hero-title { font-size: 2rem; }
    .section-title { font-size: 1.8rem; }
    .player-card { padding: 25px 20px; }
    .album-art-3d { width: 100px; height: 100px; font-size: 2.5rem; }
    .track-title { font-size: 1.3rem; }
    .stats-grid { grid-template-columns: 1fr 1fr; }
    .locutores-grid { grid-template-columns: 1fr; }
}
    </style>
</head>
<body>

<!-- BACKGROUND EFFECTS -->
<div class="stars-bg" id="starsBg"></div>
<div class="nebula nebula-1"></div>
<div class="nebula nebula-2"></div>
<div class="nebula nebula-3"></div>

<!-- HEADER -->
<header class="header" id="header">
    <div class="container">
        <div class="logo-area">
            <div class="logo-icon">✨</div>
            <div class="logo-text">
                <h1>CELESTIAL</h1>
                <span>RADIO TV WEB</span>
            </div>
        </div>
        <nav class="nav" id="nav">
            <a href="#home" class="active">Início</a>
            <a href="#player">Player</a>
            <a href="#programacao">Programação</a>
            <a href="#locutores">Locutores</a>
            <a href="#top">Top 10</a>
            <a href="#pedidos">Pedidos</a>
            <a href="#contato">Contato</a>
        </nav>
        <button class="menu-toggle" id="menuToggle">
            <i class="fas fa-bars"></i>
        </button>
    </div>
</header>

<!-- HERO -->
<section class="hero" id="home">
    <div class="hero-content">
        <div class="hero-badge">
            <i class="fas fa-satellite-dish"></i>
            TRANSMITINDO AO VIVO 24H
        </div>
        <h2 class="hero-title">
            <span class="gradient-text">CELESTIAL</span>
            <span class="gold-text">RADIO TV WEB</span>
        </h2>
        <p class="hero-subtitle">
            🌟 A Rádio do C��u na Terra! Conectando corações através da música, 
            24 horas por dia, 7 dias por semana. Os maiores sucessos de todas as décadas!
        </p>
        <div class="hero-stats">
            <div class="hero-stat">
                <div class="stat-number" id="heroOuvintes">2.847</div>
                <div class="stat-label">Ouvintes Online</div>
            </div>
            <div class="hero-stat">
                <div class="stat-number">1.000+</div>
                <div class="stat-label">Músicas no Acervo</div>
            </div>
            <div class="hero-stat">
                <div class="stat-number">24/7</div>
                <div class="stat-label">No Ar</div>
            </div>
            <div class="hero-stat">
                <div class="stat-number">50K+</div>
                <div class="stat-label">Seguidores</div>
            </div>
        </div>
        <div class="hero-buttons">
            <button class="btn-primary" onclick="togglePlay()">
                <i class="fas fa-play"></i> OUVIR AGORA
            </button>
            <a href="#programacao" class="btn-secondary">
                <i class="fas fa-calendar"></i> PROGRAMAÇÃO
            </a>
        </div>
    </div>
    <div class="hero-3d-orb">
        <div class="orb-sphere"></div>
        <div class="orb-ring"></div>
        <div class="orb-ring orb-ring-2"></div>
    </div>
</section>

<!-- PLAYER -->
<section class="player-section" id="player">
    <div class="container">
        <div class="player-card">
            <div class="player-layout">
                <div class="album-art-3d" id="albumArt">
                    ✨
                    <div class="glow-ring"></div>
                </div>
                <div class="track-details">
                    <div class="live-indicator">
                        <span class="live-dot"></span> AO VIVO
                    </div>
                    <div class="track-title" id="trackTitle">Celestial Radio TV Web</div>
                    <div class="track-artist" id="trackArtist">Conectando corações...</div>
                    <div class="track-program" id="trackProgram">🌟 Programa Principal</div>
                </div>
                <div class="player-controls">
                    <button class="play-btn" id="playBtn" onclick="togglePlay()">
                        <i class="fas fa-play" id="playIcon"></i>
                    </button>
                    <div class="volume-area">
                        <i class="fas fa-volume-up" id="volIcon" onclick="toggleMute()"></i>
                        <input type="range" class="volume-slider" id="volSlider" min="0" max="100" value="80">
                        <span class="vol-value" id="volValue">80%</span>
                    </div>
                </div>
            </div>
            <div class="equalizer-3d" id="equalizer">
                <div class="eq-bar" style="animation-delay:0s"></div>
                <div class="eq-bar" style="animation-delay:0.1s"></div>
                <div class="eq-bar" style="animation-delay:0.2s"></div>
                <div class="eq-bar" style="animation-delay:0.15s"></div>
                <div class="eq-bar" style="animation-delay:0.3s"></div>
                <div class="eq-bar" style="animation-delay:0.05s"></div>
                <div class="eq-bar" style="animation-delay:0.25s"></div>
                <div class="eq-bar" style="animation-delay:0.1s"></div>
                <div class="eq-bar" style="animation-delay:0.2s"></div>
                <div class="eq-bar" style="animation-delay:0.35s"></div>
                <div class="eq-bar" style="animation-delay:0.12s"></div>
                <div class="eq-bar" style="animation-delay:0.28s"></div>
            </div>
        </div>
    </div>
</section>

<!-- PROGRAMAÇÃO -->
<section class="section programacao-section" id="programacao">
    <div class="container">
        <div class="section-header">
            <div class="section-badge">PROGRAMAÇÃO</div>
            <h2 class="section-title">Grade de Programas</h2>
            <p class="section-subtitle">Confira nossa programação especial para cada momento do dia</p>
        </div>
        <div class="programacao-grid" id="programacaoGrid">
            <div class="card-3d" data-start="6" data-end="10">
                <span class="programa-time">06:00 - 10:00</span>
                <div class="programa-name">☀️ Celestial Manhã</div>
                <div class="programa-desc">Comece o dia com energia! Os maiores sucessos dos anos 70, 80 e 90</div>
                <div class="programa-host"><i class="fas fa-microphone-alt"></i> DJ Gabriel</div>
            </div>
            <div class="card-3d" data-start="10" data-end="14">
                <span class="programa-time">10:00 - 14:00</span>
                <div class="programa-name">🎵 Conexão Musical</div>
                <div class="programa-desc">Hits internacionais e nacionais que marcaram gerações</div>
                <div class="programa-host"><i class="fas fa-microphone-alt"></i> Ana Celestial</div>
            </div>
            <div class="card-3d" data-start="14" data-end="18">
                <span class="programa-time">14:00 - 18:00</span>
                <div class="programa-name">🔥 Tarde Estelar</div>
                <div class="programa-desc">Os hits mais quentes do momento e flashbacks inesquecíveis</div>
                <div class="programa-host"><i class="fas fa-microphone-alt"></i> DJ Rafael</div>
            </div>
            <div class="card-3d" data-start="18" data-end="22">
                <span class="programa-time">18:00 - 22:00</span>
                <div class="programa-name">🌙 Noite Celestial</div>
                <div class="programa-desc">Românticas e especiais para sua noite, com dedicatórias</div>
                <div class="programa-host"><i class="fas fa-microphone-alt"></i> Fernanda Star</div>
            </div>
            <div class="card-3d" data-start="22" data-end="2">
                <span class="programa-time">22:00 - 02:00</span>
                <div class="programa-name">��� Balada Galáctica</div>
                <div class="programa-desc">Dance, eletrônica e os melhores ritmos latinos</div>
                <div class="programa-host"><i class="fas fa-microphone-alt"></i> DJ Cosmos</div>
            </div>
            <div class="card-3d" data-start="2" data-end="6">
                <span class="programa-time">02:00 - 06:00</span>
                <div class="programa-name">���� Madrugada Zen</div>
                <div class="programa-desc">Músicas calmas, acústicas e MPB para relaxar</div>
                <div class="programa-host"><i class="fas fa-microphone-alt"></i> Automático</div>
            </div>
        </div>
    </div>
</section>

<!-- LOCUTORES -->
<section class="section" id="locutores">
    <div class="container">
        <div class="section-header">
            <div class="section-badge">EQUIPE</div>
            <h2 class="section-title">Nossos Locutores</h2>
            <p class="section-subtitle">Conheça os talentos que fazem a Celestial Radio brilhar</p>
        </div>
        <div class="locutores-grid">
            <div class="card-3d locutor-card">
                <div class="locutor-avatar">👨‍🎤</div>
                <div class="locutor-name">DJ Gabriel</div>
                <div class="locutor-role">Celestial Manhã</div>
                <div class="locutor-social">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                </div>
            </div>
            <div class="card-3d locutor-card">
                <div class="locutor-avatar">👩‍🎤</div>
                <div class="locutor-name">Ana Celestial</div>
                <div class="locutor-role">Conexão Musical</div>
                <div class="locutor-social">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                </div>
            </div>
            <div class="card-3d locutor-card">
                <div class="locutor-avatar">🎧</div>
                <div class="locutor-name">DJ Rafael</div>
                <div class="locutor-role">Tarde Estelar</div>
                <div class="locutor-social">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                </div>
            </div>
            <div class="card-3d locutor-card">
                <div class="locutor-avatar">⭐</div>
                <div class="locutor-name">Fernanda Star</div>
                <div class="locutor-role">Noite Celestial</div>
                <div class="locutor-social">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                </div>
            </div>
            <div class="card-3d locutor-card">
                <div class="locutor-avatar">🚀</div>
                <div class="locutor-name">DJ Cosmos</div>
                <div class="locutor-role">Balada Galáctica</div>
                <div class="locutor-social">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- TOP 10 -->
<section class="section" id="top">
    <div class="container">
        <div class="section-header">
            <div class="section-badge">RANKING</div>
            <h2 class="section-title">🏆 Top 10 da Semana</h2>
            <p class="section-subtitle">As músicas mais pedidas na Celestial Radio</p>
        </div>
        <div class="top-list" id="topList"></div>
    </div>
</section>

<!-- PEDIDOS -->
<section class="section" id="pedidos">
    <div class="container">
        <div class="section-header">
            <div class="section-badge">INTERAÇÃO</div>
            <h2 class="section-title">💌 Peça Sua Música</h2>
            <p class="section-subtitle">Envie seu pedido musical e dedicatória</p>
        </div>
        <div class="pedido-grid">
            <div class="card-3d">
                <form id="formPedido">
                    <div class="form-row">
                        <div class="form-group">
                            <label><i class="fas fa-user"></i> Nome</label>
                            <input type="text" class="form-input" id="pNome" placeholder="Seu nome" required>
                        </div>
                        <div class="form-group">
                            <label><i class="fas fa-city"></i> Cidade</label>
                            <input type="text" class="form-input" id="pCidade" placeholder="Sua cidade">
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label><i class="fas fa-music"></i> Música</label>
                            <input type="text" class="form-input" id="pMusica" placeholder="Nome da música" required>
                        </div>
                        <div class="form-group">
                            <label><i class="fas fa-microphone"></i> Artista</label>
                            <input type="text" class="form-input" id="pArtista" placeholder="Artista" required>
                        </div>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-heart"></i> Dedicatória</label>
                        <textarea class="form-input" id="pRecado" placeholder="Deixe seu recado..." rows="3"></textarea>
                    </div>
                    <button type="submit" class="submit-btn">
                        <i class="fas fa-paper-plane"></i> ENVIAR PEDIDO
                    </button>
                </form>
            </div>
            <div class="card-3d">
                <h3 style="color:white; margin-bottom:20px; font-family:'Montserrat',sans-serif;">
                    <i class="fas fa-list" style="color:var(--celestial-2)"></i> Últimos Pedidos
                </h3>
                <div class="pedidos-lista" id="pedidosLista">
                    <div class="pedido-item">
                        <strong>Maria - S��o Paulo</strong>
                        <p>🎵 Bohemian Rhapsody - Queen</p>
                        <small>"Pra todos os fãs de rock!"</small>
                    </div>
                    <div class="pedido-item">
                        <strong>João - Rio de Janeiro</strong>
                        <p>🎵 Evidências - Chitãozinho & Xororó</p>
                        <small>"Para minha esposa Ana"</small>
                    </div>
                    <div class="pedido-item">
                        <strong>Pedro - Buenos Aires</strong>
                        <p>🎵 De Música Ligera - Soda Stereo</p>
                        <small>"Viva o rock argentino!"</small>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- STATS -->
<section class="section">
    <div class="container">
        <div class="stats-grid">
            <div class="card-3d stat-card">
                <div class="stat-icon"><i class="fas fa-headphones"></i></div>
                <div class="stat-number" id="statOuvintes">2.847</div>
                <div class="stat-label">Ouvintes Online</div>
            </div>
            <div class="card-3d stat-card">
                <div class="stat-icon"><i class="fas fa-music"></i></div>
                <div class="stat-number">1.000+</div>
                <div class="stat-label">Músicas no Acervo</div>
            </div>
            <div class="card-3d stat-card">
                <div class="stat-icon"><i class="fas fa-clock"></i></div>
                <div class="stat-number">24/7</div>
                <div class="stat-label">No Ar Sempre</div>
            </div>
            <div class="card-3d stat-card">
                <div class="stat-icon"><i class="fas fa-heart"></i></div>
                <div class="stat-number">25K+</div>
                <div class="stat-label">Pedidos Atendidos</div>
            </div>
        </div>
    </div>
</section>

<!-- CONTATO -->
<section class="section" id="contato">
    <div class="container">
        <div class="section-header">
            <div class="section-badge">FALE CONOSCO</div>
            <h2 class="section-title">📞 Contato</h2>
        </div>
        <div class="contato-grid">
            <div>
                <div class="contato-item">
                    <div class="contato-icon"><i class="fab fa-whatsapp"></i></div>
                    <div><h4>WhatsApp</h4><p>(11) 99999-9999</p></div>
                </div>
                <div class="contato-item">
                    <div class="contato-icon"><i class="fas fa-envelope"></i></div>
                    <div><h4>E-mail</h4><p>contato@celestialradiotvweb.com</p></div>
                </div>
                <div class="contato-item">
                    <div class="contato-icon"><i class="fas fa-broadcast-tower"></i></div>
                    <div><h4>Estúdio</h4><p>São Paulo - SP, Brasil</p></div>
                </div>
                <div class="social-grid">
                    <a href="#" class="social-link fb"><i class="fab fa-facebook-f"></i></a>
                    <a href="#" class="social-link ig"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="social-link tw"><i class="fab fa-x-twitter"></i></a>
                    <a href="#" class="social-link yt"><i class="fab fa-youtube"></i></a>
                    <a href="#" class="social-link tt"><i class="fab fa-tiktok"></i></a>
                    <a href="#" class="social-link wa"><i class="fab fa-whatsapp"></i></a>
                </div>
            </div>
            <div class="card-3d">
                <form id="formContato">
                    <div class="form-group">
                        <input type="text" class="form-input" placeholder="Seu nome" required>
                    </div>
                    <div class="form-group">
                        <input type="email" class="form-input" placeholder="Seu e-mail" required>
                    </div>
                    <div class="form-group">
                        <input type="text" class="form-input" placeholder="Assunto">
                    </div>
                    <div class="form-group">
                        <textarea class="form-input" placeholder="Sua mensagem..." rows="4" required></textarea>
                    </div>
                    <button type="submit" class="submit-btn">
                        <i class="fas fa-paper-plane"></i> ENVIAR
                    </button>
                </form>
            </div>
        </div>
    </div>
</section>

<!-- FOOTER -->
<footer class="footer">
    <div class="container">
        <div class="footer-grid">
            <div class="footer-col">
                <h4>✨ Celestial Radio TV Web</h4>
                <p>A Rádio do Céu na Terra! Tocando os maiores sucessos das décadas de 70, 80, 90, 2000 e atuais. Músicas internacionais, brasileiras e latino-americanas 24 horas.</p>
            </div>
            <div class="footer-col">
                <h4>Links</h4>
                <a href="#home">Início</a>
                <a href="#programacao">Programação</a>
                <a href="#locutores">Locutores</a>
                <a href="#pedidos">Pedidos</a>
                <a href="#contato">Contato</a>
            </div>
            <div class="footer-col">
                <h4>Legal</h4>
                <a href="#">Termos de Uso</a>
                <a href="#">Privacidade</a>
                <a href="#">ECAD</a>
                <a href="#">Anuncie</a>
            </div>
            <div class="footer-col">
                <h4>Apps</h4>
                <a href="#">📱 Android</a>
                <a href="#">🍎 iPhone</a>
                <a href="#">💻 Windows</a>
                <a href="#">🔗 Alexa</a>
            </div>
        </div>
        <div class="footer-bottom">
            <p>© 2024 Celestial Radio TV Web - Todos os direitos reservados | A Rádio do Céu na Terra ✨</p>
        </div>
    </div>
</footer>

<!-- CHAT -->
<div class="chat-widget" id="chatWidget">
    <div class="chat-head" id="chatHead">
        <i class="fas fa-comments"></i> Chat Celestial
        <div class="chat-status"><span class="live-dot"></span> Online</div>
    </div>
    <div class="chat-content" id="chatContent">
        <div class="chat-msgs" id="chatMsgs">
            <div class="chat-msg-bubble sys">Bem-vindo ao Chat da Celestial Radio! ✨</div>
        </div>
        <div class="chat-inputs">
            <input type="text" id="chatName" placeholder="Seu nome">
            <div class="chat-send-row">
                <input type="text" id="chatMsg" placeholder="Mensagem...">
                <button class="chat-send-btn" id="chatSendBtn"><i class="fas fa-paper-plane"></i></button>
            </div>
        </div>
    </div>
</div>

<!-- MINI PLAYER -->
<div class="mini-player">
    <div class="mini-info">
        <span class="live-dot"></span>
        <span id="miniTitle">Celestial Radio TV Web</span>
    </div>
    <button class="mini-btn" onclick="togglePlay()">
        <i class="fas fa-play" id="miniIcon"></i>
    </button>
</div>

<!-- AUDIO -->
<audio id="audio" preload="none">
    <source src="https://stream.zeno.fm/yn65fsaurfhvv" type="audio/mpeg">
</audio>

<script>
// ================================================
// ✨ CELESTIAL RADIO TV WEB - JAVASCRIPT COMPLETO
// ================================================

// === BANCO DE MÚSICAS ===
const SONGS = [
    // INTERNACIONAIS 70s
    {t:"Bohemian Rhapsody",a:"Queen",y:1975},{t:"Hotel California",a:"Eagles",y:1977},
    {t:"Stairway to Heaven",a:"Led Zeppelin",y:1971},{t:"Imagine",a:"John Lennon",y:1971},
    {t:"Stayin' Alive",a:"Bee Gees",y:1977},{t:"Dancing Queen",a:"ABBA",y:1976},
    {t:"We Will Rock You",a:"Queen",y:1977},{t:"September",a:"Earth Wind & Fire",y:1978},
    {t:"I Will Survive",a:"Gloria Gaynor",y:1978},{t:"Don't Stop Me Now",a:"Queen",y:1979},
    {t:"Superstition",a:"Stevie Wonder",y:1972},{t:"Dreams",a:"Fleetwood Mac",y:1977},
    {t:"Free Bird",a:"Lynyrd Skynyrd",y:1973},{t:"YMCA",a:"Village People",y:1978},
    {t:"Smoke on the Water",a:"Deep Purple",y:1972},{t:"Highway to Hell",a:"AC/DC",y:1979},
    // INTERNACIONAIS 80s
    {t:"Thriller",a:"Michael Jackson",y:1982},{t:"Billie Jean",a:"Michael Jackson",y:1982},
    {t:"Like a Virgin",a:"Madonna",y:1984},{t:"Take On Me",a:"a-ha",y:1985},
    {t:"Sweet Child O' Mine",a:"Guns N' Roses",y:1987},{t:"Livin' on a Prayer",a:"Bon Jovi",y:1986},
    {t:"Every Breath You Take",a:"The Police",y:1983},{t:"With or Without You",a:"U2",y:1987},
    {t:"Jump",a:"Van Halen",y:1984},{t:"The Final Countdown",a:"Europe",y:1986},
    {t:"Africa",a:"Toto",y:1982},{t:"Eye of the Tiger",a:"Survivor",y:1982},
    {t:"Purple Rain",a:"Prince",y:1984},{t:"Sweet Dreams",a:"Eurythmics",y:1983},
    {t:"I Wanna Dance with Somebody",a:"Whitney Houston",y:1987},
    {t:"Careless Whisper",a:"George Michael",y:1984},
    {t:"Blue Monday",a:"New Order",y:1983},{t:"Just Like Heaven",a:"The Cure",y:1987},
    // INTERNACIONAIS 90s
    {t:"Smells Like Teen Spirit",a:"Nirvana",y:1991},{t:"Wonderwall",a:"Oasis",y:1995},
    {t:"Creep",a:"Radiohead",y:1993},{t:"Under the Bridge",a:"Red Hot Chili Peppers",y:1992},
    {t:"Zombie",a:"The Cranberries",y:1994},{t:"Losing My Religion",a:"R.E.M.",y:1991},
    {t:"I Will Always Love You",a:"Whitney Houston",y:1992},
    {t:"My Heart Will Go On",a:"Celine Dion",y:1997},
    {t:"...Baby One More Time",a:"Britney Spears",y:1999},
    {t:"Wannabe",a:"Spice Girls",y:1996},{t:"I Want It That Way",a:"Backstreet Boys",y:1999},
    {t:"Gangsta's Paradise",a:"Coolio",y:1995},{t:"Iris",a:"Goo Goo Dolls",y:1998},
    {t:"Bitter Sweet Symphony",a:"The Verve",y:1997},
    {t:"No Scrubs",a:"TLC",y:1999},{t:"Smooth",a:"Santana ft. Rob Thomas",y:1999},
    // INTERNACIONAIS 2000+
    {t:"Blinding Lights",a:"The Weeknd",y:2020},{t:"Shape of You",a:"Ed Sheeran",y:2017},
    {t:"Rolling in the Deep",a:"Adele",y:2011},{t:"Uptown Funk",a:"Bruno Mars",y:2014},
    {t:"Despacito",a:"Luis Fonsi ft. Daddy Yankee",y:2017},{t:"Shallow",a:"Lady Gaga",y:2018},
    {t:"Bad Romance",a:"Lady Gaga",y:2009},{t:"Poker Face",a:"Lady Gaga",y:2008},
    {t:"Someone Like You",a:"Adele",y:2011},{t:"Hello",a:"Adele",y:2015},
    {t:"Flowers",a:"Miley Cyrus",y:2023},{t:"Anti-Hero",a:"Taylor Swift",y:2022},
    {t:"Levitating",a:"Dua Lipa",y:2020},{t:"As It Was",a:"Harry Styles",y:2022},
    {t:"Happy",a:"Pharrell Williams",y:2013},{t:"Viva la Vida",a:"Coldplay",y:2008},
    {t:"Get Lucky",a:"Daft Punk ft. Pharrell",y:2013},{t:"Wake Me Up",a:"Avicii",y:2013},
    {t:"Dance Monkey",a:"Tones and I",y:2019},{t:"Stay",a:"Kid LAROI & Justin Bieber",y:2021},
    // BRASIL 70s-80s
    {t:"Constru��ão",a:"Chico Buarque",y:1971},{t:"Ouro de Tolo",a:"Raul Seixas",y:1973},
    {t:"Maluco Beleza",a:"Raul Seixas",y:1977},{t:"Metamorfose Ambulante",a:"Raul Seixas",y:1973},
    {t:"Azul da Cor do Mar",a:"Tim Maia",y:1970},{t:"Gostava Tanto de Você",a:"Tim Maia",y:1973},
    {t:"Detalhes",a:"Roberto Carlos",y:1971},{t:"Amigo",a:"Roberto Carlos",y:1977},
    {t:"Alucinação",a:"Belchior",y:1976},{t:"Como Nossos Pais",a:"Elis Regina",y:1976},
    {t:"Travessia",a:"Milton Nascimento",y:1967},{t:"Sampa",a:"Caetano Veloso",y:1978},
    {t:"Aquarela",a:"Toquinho",y:1983},{t:"Garota de Ipanema",a:"Tom Jobim",y:1962},
    // BRASIL 80s-90s
    {t:"Pais e Filhos",a:"Legião Urbana",y:1989},{t:"Tempo Perdido",a:"Legião Urbana",y:1986},
    {t:"Eduardo e Mônica",a:"Legião Urbana",y:1986},{t:"Faroeste Caboclo",a:"Legião Urbana",y:1987},
    {t:"Pro Dia Nascer Feliz",a:"Barão Vermelho",y:1984},{t:"Exagerado",a:"Cazuza",y:1985},
    {t:"O Tempo Não Para",a:"Cazuza",y:1988},{t:"Como Uma Onda",a:"Lulu Santos",y:1983},
    {t:"Tempos Modernos",a:"Lulu Santos",y:1982},{t:"Comida",a:"Titãs",y:1987},
    {t:"Alagados",a:"Paralamas do Sucesso",y:1986},{t:"Meu Erro",a:"Paralamas",y:1984},
    {t:"Inútil",a:"Ultraje a Rigor",y:1985},{t:"Rádio Pirata",a:"RPM",y:1986},
    {t:"Evidências",a:"Chitãozinho & Xororó",y:1990},{t:"Anna Júlia",a:"Los Hermanos",y:1999},
    {t:"Cheia de Manias",a:"Raça Negra",y:1993},{t:"Garota Nacional",a:"Skank",y:1996},
    {t:"Pelados em Santos",a:"Mamonas Assassinas",y:1995},
    // BRASIL 2000+
    {t:"Velha Infância",a:"Tribalistas",y:2002},{t:"Epitáfio",a:"Titãs",y:2001},
    {t:"Amor Pra Recomeçar",a:"Frejat",y:2001},{t:"Só Hoje",a:"Jota Quest",y:1999},
    {t:"Hear Me Now",a:"Alok & Bruno Martini",y:2016},{t:"Vai Malandra",a:"Anitta",y:2017},
    {t:"Envolver",a:"Anitta",y:2022},{t:"Ai Se Eu Te Pego",a:"Michel Teló",y:2011},
    {t:"Trem Bala",a:"Ana Vilela",y:2017},{t:"O Sol",a:"Vitor Kley",y:2017},
    {t:"Trevo (Tu)",a:"Anavitória",y:2017},{t:"Deixa a Vida Me Levar",a:"Zeca Pagodinho",y:2002},
    {t:"K.O.",a:"Pabllo Vittar",y:2017},{t:"Deus É Mulher",a:"IZA",y:2018},
    // AMÉRICA DO SUL
    {t:"De Música Ligera",a:"Soda Stereo",y:1990},{t:"Persiana Americana",a:"Soda Stereo",y:1986},
    {t:"Lamento Boliviano",a:"Enanitos Verdes",y:1994},{t:"Los Dinosaurios",a:"Charly García",y:1983},
    {t:"La Voz de los 80",a:"Los Prisioneros",y:1984},{t:"Tren al Sur",a:"Los Prisioneros",y:1990},
    {t:"Color Esperanza",a:"Diego Torres",y:2001},{t:"Gracias a la Vida",a:"Mercedes Sosa",y:1971},
    {t:"Waka Waka",a:"Shakira",y:2010},{t:"Hips Don't Lie",a:"Shakira",y:2006},
    {t:"La Camisa Negra",a:"Juanes",y:2004},{t:"A Dios le Pido",a:"Juanes",y:2002},
    {t:"Gasolina",a:"Daddy Yankee",y:2004},{t:"Vivir Mi Vida",a:"Marc Anthony",y:2013},
    {t:"Tusa",a:"Karol G & Nicki Minaj",y:2019},{t:"Dákiti",a:"Bad Bunny",y:2020},
    {t:"Bzrp Session #53",a:"Shakira & Bizarrap",y:2023},{t:"TQG",a:"Karol G & Shakira",y:2023},
    {t:"Corazón Espinado",a:"Maná",y:1999},{t:"Rayando el Sol",a:"Maná",y:1992},
    {t:"Crimen",a:"Gustavo Cerati",y:2006},{t:"El Amor Despu��s del Amor",a:"Fito Páez",y:1992},
    {t:"Ojalá Que Llueva Café",a:"Juan Luis Guerra",y:1989},{t:"Obsesión",a:"Aventura",y:2002}
];

// === ELEMENTS ===
const audio = document.getElementById('audio');
const playBtn = document.getElementById('playBtn');
const playIcon = document.getElementById('playIcon');
const miniIcon = document.getElementById('miniIcon');
const albumArt = document.getElementById('albumArt');
const equalizer = document.getElementById('equalizer');
const trackTitle = document.getElementById('trackTitle');
const trackArtist = document.getElementById('trackArtist');
const trackProgram = document.getElementById('trackProgram');
const miniTitle = document.getElementById('miniTitle');
const volSlider = document.getElementById('volSlider');
const volValue = document.getElementById('volValue');
const volIcon = document.getElementById('volIcon');

let isPlaying = false;
let currentIndex = 0;
let shuffled = [...SONGS].sort(() => Math.random() - 0.5);
let prevVol = 80;

// === STARS ===
(function createStars() {
    const bg = document.getElementById('starsBg');
    for (let i = 0; i < 150; i++) {
        const s = document.createElement('div');
        s.className = 'star';
        const size = Math.random() * 2 + 1;
        s.style.cssText = `width:${size}px;height:${size}px;top:${Math.random()*100}%;left:${Math.random()*100}%;--duration:${Math.random()*3+2}s;animation-delay:${Math.random()*5}s;`;
        bg.appendChild(s);
    }
})();

// === TOP 10 ===
(function renderTop() {
    const top10 = shuffled.slice(0, 10);
    const container = document.getElementById('topList');
    container.innerHTML = top10.map((s, i) => `
        <div class="top-item">
            <div class="top-rank">${i + 1}</div>
            <div class="top-info"><strong>${s.t}</strong><span>${s.a} (${s.y})</span></div>
            <div class="top-bar"><div class="top-fill" style="width:${100 - i * 8}%"></div></div>
        </div>
    `).join('');
})();

// === PLAYER ===
function togglePlay() {
    if (isPlaying) {
        audio.pause();
        playIcon.className = 'fas fa-play';
        miniIcon.className = 'fas fa-play';
        albumArt.classList.remove('playing');
        equalizer.classList.remove('active');
        playBtn.classList.remove('active');
    } else {
        audio.play().then(() => {
            playIcon.className = 'fas fa-pause';
            miniIcon.className = 'fas fa-pause';
            albumArt.classList.add('playing');
            equalizer.classList.add('active');
            playBtn.classList.add('active');
        }).catch(e => notify('⚠️ Erro ao conectar. Tente novamente.', 'error'));
    }
    isPlaying = !isPlaying;
}

// === VOLUME ===
audio.volume = 0.8;
volSlider.addEventListener('input', e => {
    const v = e.target.value / 100;
    audio.volume = v;
    volValue.textContent = e.target.value + '%';
    prevVol = e.target.value;
    volIcon.className = v === 0 ? 'fas fa-volume-mute' : v < 0.5 ? 'fas fa-volume-down' : 'fas fa-volume-up';
});

function toggleMute() {
    if (audio.volume > 0) {
        prevVol = volSlider.value;
        audio.volume = 0; volSlider.value = 0;
        volValue.textContent = '0%';
        volIcon.className = 'fas fa-volume-mute';
    } else {
        audio.volume = prevVol / 100;
        volSlider.value = prevVol;
        volValue.textContent = prevVol + '%';
        volIcon.className = 'fas fa-volume-up';
    }
}

// === NOW PLAYING ===
function updateTrack() {
    const s = shuffled[currentIndex];
    trackTitle.textContent = s.t;
    trackArtist.textContent = `${s.a} (${s.y})`;
    miniTitle.textContent = `${s.t} - ${s.a}`;
    document.title = `���� ${s.t} - ${s.a} | Celestial Radio TV Web`;
}

setInterval(() => {
    currentIndex = (currentIndex + 1) % shuffled.length;
    if (currentIndex === 0) shuffled.sort(() => Math.random() - 0.5);
    updateTrack();
}, 25000);
updateTrack();

// === PROGRAMAÇÃO ATIVA ===
function updateProgramacao() {
    const h = new Date().getHours();
    document.querySelectorAll('#programacaoGrid .card-3d').forEach(card => {
        const s = parseInt(card.dataset.start), e = parseInt(card.dataset.end);
        const isActive = e > s ? (h >= s && h < e) : (h >= s || h < e);
        card.querySelector('.programa-live')?.remove();
        if (isActive) {
            const badge = document.createElement('span');
            badge.className = 'programa-live';
            badge.textContent = '🔴 AO VIVO';
            card.appendChild(badge);
            card.style.borderColor = 'rgba(255, 0, 0, 0.3)';
            trackProgram.textContent = '🌟 ' + card.querySelector('.programa-name').textContent;
        } else {
            card.style.borderColor = '';
        }
    });
}
updateProgramacao();
setInterval(updateProgramacao, 60000);

// === OUVINTES ===
function updateOuvintes() {
    const n = 2500 + Math.floor(Math.random() * 700);
    ['heroOuvintes', 'statOuvintes'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.textContent = n.toLocaleString();
    });
}
setInterval(updateOuvintes, 8000);

// === HEADER SCROLL ===
window.addEventListener('scroll', () => {
    document.getElementById('header').classList.toggle('scrolled', window.scrollY > 50);
});

// === MOBILE MENU ===
document.getElementById('menuToggle').addEventListener('click', () => {
    document.getElementById('nav').classList.toggle('active');
});

document.querySelectorAll('.nav a').forEach(a => {
    a.addEventListener('click', () => document.getElementById('nav').classList.remove('active'));
});

// === CHAT ===
let chatOpen = false;
document.getElementById('chatHead').addEventListener('click', () => {
    chatOpen = !chatOpen;
    document.getElementById('chatContent').classList.toggle('open', chatOpen);
});

function sendChat() {
    const name = document.getElementById('chatName').value.trim() || 'Anônimo';
    const msg = document.getElementById('chatMsg').value.trim();
    if (!msg) return;
    const div = document.createElement('div');
    div.className = 'chat-msg-bubble';
    div.innerHTML = `<span class="sender">${esc(name)}</span>${esc(msg)}`;
    document.getElementById('chatMsgs').appendChild(div);
    document.getElementById('chatMsgs').scrollTop = 99999;
    document.getElementById('chatMsg').value = '';
    
    setTimeout(() => {
        const r = ['✨ Que legal!','🎵 Continue ouvindo!','❤️ Obrigado!','🌟 Valeu!','🔥 Show!'][Math.floor(Math.random()*5)];
        const d = document.createElement('div');
        d.className = 'chat-msg-bubble sys';
        d.textContent = r;
        document.getElementById('chatMsgs').appendChild(d);
        document.getElementById('chatMsgs').scrollTop = 99999;
    }, 1500);
}

document.getElementById('chatSendBtn').addEventListener('click', sendChat);
document.getElementById('chatMsg').addEventListener('keypress', e => { if (e.key === 'Enter') sendChat(); });

// === PEDIDOS ===
document.getElementById('formPedido').addEventListener('submit', e => {
    e.preventDefault();
    const n = document.getElementById('pNome').value;
    const c = document.getElementById('pCidade').value;
    const m = document.getElementById('pMusica').value;
    const a = document.getElementById('pArtista').value;
    const r = document.getElementById('pRecado').value;
    const div = document.createElement('div');
    div.className = 'pedido-item';
    div.innerHTML = `<strong>${esc(n)}${c?' - '+esc(c):''}</strong><p>🎵 ${esc(m)} - ${esc(a)}</p>${r?`<small>"${esc(r)}"</small>`:''}`;
    document.getElementById('pedidosLista').insertBefore(div, document.getElementById('pedidosLista').firstChild);
    e.target.reset();
    notify('✅ Pedido enviado com sucesso!');
});

document.getElementById('formContato').addEventListener('submit', e => {
    e.preventDefault();
    notify('✅ Mensagem enviada! Obrigado!');
    e.target.reset();
});

// === NOTIFY ===
function notify(msg, type='success') {
    const n = document.createElement('div');
    n.style.cssText = `position:fixed;top:90px;right:20px;padding:15px 25px;border-radius:15px;color:white;font-family:'Poppins',sans-serif;font-size:0.9rem;z-index:10000;max-width:350px;box-shadow:0 10px 40px rgba(0,0,0,0.4);background:${type==='error'?'linear-gradient(135deg,#e74c3c,#e67e22)':'linear-gradient(135deg,#7B2FBE,#3B82F6)'};animation:slideIn 0.5s ease;`;
    n.textContent = msg;
    document.body.appendChild(n);
    setTimeout(() => { n.style.opacity = '0'; n.style.transition = 'all 0.5s'; setTimeout(() => n.remove(), 500); }, 3000);
}

// === KEYBOARD ===
document.addEventListener('keydown', e => {
    if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
    if (e.code === 'Space') { e.preventDefault(); togglePlay(); }
    if (e.code === 'KeyM') toggleMute();
});

// === SCROLL ANIMATION ===
const obs = new IntersectionObserver(entries => {
    entries.forEach(e => {
        if (e.isIntersecting) {
            e.target.style.opacity = '1';
            e.target.style.transform = 'perspective(800px) rotateX(0deg) translateY(0)';
            obs.unobserve(e.target);
        }
    });
}, { threshold: 0.1 });

document.querySelectorAll('.card-3d, .stat-card, .top-item').forEach(el => {
    el.style.opacity = '0';
    el.style.transition = 'all 0.6s ease';
    obs.observe(el);
});

// === RECONNECT ===
audio.addEventListener('error', () => {
    if (isPlaying) { notify('⚠️ Reconectando...','error'); setTimeout(() => { audio.load(); audio.play().catch(()=>{}); }, 5000); }
});

function esc(t) { const d = document.createElement('div'); d.textContent = t; return d.innerHTML; }

console.log('%c✨ CELESTIAL RADIO TV WEB', 'font-size:20px;font-weight:bold;color:#7B2FBE;');
console.log('%c🎵 A Rádio do Céu na Terra!', 'font-size:14px;color:#FFD700;');
</script>
</body>
</html>
# Cinefilm
Filmes e séries de graça 
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NETFLIX CLONE 2026 | CineLive</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        :root { --netflix-red: #E50914; --bg: #141414; --card-bg: #181818; }
        
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }
        
        body { background-color: var(--bg); color: white; overflow-x: hidden; -webkit-font-smoothing: antialiased; }

        /* --- HEADER ESTILO NETFLIX --- */
        header { 
            height: 70px; padding: 0 4%; position: fixed; width: 100%; top: 0; z-index: 1000;
            display: flex; justify-content: space-between; align-items: center;
            background: linear-gradient(to bottom, rgba(0,0,0,0.7) 10%, transparent);
            transition: background 0.5s ease;
        }
        header.scrolled { background-color: #141414; }
        .logo { color: var(--netflix-red); font-size: 30px; font-weight: 900; letter-spacing: -1px; }

        /* --- BANNER PRINCIPAL --- */
        .hero { 
            height: 85vh; position: relative; display: flex; align-items: center; padding-left: 4%;
            background-size: cover; background-position: center top; transition: 0.5s;
        }
        .hero-overlay { 
            position: absolute; inset: 0; 
            background: linear-gradient(70deg, rgba(0,0,0,0.8) 0%, transparent 60%),
                        linear-gradient(to top, var(--bg) 0%, transparent 20%);
        }
        .hero-content { position: relative; z-index: 10; max-width: 600px; }
        .hero-title { font-size: clamp(40px, 6vw, 80px); font-weight: 900; margin-bottom: 20px; line-height: 1.1; }
        .hero-desc { font-size: 1.2vw; line-height: 1.4; color: #e5e5e5; text-shadow: 2px 2px 4px rgba(0,0,0,0.45); }

        /* --- BOTÕES --- */
        .btns { display: flex; gap: 10px; margin-top: 25px; }
        .btn { 
            padding: 12px 30px; border-radius: 4px; font-weight: bold; font-size: 18px; 
            cursor: pointer; border: none; display: flex; align-items: center; gap: 10px; transition: 0.2s;
        }
        .btn-play { background-color: white; color: black; }
        .btn-play:hover { background-color: rgba(255,255,255,0.75); }
        .btn-info { background-color: rgba(109, 109, 110, 0.7); color: white; }
        .btn-info:hover { background-color: rgba(109, 109, 110, 0.4); }

        /* --- LISTA DE FILMES (TRILHOS) --- */
        .row { margin: -50px 0 40px 0; position: relative; z-index: 20; padding-left: 4%; }
        .row-title { font-size: 1.4vw; color: #e5e5e5; font-weight: bold; margin-bottom: 15px; }
        .row-container { 
            display: flex; gap: 8px; overflow-x: auto; padding: 20px 0; 
            scrollbar-width: none; scroll-behavior: smooth;
        }
        .row-container::-webkit-scrollbar { display: none; }

        .card { 
            min-width: 200px; height: 300px; background-color: var(--card-bg); border-radius: 4px;
            cursor: pointer; transition: transform 0.3s ease; position: relative; flex-shrink: 0;
        }
        .card img { width: 100%; height: 100%; object-fit: cover; border-radius: 4px; }
        .card:hover { transform: scale(1.15); z-index: 30; box-shadow: 0 0 20px black; }

        /* --- PLAYER FULLSCREEN --- */
        #player { 
            display: none; position: fixed; inset: 0; background: black; z-index: 5000;
        }
        #videoFrame { width: 100%; height: 100%; border: none; }
        .close-player { 
            position: absolute; top: 30px; left: 30px; font-size: 40px; color: white; 
            cursor: pointer; z-index: 5001; opacity: 0.5; transition: 0.3s;
        }
        .close-player:hover { opacity: 1; transform: scale(1.2); }

        /* --- MODO TV E BUSCA --- */
        .search-box { 
            background: rgba(0,0,0,0.75); border: 1px solid white; color: white;
            padding: 5px 10px; font-size: 14px; outline: none; width: 0; transition: 0.5s; opacity: 0;
        }
        .search-box.active { width: 250px; opacity: 1; }

        @media (max-width: 768px) {
            .hero-title { font-size: 40px; }
            .hero-desc { font-size: 16px; }
            .card { min-width: 140px; height: 210px; }
        }
    </style>
</head>
<body>

    <header id="mainNav">
        <div class="logo">CINELIVE</div>
        <div style="display: flex; gap: 20px; align-items: center;">
            <input type="text" id="busca" class="search-box" oninput="filtrar()" placeholder="Títulos, gente e gêneros">
            <span onclick="document.getElementById('busca').classList.toggle('active')" style="cursor:pointer; font-size: 20px;">🔍</span>
            <button class="btn-info" onclick="toggleTV()" style="padding: 5px 10px; font-size: 12px;">MODO TV</button>
        </div>
    </header>

    <div class="hero" id="bannerHero" style="background-image: url('https://image.tmdb.org/t/p/original/m0Wx79hH2mfIp8G4eKFtb4awolB.jpg');">
        <div class="hero-overlay"></div>
        <div class="hero-content">
            <h1 class="hero-title">Avatar: Fogo e Cinzas</h1>
            <p class="hero-desc">Em 2026, a jornada de Jake Sully continua. Explore os segredos do Povo das Cinzas em uma Pandora nunca antes vista. O fogo encontrará a água.</p>
            <div class="btns">
                <button class="btn btn-play" onclick="play('1wp43IVdjlByD1oNXK46KEhgHi7Avd7uB')"><span>▶</span> Assistir</button>
                <button class="btn btn-info" onclick="alert('Lançamento Exclusivo 2026')"><span>ⓘ</span> Mais Informações</button>
            </div>
        </div>
    </div>

    <div class="row">
        <p class="row-title">Lançamentos de 2026</p>
        <div class="row-container" id="gradeFilmes">
            </div>
    </div>

    <div id="player">
        <span class="close-player" onclick="parar()">✕</span>
        <iframe id="videoFrame" src="" allow="autoplay; fullscreen" allowfullscreen></iframe>
    </div>

    <script>
        const biblioteca = [
            { t: "Avatar: Fogo e Cinzas", id: "1wp43IVdjlByD1oNXK46KEhgHi7Avd7uB", img: "https://image.tmdb.org/t/p/original/m0Wx79hH2mfIp8G4eKFtb4awolB.jpg" },
            { t: "Mogli: O Menino Lobo", id: "19gn2gTsCaGQNqSFPSxV59MPCHMRtl4_o", img: "https://image.tmdb.org/t/p/original/9YW42Otv4H3hsN9jrQV69R95W4g.jpg" },
            { t: "Enrolados", id: "1f8X7tt7ijuwO6Lh6LBdvX_exnj1bpaHU", img: "https://image.tmdb.org/t/p/original/gm8i0RvcDCbqjHWZNzTxONlNxWo.jpg" },
            { t: "Shrek", id: "1GimFM_hY6lOi_iW6p90hAVFfn_HykWw8", img: "https://m.media-amazon.com/images/M/MV5BOGZhM2FhNTItODAzNi00YjA0LWEyN2UtNjJlYWQzYzU1MDg5L2ltYWdlL2ltYWdlXkEyXkFqcGdeQXVyMTQxNzMzNDI@._V1_.jpg" },
            { t: "A Bela Adormecida", id: "101ykPnIItRe5p4KrMXJMW5Ivmg8Cu6Qe", img: "https://image.tmdb.org/t/p/original/mCpoVYS0GqqgzwfXVe6syYx7R7Z.jpg" }
        ];

        function carregar(lista) {
            const grid = document.getElementById('gradeFilmes');
            grid.innerHTML = lista.map(f => `
                <div class="card" onclick="play('${f.id}')">
                    <img src="${f.img}" loading="lazy">
                </div>
            `).join('');
        }

        function play(id) {
            const player = document.getElementById('player');
            const frame = document.getElementById('videoFrame');
            frame.src = `https://drive.google.com/file/d/${id}/preview`;
            player.style.display = 'block';
            document.body.style.overflow = 'hidden';
        }

        function parar() {
            document.getElementById('player').style.display = 'none';
            document.getElementById('videoFrame').src = '';
            document.body.style.overflow = 'auto';
        }

        function filtrar() {
            const termo = document.getElementById('busca').value.toLowerCase();
            const res = biblioteca.filter(f => f.t.toLowerCase().includes(termo));
            carregar(res);
        }

        function toggleTV() {
            if (!document.fullscreenElement) {
                document.documentElement.requestFullscreen();
            } else {
                document.exitFullscreen();
            }
        }

        window.onscroll = () => {
            const nav = document.getElementById('mainNav');
            window.scrollY > 50 ? nav.classList.add('scrolled') : nav.classList.remove('scrolled');
        };

        window.onload = () => carregar(biblioteca);
    </script>
</body>
</html>

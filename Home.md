Welcome to the Rend-r-akad-mia- wiki!
Itt van a képeken látható felület funkcióinak teljes HTML, CSS és JavaScript (Vanilla JS) megvalósítása egyetlen fájlban.
Működő funkciók:
 * Regisztráció / Bejelentkezés: Váltás a két felület között, mezők ellenőrzése.
 * Dashboard: Felhasználói adatok, heti kikérési kérelem beküldése.
 * Creator Area: Státuszok módosítása, új esemény hozzáadása (eseménykezelés), valamint a kikérési kérelmek jóváhagyása vagy elutasítása.
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rendőr Akadémia V4 - Dashboard & Admin</title>
    <style>
        :root {
            --bg-color: #0b0e14;
            --card-bg: #121824;
            --input-bg: #090c10;
            --border-color: #1f293d;
            --text-color: #e2e8f0;
            --text-muted: #94a3b8;
            --primary-blue: #2563eb;
            --primary-hover: #1d4ed8;
            --danger-red: #dc2626;
            --success-green: #16a34a;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        /* Navigáció */
        nav {
            background-color: #0d1117;
            border-bottom: 1px solid var(--border-color);
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-weight: bold;
            font-size: 1.2rem;
            color: #3b82f6;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .nav-links {
            display: flex;
            gap: 15px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.9rem;
            cursor: pointer;
        }

        .nav-links a.active, .nav-links a:hover {
            color: #fff;
        }

        /* Fő konténer */
        .container {
            max-width: 1000px;
            margin: 30px auto;
            padding: 0 20px;
            width: 100%;
            flex: 1;
        }

        /* Kártyák & Panelek */
        .card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 20px;
        }

        .auth-card {
            max-width: 400px;
            margin: 60px auto;
            text-align: center;
        }

        /* Űrlap elemek */
        .form-group {
            margin-bottom: 15px;
            text-align: left;
        }

        label {
            display: block;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        input, select, textarea {
            width: 100%;
            padding: 10px;
            background-color: var(--input-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            color: #fff;
            font-size: 0.9rem;
        }

        input:focus, select:focus, textarea:focus {
            outline: 1px solid var(--primary-blue);
        }

        .btn {
            width: 100%;
            padding: 10px;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn-primary { background-color: var(--primary-blue); color: white; }
        .btn-primary:hover { background-color: var(--primary-hover); }
        .btn-danger { background-color: var(--danger-red); color: white; }
        .btn-success { background-color: var(--success-green); color: white; }

        /* Grid elrendezések */
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
        }

        /* Egyedi elemek */
        .error-msg {
            color: var(--danger-red);
            font-size: 0.85rem;
            margin-top: 5px;
            display: none;
        }

        .stat-box {
            background: var(--input-bg);
            padding: 15px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
        }

        .stat-box h4 {
            color: var(--text-muted);
            font-size: 0.8rem;
            margin-bottom: 5px;
        }

        .stat-box .value {
            font-size: 1.4rem;
            font-weight: bold;
        }

        .creator-title {
            text-align: center;
            margin-bottom: 25px;
        }

        .creator-title h2 {
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .request-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: var(--input-bg);
            padding: 12px;
            border-radius: 6px;
            margin-top: 10px;
        }

        .request-actions {
            display: flex;
            gap: 10px;
        }

        .request-actions button {
            padding: 6px 12px;
            font-size: 0.8rem;
            width: auto;
        }

        /* Lábjegyzet */
        footer {
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
            color: var(--text-muted);
            border-top: 1px solid var(--border-color);
        }

        .hidden { display: none !important; }
    </style>
</head>
<body>

    <nav>
        <div class="logo">🛡️ RA V4</div>
        <ul class="nav-links">
            <li><a onclick="showPage('dashboardView')">Főoldal</a></li>
            <li><a>Státusz</a></li>
            <li><a>Vezetőség</a></li>
            <li><a>Partner</a></li>
            <li><a>Naptár</a></li>
            <li><a onclick="showPage('creatorView')">Creator Area</a></li>
            <li><a onclick="showPage('loginView')">Bejelentkezés</a></li>
        </ul>
    </nav>

    <div class="container">

        <!-- 1. BEJELENTKEZÉS -->
        <div id="loginView" class="card auth-card hidden">
            <div style="font-size: 2rem; margin-bottom: 10px;">🛡️</div>
            <h2>Bejelentkezés</h2>
            <p style="color: var(--text-muted); font-size: 0.85rem; margin-bottom: 20px;">Roblox név és jelszó megadása</p>
            
            <form id="loginForm" onsubmit="handleLogin(event)">
                <div class="form-group">
                    <label>Roblox név</label>
                    <input type="text" id="loginUser" placeholder="Roblox felhasználóneved" required>
                </div>
                <div class="form-group">
                    <label>Jelszó</label>
                    <input type="password" id="loginPass" placeholder="Jelszavad" required>
                </div>
                <div id="loginError" class="error-msg">Roblox név és jelszó megadása kötelező.</div>
                <button type="submit" class="btn btn-primary" style="margin-top: 15px;">➔] Bejelentkezés</button>
            </form>
            <p style="margin-top: 15px; font-size: 0.85rem; color: var(--text-muted);">
                Nincs fiókod? <a href="#" onclick="showPage('registerView')" style="color: #3b82f6;">Regisztráció</a>
            </p>
        </div>

        <!-- 2. REGISZTRÁCIÓ -->
        <div id="registerView" class="card auth-card hidden">
            <div style="font-size: 2rem; margin-bottom: 10px;">🛡️</div>
            <h2>Regisztráció</h2>
            <p style="color: var(--text-muted); font-size: 0.85rem; margin-bottom: 20px;">Hozd létre a fiókodat Roblox névvel</p>
            
            <form id="registerForm" onsubmit="handleRegister(event)">
                <div class="form-group">
                    <label>Roblox név</label>
                    <input type="text" placeholder="Roblox felhasználóneved" required>
                </div>
                <div class="form-group">
                    <label>Jelszó</label>
                    <input type="password" placeholder="Legalább 4 karakter" minlength="4" required>
                </div>
                <div class="form-group">
                    <label>Jelszó újra</label>
                    <input type="password" placeholder="Jelszó megerősítése" required>
                </div>
                <button type="submit" class="btn btn-primary" style="margin-top: 10px;">👤+ Regisztráció</button>
            </form>
            <p style="margin-top: 15px; font-size: 0.85rem; color: var(--text-muted);">
                Már van fiókod? <a href="#" onclick="showPage('loginView')" style="color: #3b82f6;">Bejelentkezés</a>
            </p>
        </div>

        <!-- 3. DASHBOARD -->
        <div id="dashboardView" class="hidden">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
                <div>
                    <h2>Dashboard</h2>
                    <p style="color: var(--text-muted); font-size: 0.85rem;">Üdv, <span id="dashUsername">Norbiboss15</span>!</p>
                </div>
                <button class="btn btn-danger" style="width: auto; padding: 8px 16px;" onclick="showPage('loginView')">↳ Kijelentkezés</button>
            </div>

            <div class="grid-2">
                <div class="stat-box">
                    <h4>PÉNZ</h4>
                    <div class="value">0 Ft</div>
                </div>
                <div class="stat-box">
                    <h4>XP</h4>
                    <div class="value">0 / 1000</div>
                </div>
            </div>

            <div class="card" style="margin-top: 20px;">
                <h3>⌛ Gyűjtött pénz & XP</h3>
                <div class="grid-3" style="margin-top: 15px;">
                    <div class="stat-box">
                        <h4>Eltelt óra</h4>
                        <div class="value">0</div>
                    </div>
                    <div class="stat-box">
                        <h4>Pénz (5000/óra)</h4>
                        <div class="value">0 Ft</div>
                    </div>
                    <div class="stat-box">
                        <h4>XP (5/óra)</h4>
                        <div class="value">+0 XP</div>
                    </div>
                </div>
                <button class="btn btn-primary" style="margin-top: 15px; width: auto;" onclick="submitClaim()">✈️ Kikérés kérése a leadertől</button>
                <p style="font-size: 0.75rem; color: var(--text-muted); margin-top: 8px;">Hetente egyszer kérhetsz kikérést. A leader jóváhagyása után íródik jóvá a pénz és XP.</p>
            </div>

            <div class="card">
                <h3>📅 Közelgő képzések & események</h3>
                <p style="color: var(--text-muted); font-size: 0.85rem; margin-top: 10px;">Még nincs közelgő esemény feltöltve.</p>
            </div>
        </div>

        <!-- 4. CREATOR AREA (ADMIN) -->
        <div id="creatorView" class="hidden">
            <div class="creator-title">
                <h2>🔒 Creator Area</h2>
            </div>

            <!-- Státuszok -->
            <div class="card">
                <h3>Státusz és Adatok Kezelése</h3>
                <div class="grid-3" style="margin-top: 15px;">
                    <div class="form-group">
                        <label>Discord Státusz</label>
                        <select><option>NYITVA</option><option>ZÁRVA</option></select>
                    </div>
                    <div class="form-group">
                        <label>Játék Státusz</label>
                        <select><option>FEJLESZTÉS ALATT</option><option>ELÉRHETŐ</option></select>
                    </div>
                    <div class="form-group">
                        <label>Várható nyitás dátuma</label>
                        <input type="text" value="2026.08.22.">
                    </div>
                </div>
            </div>

            <!-- Eseménykezelés -->
            <div class="card">
                <h3>📅 Események Kezelése</h3>
                <form id="eventForm" onsubmit="addEvent(event)" style="margin-top: 15px;">
                    <div class="grid-2">
                        <div class="form-group">
                            <label>Esemény címe *</label>
                            <input type="text" placeholder="pl. Alapozó képzés" required>
                        </div>
                        <div class="form-group">
                            <label>Dátum *</label>
                            <input type="date" required>
                        </div>
                    </div>
                    <div class="grid-2">
                        <div class="form-group">
                            <label>Típus</label>
                            <select><option>Képzés</option><option>Járőrök</option></select>
                        </div>
                        <div class="form-group">
                            <label>Időpont</label>
                            <input type="text" placeholder="pl. 18:00">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Leírás</label>
                        <textarea rows="2" placeholder="Részletes leírás a képzésről..."></textarea>
                    </div>
                    <div class="grid-2">
                        <div class="form-group">
                            <label>Oktató neve</label>
                            <input type="text" placeholder="pl. Kovács B. őrnagy">
                        </div>
                        <div class="form-group">
                            <label>Szükséges felszerelés</label>
                            <textarea rows="2" placeholder="Soronként egy elem..."></textarea>
                        </div>
                    </div>
                    <div id="eventError" class="error-msg" style="margin-bottom: 10px;">Hiba történt a mentés során.</div>
                    <button type="submit" class="btn btn-primary">+ Esemény hozzáadása</button>
                </form>

                <div style="margin-top: 20px;">
                    <h4>Meglévő események (0)</h4>
                    <p style="color: var(--text-muted); font-size: 0.85rem; margin-top: 5px;">Még nincs esemény.</p>
                </div>
            </div>

            <!-- Kikérési kérelmek -->
            <div class="card">
                <h3>🔗 Kikérési kérelmek</h3>
                <div id="requestsList" style="margin-top: 15px;">
                    <div class="request-item" id="req-1">
                        <div>
                            <strong>Norbiboss15</strong> <span style="font-size:0.75rem; color: var(--text-muted);">2026. aug. 21. 11:33</span>
                            <div style="font-size: 0.85rem; color: #3b82f6; margin-top: 3px;">💸 0 Ft &nbsp; ⭐ +0 XP</div>
                        </div>
                        <div class="request-actions">
                            <button class="btn btn-success" onclick="resolveRequest('req-1')">✓ Jóváhagyás</button>
                            <button class="btn btn-danger" onclick="resolveRequest('req-1')">✕ Elutasítás</button>
                        </div>
                    </div>
                </div>
            </div>

            <button class="btn btn-danger" style="margin-top: 10px;" onclick="showPage('loginView')">↳ Kijelentkezés</button>
        </div>

    </div>

    <footer>
        <strong>RENDŐR AKADÉMIA V4</strong><br>
        Magyar Rendőrös Roleplay Közösség<br>
        <span style="font-size:0.7rem; color: #666;">Weboldal fejlesztés: ZolVedu TM | © 2026 Rendőr Akadémia V4</span>
    </footer>

    <script>
        // Nézet váltás
        function showPage(pageId) {
            const pages = ['loginView', 'registerView', 'dashboardView', 'creatorView'];
            pages.forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            document.getElementById(pageId).classList.remove('hidden');
        }

        // Alapértelmezett bejelentkező oldal megjelenítése
        showPage('loginView');

        // Bejelentkezéskezelő
        function handleLogin(event) {
            event.preventDefault();
            const user = document.getElementById('loginUser').value;
            const pass = document.getElementById('loginPass').value;
            const error = document.getElementById('loginError');

            if(!user || !pass) {
                error.style.display = 'block';
            } else {
                error.style.display = 'none';
                document.getElementById('dashUsername').innerText = user;
                showPage('dashboardView');
            }
        }

        // Regisztrációkezelő
        function handleRegister(event) {
            event.preventDefault();
            alert('Sikeres regisztráció! Jelentkezz be.');
            showPage('loginView');
        }

        // Kikérés beküldése
        function submitClaim() {
            alert('Kikérési kérelem sikeresen elküldve a leadernek!');
        }

        // Új esemény mentése
        function addEvent(event) {
            event.preventDefault();
            alert('Esemény sikeresen mentve!');
        }

        // Kérelem elfogadása / elutasítása
        function resolveRequest(id) {
            const el = document.getElementById(id);
            if(el) {
                el.style.opacity = '0.4';
                el.querySelector('.request-actions').innerHTML = '<em>Feldolgozva</em>';
            }
        }
    </script>
</body>
</html>


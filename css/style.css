
:root {
    --bg-dark: #0d1117;
    --panel-bg: #161b22;
    --text-main: #c9d1d9;
    --accent: #58a6ff;
    --accent-hover: #1f6feb;
}

body {
    background-color: var(--bg-dark);
    color: var(--text-main);
    font-family: 'Courier New', Courier, monospace;
    margin: 0;
    padding: 20px;
}

header {
    text-align: center;
    border-bottom: 2px solid var(--accent);
    padding-bottom: 15px;
    margin-bottom: 30px;
}

h1 { color: var(--accent); }

.ceas {
    font-size: 1.2rem;
    color: #3fb950;
    font-weight: bold;
    background: rgba(63, 185, 80, 0.1);
    display: inline-block;
    padding: 10px 20px;
    border-radius: 5px;
    border: 1px solid #3fb950;
}

.meniu-principal {
    display: flex;
    justify-content: center;
    gap: 15px;
    margin-bottom: 40px;
    flex-wrap: wrap;
}

.btn-meniu {
    background-color: var(--panel-bg);
    color: var(--accent);
    padding: 15px 25px;
    text-decoration: none;
    border: 1px solid var(--accent);
    border-radius: 5px;
    font-weight: bold;
    transition: all 0.3s ease;
}

.btn-meniu:hover {
    background-color: var(--accent);
    color: var(--bg-dark);
    box-shadow: 0 0 15px var(--accent-hover);
    transform: translateY(-2px);
}

.galerie {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.poza-container {
    position: relative;
    width: 300px;
    height: 200px;
    cursor: pointer;
    overflow: hidden;
    border: 2px solid #30363d;
    border-radius: 8px;
    transition: transform 0.3s ease;
}

.poza-container:hover { transform: scale(1.05); border-color: var(--accent); }

.poza-container img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.text-poza {
    position: absolute;
    bottom: 0;
    width: 100%;
    background: rgba(0, 0, 0, 0.85); 
    color: #ffffff; 
    text-align: center;
    padding: 10px 0;
    font-weight: bold;
    font-size: 1rem;
    border-top: 1px solid var(--accent);
}

.modal {
    display: none;
    position: fixed;
    z-index: 100;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0,0,0,0.9);
    opacity: 0;
    transition: opacity 0.4s ease;
}

.modal.show { display: flex; opacity: 1; justify-content: center; align-items: center; }

.modal-content {
    max-width: 80%;
    max-height: 80%;
    border: 3px solid var(--accent);
    border-radius: 10px;
    box-shadow: 0 0 30px var(--accent-hover);
    transform: scale(0.7);
    transition: transform 0.4s ease;
}

.modal.show .modal-content { transform: scale(1); }

.inchide {
    position: absolute;
    top: 20px;
    right: 40px;
    color: #f1f1f1;
    font-size: 40px;
    font-weight: bold;
    cursor: pointer;
}

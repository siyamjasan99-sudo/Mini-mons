# Mini-mons
Pokemon like.game
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mini Monster — HTML Pokémon-like</title>
  <style>
    :root{--bg:#0b1221;--panel:#0f1b2b;--accent:#3aa2ff;--muted:#9fb4c8}
    html,body{height:100%;margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial}
    body{background:linear-gradient(180deg,#061226 0%, #0b1b2d 100%);color:#e6f3ff;display:flex;align-items:center;justify-content:center;padding:20px}
    .game{width:900px;max-width:98%;box-shadow:0 10px 40px rgba(2,6,23,.7);border-radius:12px;overflow:hidden;background:var(--panel)}
    header{display:flex;align-items:center;gap:12px;padding:14px 16px;background:linear-gradient(90deg,rgba(255,255,255,.02),transparent)}
    header h1{font-size:18px;margin:0}
    main{display:grid;grid-template-columns:1fr 360px;gap:12px;padding:16px}
    .world{background:linear-gradient(180deg,#081525,#071625);padding:12px;border-radius:8px;min-height:380px}
    .battle, .menu{background:linear-gradient(180deg,#061322,#071228);padding:12px;border-radius:8px;margin-bottom:12px}
    .info{display:flex;justify-content:space-between;gap:8px;margin-bottom:8px}
    .panel{background:rgba(255,255,255,.02);padding:8px;border-radius:8px}
    .creature{display:flex;align-items:center;gap:12px}
    .sprite{font-size:56px;width:88px;height:88px;display:flex;align-items:center;justify-content:center;border-radius:8px;background:linear-gradient(180deg,rgba(255,255,255,.02),transparent)}
    .hpbar{height:12px;background:rgba(255,255,255,.06);border-radius:8px;overflow:hidden}
    .hpinner{height:100%;background:linear-gradient(90deg,#34d399,#10b981);width:100%}
    .rightcol{display:flex;flex-direction:column}
    .controls{display:flex;flex-direction:column;gap:8px}
    button{background:transparent;border:1px solid rgba(255,255,255,.06);padding:8px;border-radius:8px;color:inherit;cursor:pointer}
    button.primary{background:linear-gradient(90deg,var(--accent),#0b8ce6);border:0}
    .log{height:120px;overflow:auto;padding:8px;background:rgba(0,0,0,.08);border-radius:8px;color:var(--muted);font-size:14px}
    footer{padding:12px 16px;background:linear-gradient(90deg,transparent,rgba(255,255,255,.01));display:flex;gap:8px;align-items:center}
    .small{font-size:13px;color:var(--muted)}
    .row{display:flex;gap:8px}
    .moves{display:grid;grid-template-columns:1fr 1fr;gap:8px}
    .center{display:flex;align-items:center;justify-content:center}
    .inventory{display:flex;gap:8px;flex-wrap:wrap}
  </style>
</head>
<body>
  <div class="game" id="game">
    <header>
      <h1>Mini Monster — HTML demo</h1>
      <div class="small">Turn-based. Catch, battle, level up.</div>
    </header><main>
  <section class="world">
    <div class="panel info">
      <div>
        <strong>Location</strong>
        <div class="small" id="location">Grassy Field</div>
      </div>
      <div class="row">
        <div class="panel small">Monsters caught: <span id="caughtCount">0</span></div>
        <div class="panel small">Gold: <span id="gold">50</span></div>
      </div>
    </div>

    <div class="battle" id="battleArea">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <div>
          <div class="creature">
            <div class="sprite" id="enemySprite">❓</div>
            <div>
              <div id="enemyName">Wild ?</div>
              <div class="hpbar" style="width:220px;margin-top:6px"><div id="enemyHP" class="hpinner"></div></div>
            </div>
          </div>
        </div>

        <div>
          <div class="creature">
            <div class="sprite" id="playerSprite">🙂</div>
            <div>
              <div id="playerName">Yourmon</div>
              <div class="hpbar" style="width:220px;margin-top:6px"><div id="playerHP" class="hpinner"></div></div>
            </div>
          </div>
        </div>
      </div>

      <div class="log" id="log">Welcome. Click "Wander" to find a wild monster.</div>
    </div>

    <div class="menu">
      <div class="controls">
        <div class="row">
          <button id="wanderBtn" class="primary">Wander</button>
          <button id="saveBtn">Save (local)</button>
          <button id="loadBtn">Load</button>
        </div>
        <div class="row">
          <button id="shopBtn">Shop</button>
          <button id="teamBtn">Team</button>
          <button id="pokedexBtn">Pokedex</button>
        </div>
      </div>
    </div>
  </section>

  <aside class="rightcol">
    <div class="panel">
      <div class="small">Active Monster</div>
      <div style="margin-top:8px" id="activeBox">
        <div class="creature">
          <div class="sprite" id="activeSprite">🙂</div>
          <div>
            <div id="activeName">—</div>
            <div class="small" id="activeLevel">Level —</div>
            <div class="hpbar" style="width:160px;margin-top:6px"><div id="activeHPbar" class="hpinner"></div></div>
          </div>
        </div>
      </div>
    </div>

    <div class="panel" style="margin-top:12px">
      <div class="small">Battle</div>
      <div style="margin-top:8px" id="battleControls">
        <div class="moves" id="moveButtons">
          <!-- dynamic moves -->
        </div>
        <div style="margin-top:8px" class="row">
          <button id="bagBtn">Bag</button>
          <button id="runBtn">Run</button>
        </div>
      </div>
    </div>

    <div class="panel" style="margin-top:12px">
      <div class="small">Inventory</div>
      <div style="margin-top:8px" class="inventory" id="inventoryBox">
        <button id="ballBtn">Ball x5</button>
        <button id="potionBtn">Potion x3</button>
      </div>
    </div>

  </aside>
</main>

<footer>
  <div class="small">Save stores game in browser localStorage.</div>
  <div style="flex:1"></div>
  <div class="small">Made for learning. No assets required.</div>
</footer>

  </div>  <script>
    // Simple data model
    const MONSTERS = [
      {id:'flam',name:'Flamon',emoji:'🔥',baseHP:40,atk:12,def:6,catchRate:0.5,exp:20,moves:[{n:'Tackle',p:1,d:6},{n:'Ember',p:0.9,d:10}]},
      {id:'spry',name:'Sprout',emoji:'🌱',baseHP:38,atk:10,def:8,catchRate:0.55,exp:18,moves:[{n:'Tackle',p:1,d:6},{n:'Vine',p:0.9,d:9}]},
      {id:'aquu',name:'Aqual',emoji:'💧',baseHP:42,atk:11,def:7,catchRate:0.45,exp:22,moves:[{n:'Tackle',p:1,d:6},{n:'Splash',p:0.95,d:8}]},
      {id:'buzzy',name:'Buzzo',emoji:'⚡',baseHP:34,atk:13,def:5,catchRate:0.4,exp:24,moves:[{n:'Tackle',p:1,d:6},{n:'Zap',p:0.8,d:12}]},
      {id:'rocki',name:'Rocko',emoji:'🪨',baseHP:48,atk:9,def:12,catchRate:0.3,exp:26,moves:[{n:'Smash',p:0.95,d:10},{n:'Roll',p:0.9,d:8}]}
    ];

    const GAME = {
      gold:50,
      pokeballs:5,
      potions:3,
      caught: [],
      team: [],
      activeIdx: 0,
      inBattle:false,
      enemy:null
    };

    // utilities
    function rand(n){return Math.floor(Math.random()*n)}
    function choose(arr){return arr[rand(arr.length)]}
    function log(msg){const el=document.getElementById('log');el.innerHTML = msg + "\n" + el.innerHTML}

    // UI refs
    const enemySprite = document.getElementById('enemySprite');
    const enemyName = document.getElementById('enemyName');
    const enemyHP = document.getElementById('enemyHP');
    const playerSprite = document.getElementById('playerSprite');
    const playerName = document.getElementById('playerName');
    const playerHP = document.getElementById('playerHP');
    const activeName = document.getElementById('activeName');
    const activeLevel = document.getElementById('activeLevel');
    const activeSprite = document.getElementById('activeSprite');
    const activeHPbar = document.getElementById('activeHPbar');
    const caughtCount = document.getElementById('caughtCount');
    const goldEl = document.getElementById('gold');

    // initial starter
    function newPlayerStarter(){
      const starter = {...MONSTERS[0]};
      const creature = createCreature(starter,5);
      GAME.team.push(creature);
      GAME.activeIdx = 0;
      updateActiveUI();
    }

    function createCreature(template, level=1){
      const hpMax = Math.max(1, Math.floor(template.baseHP + level*6 + rand(6)));
      return {id:template.id,name:template.name,emoji:template.emoji,level:level,hp:hpMax,hpMax:hpMax,atk:template.atk,def:template.def,moves:template.moves,exp:template.exp}
    }

    function updateActiveUI(){
      const active = GAME.team[GAME.activeIdx];
      if(!active){activeName.textContent='—'; activeSprite.textContent='—'; activeLevel.textContent='Level —'; return}
      activeName.textContent = active.name + ' (Lv ' + active.level + ')';
      activeLevel.textContent = 'HP ' + active.hp + '/' + active.hpMax;
      activeSprite.textContent = active.emoji;
      activeHPbar.style.width = Math.max(0,(active.hp/active.hpMax)*100) + '%';
      playerName.textContent = active.name + ' (You)';
      playerSprite.textContent = active.emoji;
      playerHP.style.width = Math.max(0,(active.hp/active.hpMax)*100) + '%';
      caughtCount.textContent = GAME.caught.length;
      goldEl.textContent = GAME.gold;
      renderMoves();
    }

    function renderMoves(){
      const box = document.getElementById('moveButtons'); box.innerHTML='';
      const active = GAME.team[GAME.activeIdx];
      if(!GAME.inBattle || !active)return;
      active.moves.forEach((m,idx)=>{
        const btn = document.createElement('button'); btn.textContent = m.n + ' (' + m.d + ')';
        btn.onclick = ()=>playerUseMove(idx);
        box.appendChild(btn);
      });
    }

    // wandering
    document.getElementById('wanderBtn').onclick = ()=>{
      if(GAME.inBattle){log('Already in battle.');return}
      const wild = choose(MONSTERS);
      startBattle(createCreature(wild, rand(3)+3));
    }

    function startBattle(wild){
      GAME.inBattle = true; GAME.enemy = JSON.parse(JSON.stringify(wild));
      enemySprite.textContent = GAME.enemy.emoji; enemyName.textContent = 'Wild ' + GAME.enemy.name + ' (Lv ' + GAME.enemy.level + ')';
      enemyHP.style.width = '100%';
      log('A wild ' + GAME.enemy.name + ' appeared!');
      updateActiveUI();
      renderMoves();
    }

    // battle actions
    function playerUseMove(moveIdx){
      if(!GAME.inBattle) return; const active = GAME.team[GAME.activeIdx];
      const move = active.moves[moveIdx];
      // hit check
      if(Math.random() > (move.p||1)){log(active.name + '`s ' + move.n + ' missed.');enemyTurn();return}
      const dmg = Math.max(1, move.d + active.atk - Math.floor(GAME.enemy.def/2));
      GAME.enemy.hp = (GAME.enemy.hp || GAME.enemy.hpMax) - dmg;
      log(active.name + ' used ' + move.n + ' and dealt ' + dmg + ' damage.');
      if(GAME.enemy.hp <= 0){
        endBattleWin(); return;
      }
      updateEnemyHP();
      setTimeout(enemyTurn,600);
    }

    function enemyTurn(){
      if(!GAME.inBattle) return;
      const enemy = GAME.enemy; const active = GAME.team[GAME.activeIdx];
      const move = choose(enemy.moves);
      if(Math.random() > (move.p||1)){log(enemy.name + '`s ' + move.n + ' missed.');return}
      const dmg = Math.max(1, move.d + enemy.atk - Math.floor(active.def/2));
      active.hp -= dmg;
      log(enemy.name + ' used ' + move.n + ' and dealt ' + dmg + ' damage.');
      if(active.hp <= 0){
        active.hp = 0; updateActiveUI(); endBattleLose(); return;
      }
      updateActiveUI();
    }

    function updateEnemyHP(){
      const pct = Math.max(0,(GAME.enemy.hp/ GAME.enemy.hpMax)*100);
      enemyHP.style.width = pct + '%';
    }

    function endBattleWin(){
      log('You defeated ' + GAME.enemy.name + '. You gain ' + GAME.enemy.exp + ' XP and 10 gold.');
      GAME.gold += 10;
      // simple catch chance for post-battle capture
      GAME.inBattle = false;
      updateActiveUI();
      enemySprite.textContent='❓'; enemyName.textContent='—'; enemyHP.style.width='0%';
      // level up logic
      const active = GAME.team[GAME.activeIdx];
      if(Math.random() < 0.6){ // 60% chance to get item/loot
        GAME.pokeballs += 1; GAME.caught.push({name:GAME.enemy.name});
        log('You found a Ball on the fallen monster and gained 1 Ball.');
      }
      // earn catch as record
      addToPokedex(GAME.enemy);
      saveGameToLocal();
    }

    function endBattleLose(){
      log('Your active monster was defeated. You flee and lose 5 gold.');
      GAME.gold = Math.max(0,GAME.gold-5);
      GAME.inBattle = false; GAME.enemy = null;
      enemySprite.textContent='❓'; enemyName.textContent='—'; enemyHP.style.width='0%';
      // revive with half HP
      const active = GAME.team[GAME.activeIdx]; active.hp = Math.max(1, Math.floor(active.hpMax/2));
      updateActiveUI();
    }

    // bag interactions
    document.getElementById('ballBtn').onclick = ()=>{
      if(!GAME.inBattle){log('Balls can only be used in battle.');return}
      if(GAME.pokeballs<=0){log('No Balls left.');return}
      GAME.pokeballs--;
      const enemy = GAME.enemy; const chance = enemy.catchRate * (enemy.hp/enemy.hpMax);
      const roll = Math.random();
      log('You throw a Ball...');
      if(roll < chance){
        log('Caught ' + enemy.name + '!');
        GAME.caught.push({name:enemy.name});
        addToPokedex(enemy);
        GAME.inBattle = false; GAME.enemy = null;
        enemySprite.textContent='❓'; enemyName.textContent='—'; enemyHP.style.width='0%';
        saveGameToLocal(); updateActiveUI();
      } else { log('It broke free.'); setTimeout(enemyTurn,600); }
      updateActiveUI();
    }

    document.getElementById('potionBtn').onclick = ()=>{
      if(GAME.potions<=0){log('No Potions left.');return}
      const active = GAME.team[GAME.activeIdx];
      if(active.hp>=active.hpMax){log('Active monster already full HP.');return}
      GAME.potions--; active.hp = Math.min(active.hpMax, active.hp + 20);
      log('Used Potion on ' + active.name + '. HP now ' + active.hp + '/' + active.hpMax);
      updateActiveUI();
    }

    document.getElementById('runBtn').onclick = ()=>{
      if(!GAME.inBattle){log('Not in battle.');return}
      if(Math.random() < 0.6){ log('You ran away.'); GAME.inBattle=false; GAME.enemy=null; enemySprite.textContent='❓'; enemyName.textContent='—'; enemyHP.style.width='0%'; }
      else{ log('Failed to run.'); enemyTurn(); }
      updateActiveUI();
    }

    document.getElementById('bagBtn').onclick = ()=>{
      log('Bag: Balls ' + GAME.pokeballs + ', Potions ' + GAME.potions);
    }

    // shop / team / pokedex
    document.getElementById('shopBtn').onclick = ()=>{
      const buy = confirm('Buy 3 Balls for 20 gold?');
      if(buy && GAME.gold>=20){ GAME.gold-=20; GAME.pokeballs+=3; log('Bought 3 Balls.'); updateActiveUI(); saveGameToLocal(); }
      else if(buy){alert('Not enough gold.');}
    }

    document.getElementById('teamBtn').onclick = ()=>{
      const names = GAME.team.map((t,i)=> (i===GAME.activeIdx?'* ':'  ')+i+': '+t.name+' (Lv '+t.level+') HP '+t.hp+'/'+t.hpMax).join('\n');
      alert('Team:\n'+names);
    }

    const POKEDEX = {};
    function addToPokedex(m){ if(!m) return; POKEDEX[m.id] = m.name; document.getElementById('pokedexBtn').textContent = 'Pokedex ('+Object.keys(POKEDEX).length+')'; }
    document.getElementById('pokedexBtn').onclick = ()=>{
      const keys = Object.keys(POKEDEX);
      if(keys.length===0) alert('Pokedex empty.');
      else alert('Pokedex:\n' + keys.map(k=>POKEDEX[k]).join('\n'));
    }

    // save/load
    function saveGameToLocal(){
      const state = {GAME}; localStorage.setItem('mini_monster_save', JSON.stringify(state)); log('Game saved.');
    }
    document.getElementById('saveBtn').onclick = saveGameToLocal;
    document.getElementById('loadBtn').onclick = ()=>{
      const s = localStorage.getItem('mini_monster_save'); if(!s){log('No save found.');return}
      try{const obj = JSON.parse(s); Object.assign(GAME,obj.GAME); updateActiveUI(); log('Save loaded.');}catch(e){log('Load failed.');}
    }

    // initial setup
    (function init(){
      newPlayerStarter(); log('Starter added to your team. Wander to find wild monsters.');
    })();
  </script></body>
</html>

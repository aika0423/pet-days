

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<meta name="theme-color" content="#f8f5f0">

<title>Pet Days</title>

<style>

*{box-sizing:border-box}

body{margin:0;background:#faf8f4;color:#514b45;font-family:-apple-system,BlinkMacSystemFont,"Hiragino Sans",sans-serif}

header{padding:25px 20px 17px;background:#f2eae1}

header small{color:#a18e7d;letter-spacing:2px}

h1{font-family:Georgia,serif;font-size:30px;margin:5px 0}

header p{margin:5px 0;color:#887b70;font-size:13px}

nav{display:flex;background:#fff;border-bottom:1px solid #eee6dd;position:sticky;top:0;z-index:5}

nav button{flex:1;border:0;background:white;padding:15px 2px;color:#988c80;font-size:13px}

nav button.active{color:#9e8069;border-bottom:3px solid #c9aa91;font-weight:bold}

main{padding:18px 14px 80px;max-width:650px;margin:auto}

h2{font-size:19px;margin:8px 0 16px}

.card{background:white;border:1px solid #eee7df;border-radius:17px;padding:15px;margin-bottom:13px;box-shadow:0 3px 12px #66513b08}

button{cursor:pointer;font:inherit}

.primary{background:#b89b83;color:white;border:0;border-radius:12px;padding:11px 15px}

.secondary{background:#f5efe9;color:#806b58;border:0;border-radius:10px;padding:9px 12px}

.danger{background:#f9eeee;color:#b66e6e;border:0;border-radius:9px;padding:7px 10px;font-size:12px}

input,select,textarea{width:100%;padding:12px;border:1px solid #e8ded4;border-radius:10px;background:#fff;color:#514b45;font:inherit;margin:6px 0 13px}

label{font-size:13px;color:#827569}

.row{display:flex;align-items:center;justify-content:space-between;gap:8px}

.muted{color:#a3988d;font-size:12px}

.section{display:none}.section.active{display:block}

.form-actions{display:flex;gap:8px}.form-actions button{flex:1}

.pet{display:flex;align-items:center;gap:13px}

.pet img,.avatar{width:62px;height:62px;border-radius:50%;object-fit:cover;background:#f1e8df;display:grid;place-items:center;font-size:27px;flex-shrink:0}

.pet-info{flex:1;min-width:0}.pet-info strong{font-size:16px}

.view-switch{display:flex;gap:5px;background:#f2ece5;padding:4px;border-radius:12px;margin:14px 0}

.view-switch button{flex:1;border:0;background:transparent;color:#8c7d70;padding:9px 3px;border-radius:9px;font-size:13px}

.view-switch button.active{background:white;color:#80664f;font-weight:bold;box-shadow:0 1px 4px #66513b12}

.month{font-size:18px;font-weight:bold}

.days{display:grid;grid-template-columns:repeat(7,1fr);gap:3px;text-align:center}

.dayname{font-size:11px;color:#a99b8e;padding:8px 0}

.day{min-height:55px;border:0;background:white;border-radius:9px;color:#514b45;padding:5px 1px;font-size:13px;display:flex;flex-direction:column;align-items:center;justify-content:flex-start}

.day.today{background:#f3e8dc}

.day.selected{background:#b89b83;color:white}

.dots{display:flex;gap:3px;justify-content:center;flex-wrap:wrap;margin-top:5px}

.dot{width:5px;height:5px;border-radius:50%}

.event{border-left:4px solid #c9aa91;padding:10px 11px;background:#fcfaf7;border-radius:7px;margin:9px 0}

.event strong{font-size:14px}.event p{font-size:12px;color:#938579;margin:5px 0}

.event-actions{display:flex;gap:6px}

.event-actions button{font-size:11px}

.empty{text-align:center;color:#aa9d91;padding:22px 8px;font-size:13px}

#photoPreview{width:85px;height:85px;border-radius:50%;object-fit:cover;display:none;margin:5px 0 12px}

.week-grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px}

.week-day{background:white;border:1px solid #eee7df;border-radius:9px;min-height:75px;padding:6px 1px;text-align:center;color:#65594f}

.week-day strong{display:block;font-size:13px}

.week-day small{display:block;font-size:10px;color:#a3988d;margin-top:3px}

.week-day.selected{background:#b89b83;color:white}

.week-day.selected small{color:white}

.week-event{font-size:10px;margin:4px 1px 0;padding:3px 1px;border-radius:4px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}

.filter{margin:10px 0}

footer{text-align:center;color:#b5a89b;font-size:11px;padding:20px}

</style>

</head>

<body>

<header>

<small>MY LITTLE FAMILY</small>

<h1>Pet Days 🐾</h1>

<p>大切な家族との毎日を、ひとつずつ。</p>

</header>

<nav>

<button class="active" onclick="showTab('home',this)">🏠 ホーム</button>

<button onclick="showTab('calendar',this)">🗓️ カレンダー</button>

<button onclick="showTab('pets',this)">🐾 ペット</button>

</nav>

<main>

<section id="home" class="section active">

<h2>今日の予定 ☁️</h2>

<div class="card">

<div class="muted" id="todayLabel"></div>

<div id="todayEvents"></div>

</div>

<div class="row"><h2>うちの子たち</h2><button class="secondary" onclick="showTab('pets',document.querySelectorAll('nav button')[2])">一覧を見る</button></div>

<div id="homePets"></div>

</section>

<section id="calendar" class="section">

<div class="row">

<button class="secondary" onclick="movePeriod(-1)">‹</button>

<div class="month" id="periodLabel"></div>

<button class="secondary" onclick="movePeriod(1)">›</button>

</div>

<div class="view-switch">

<button id="monthBtn" class="active" onclick="setView('month')">月</button>

<button id="weekBtn" onclick="setView('week')">週</button>

<button id="listBtn" onclick="setView('list')">一覧</button>

</div>

<div class="filter">

<label>ペットで絞り込み</label>

<select id="petFilter" onchange="renderCalendar()"><option value="all">すべてのペット</option></select>

</div>

<div id="monthView">

<div class="card"><div class="days" id="calendarGrid"></div></div>

</div>

<div id="weekView" style="display:none">

<div class="week-grid" id="weekGrid"></div>

</div>

<div id="listView" style="display:none"></div>

<div class="row" style="margin-top:15px">

<h2 id="selectedLabel"></h2>

<button class="primary" onclick="openEvent()">＋ 予定追加</button>

</div>

<div id="selectedEvents"></div>

</section>

<section id="pets" class="section">

<div class="row"><h2>うちの子プロフィール</h2><button class="primary" onclick="openPet()">＋ 追加</button></div>

<div id="petList"></div>

</section>

<section id="petForm" class="section">

<h2>🐾 新しい家族を登録</h2>

<div class="card">

<label>写真を選ぶ</label><input type="file" id="photo" accept="image/*" onchange="previewPhoto(event)">

<img id="photoPreview">

<label>名前 *</label><input id="petName" placeholder="例：モカ">

<label>種類</label>

<select id="petType"><option>犬</option><option>猫</option><option>うさぎ</option><option>鳥</option><option>ハムスター</option><option>チンチラ</option><option>亀</option><option>その他</option></select>

<label>誕生日</label><input type="date" id="petBirthday">

<label>性別</label>

<select id="petGender"><option>未設定</option><option>男の子</option><option>女の子</option></select>

<div class="form-actions">

<button class="secondary" onclick="backToPets()">戻る</button>

<button class="primary" onclick="savePet()">保存する</button>

</div>

</div>

</section>

<section id="eventForm" class="section">

<h2 id="eventFormTitle">🗓️ 予定を追加</h2>

<div class="card">

<label>予定の名前 *</label><input id="eventTitle" placeholder="例：病院・ワクチン・トリミング">

<label>ペット</label><select id="eventPet"></select>

<label>日付</label><input type="date" id="eventDate">

<label>時間</label><input type="time" id="eventTime">

<label>カテゴリー</label>

<select id="eventCategory"><option>病院</option><option>お薬</option><option>トリミング</option><option>ごはん</option><option>お手入れ</option><option>その他</option></select>

<label>メモ</label><textarea id="eventMemo" rows="3" placeholder="内容など"></textarea>

<div class="form-actions">

<button class="secondary" onclick="backToCalendar()">戻る</button>

<button class="primary" onclick="saveEvent()">予定を保存</button>

</div>

</div>

</section>

<footer>Pet Days · with love 🐾</footer>

</main>

<script>

const $=id=>document.getElementById(id);

let pets=JSON.parse(localStorage.getItem('pd_pets')||'[]');

let events=JSON.parse(localStorage.getItem('pd_events')||'[]');

let current=new Date();

let selected=new Date();

let photoData='';

let editingEventId=null;

let calendarView='month';

const colors=['#d8a5a5','#9eb8a2','#a8b5d1','#d6b17d','#b9a1c9','#8eb9bd','#d39c79','#b6ad82'];

const todayKey=d=>`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;

const parseDate=s=>new Date(s+'T12:00:00');

const addDays=(d,n)=>{let x=new Date(d);x.setDate(x.getDate()+n);return x};

const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

function persist(){

 try{localStorage.setItem('pd_pets',JSON.stringify(pets));localStorage.setItem('pd_events',JSON.stringify(events))}

 catch(e){alert('保存容量がいっぱいです。写真を小さくして再度お試しください')}

}

function petColor(p){return p.color||colors[Math.max(0,pets.findIndex(x=>String(x.id)===String(p.id)))%colors.length]}

function petFor(e){return pets.find(p=>String(p.id)===String(e.petId))}

function filteredEvents(){

 const f=$('petFilter').value;

 return events.filter(e=>f==='all'||String(e.petId)===f);

}

function showTab(id,btn){

 document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));

 $(id).classList.add('active');

 document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));

 if(btn)btn.classList.add('active');

 render();

}

function previewPhoto(e){

 const file=e.target.files[0];if(!file)return;

 const reader=new FileReader();

 reader.onload=ev=>{

  const img=new Image();

  img.onload=()=>{

   const canvas=document.createElement('canvas');

   const scale=Math.min(1,500/Math.max(img.width,img.height));

   canvas.width=img.width*scale;canvas.height=img.height*scale;

   canvas.getContext('2d').drawImage(img,0,0,canvas.width,canvas.height);

   photoData=canvas.toDataURL('image/jpeg',0.7);

   $('photoPreview').src=photoData;$('photoPreview').style.display='block';

  };

  img.src=ev.target.result;

 };

 reader.readAsDataURL(file);

}

function openPet(){

 photoData='';$('petName').value='';$('petBirthday').value='';

 $('petGender').value='未設定';$('petType').value='犬';

 $('photoPreview').style.display='none';$('photo').value='';

 showTab('petForm');

}

function savePet(){

 const name=$('petName').value.trim();

 if(!name){alert('名前を入力してね');return}

 pets.push({id:Date.now(),name,type:$('petType').value,birthday:$('petBirthday').value,gender:$('petGender').value,photo:photoData,color:colors[pets.length%colors.length]});

 persist();showTab('pets',document.querySelectorAll('nav button')[2]);

}

function deletePet(id){

 if(!confirm('このペットと、この子に関連する予定を削除する？'))return;

 pets=pets.filter(p=>String(p.id)!==String(id));

 events=events.filter(e=>String(e.petId)!==String(id));

 persist();render();

}

function petImage(p){

 return p.photo?`<img src="${p.photo}" alt="">`:`<div class="avatar">${p.type==='犬'?'🐶':p.type==='猫'?'🐱':p.type==='うさぎ'?'🐰':p.type==='亀'?'🐢':'🐾'}</div>`;

}

function petCard(p){

 return `<div class="card"><div class="pet">${petImage(p)}<div class="pet-info"><strong>${esc(p.name)}</strong><div class="muted">${esc(p.type)} · ${esc(p.gender||'')}</div>${p.birthday?`<div class="muted">誕生日：${esc(p.birthday)}</div>`:''}<div class="muted"><span style="display:inline-block;width:9px;height:9px;border-radius:50%;background:${petColor(p)}"></span> 予定カラー</div></div><button class="danger" onclick="deletePet('${String(p.id)}')">削除</button></div></div>`;

}

function refreshPetOptions(){

 const old=$('petFilter').value;

 $('petFilter').innerHTML='<option value="all">すべてのペット</option>'+pets.map(p=>`<option value="${esc(p.id)}">${esc(p.name)}</option>`).join('');

 if([...$('petFilter').options].some(o=>o.value===old))$('petFilter').value=old;

 $('eventPet').innerHTML='<option value="">ペットを選択</option>'+pets.map(p=>`<option value="${esc(p.id)}">${esc(p.name)}</option>`).join('');

}

function openEvent(id=null){

 editingEventId=id;

 refreshPetOptions();

 const e=id===null?null:events.find(x=>String(x.id)===String(id));

 $('eventFormTitle').textContent=e?'📝 予定を編集':'🗓️ 予定を追加';

 $('eventTitle').value=e?.title||'';

 $('eventPet').value=e?.petId??'';

 $('eventDate').value=e?.date||todayKey(selected);

 $('eventTime').value=e?.time||'';

 $('eventCategory').value=e?.category||'病院';

 $('eventMemo').value=e?.memo||'';

 showTab('eventForm');

}

function saveEvent(){

 const title=$('eventTitle').value.trim();

 if(!title){alert('予定の名前を入力してね');return}

 const data={title,petId:$('eventPet').value,date:$('eventDate').value,time:$('eventTime').value,category:$('eventCategory').value,memo:$('eventMemo').value};

 if(!data.date){alert('日付を選んでね');return}

 if(editingEventId!==null){

  const i=events.findIndex(e=>String(e.id)===String(editingEventId));

  if(i>=0)events[i]={...events[i],...data};

 }else{events.push({id:Date.now(),...data})}

 selected=parseDate(data.date);current=new Date(selected.getFullYear(),selected.getMonth(),1);

 persist();backToCalendar();

}

function deleteEvent(id){

 if(!confirm('この予定を削除する？'))return;

 events=events.filter(e=>String(e.id)!==String(id));persist();render();

}

function eventCard(e){

 const p=petFor(e),color=p?petColor(p):'#c9aa91';

 return `<div class="event" style="border-left-color:${color}"><div class="row"><strong>${esc(e.title)}</strong><div class="event-actions"><button class="secondary" onclick="openEvent('${String(e.id)}')">編集</button><button class="danger" onclick="deleteEvent('${String(e.id)}')">削除</button></div></div><p>${esc(e.time||'時間未設定')} · ${esc(e.category||'その他')} · ${esc(p?p.name:'ペット未指定')}</p>${e.memo?`<p>${esc(e.memo)}</p>`:''}</div>`;

}

function setView(v){

 calendarView=v;

 ['month','week','list'].forEach(x=>{$(x+'Btn').classList.toggle('active',x===v);$(x+'View').style.display=x===v?'block':'none'});

 renderCalendar();

}

function movePeriod(n){

 if(calendarView==='month')current=new Date(current.getFullYear(),current.getMonth()+n,1);

 else if(calendarView==='week')selected=addDays(selected,n*7);

 else selected=addDays(selected,n*7);

 renderCalendar();

}

function selectDay(key){

 selected=parseDate(key);

 current=new Date(selected.getFullYear(),selected.getMonth(),1);

 renderCalendar();

}

function renderCalendar(){

 refreshPetOptions();

 const list=filteredEvents();

 const y=current.getFullYear(),m=current.getMonth();

 if(calendarView==='month'){

  $('periodLabel').textContent=`${y}年 ${m+1}月`;

  const first=new Date(y,m,1).getDay(),last=new Date(y,m+1,0).getDate();

  let html=['日','月','火','水','木','金','土'].map(x=>`<div class="dayname">${x}</div>`).join('');

  for(let i=0;i<first;i++)html+='<div></div>';

  for(let d=1;d<=last;d++){

   const date=new Date(y,m,d),key=todayKey(date);

   const dayEvents=list.filter(e=>e.date===key);

   const dots=dayEvents.slice(0,4).map(e=>{const p=petFor(e);return `<span class="dot" style="background:${p?petColor(p):'#c9aa91'}"></span>`}).join('');

   const cls=[key===todayKey(new Date())?'today':'',key===todayKey(selected)?'selected':''].join(' ');

   html+=`<button class="day ${cls}" onclick="selectDay('${key}')">${d}<div class="dots">${dots}</div></button>`;

  }

  $('calendarGrid').innerHTML=html;

 }

 if(calendarView==='week'){

  const start=addDays(selected,-selected.getDay());

  $('periodLabel').textContent=`${start.getMonth()+1}/${start.getDate()}〜${addDays(start,6).getMonth()+1}/${addDays(start,6).getDate()}`;

  $('weekGrid').innerHTML=Array.from({length:7},(_,i)=>{

   const d=addDays(start,i),key=todayKey(d),count=list.filter(e=>e.date===key).length;

   return `<button class="week-day ${key===todayKey(selected)?'selected':''}" onclick="selectDay('${key}')"><strong>${['日','月','火','水','木','金','土'][i]}</strong><small>${d.getDate()}日</small><small>${count?count+'件':'-'}</small></button>`;

  }).join('');

 }

 if(calendarView==='list'){

  $('periodLabel').textContent='予定一覧';

  const upcoming=list.filter(e=>e.date>=todayKey(selected)).sort((a,b)=>(a.date+(a.time||'')).localeCompare(b.date+(b.time||'')));

  $('listView').innerHTML=upcoming.length?upcoming.map(e=>`<div class="card"><div class="muted">${esc(e.date)}</div>${eventCard(e)}</div>`).join(''):'<div class="card empty">これからの予定はまだないよ 🌷</div>';

 }

 renderSelected();

}

function renderSelected(){

 const key=todayKey(selected),list=filteredEvents().filter(e=>e.date===key).sort((a,b)=>(a.time||'').localeCompare(b.time||''));

 $('selectedLabel').textContent=`${selected.getMonth()+1}月${selected.getDate()}日の予定`;

 $('selectedEvents').innerHTML=list.length?list.map(eventCard).join(''):'<div class="card empty">この日の予定はまだないよ ☁️</div>';

}

function backToPets(){showTab('pets',document.querySelectorAll('nav button')[2])}

function backToCalendar(){showTab('calendar',document.querySelectorAll('nav button')[1])}

function render(){

 $('todayLabel').textContent=new Date().toLocaleDateString('ja-JP',{year:'numeric',month:'long',day:'numeric',weekday:'long'});

 const key=todayKey(new Date());

 const today=events.filter(e=>e.date===key).sort((a,b)=>(a.time||'').localeCompare(b.time||''));

 $('todayEvents').innerHTML=today.length?today.map(eventCard).join(''):'<div class="empty">今日はまだ予定がないよ 🌷</div>';

 $('homePets').innerHTML=pets.length?pets.slice(0,4).map(petCard).join(''):'<div class="card empty">まだペットが登録されていないよ 🐾<br>「ペット」から登録してね</div>';

 $('petList').innerHTML=pets.length?pets.map(petCard).join(''):'<div class="card empty">最初の家族を登録してみよう！</div>';

 renderCalendar();

}

render();

</script>

</body>

</html>

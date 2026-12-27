
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#101827">
<title>TEXTPRESS</title>
<style>
:root{color-scheme:dark;--bg:#0b1220;--panel:#131f32;--line:#263750;--blue:#2788e8;--muted:#9aabc2}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:#eef5ff;font:15px system-ui,Arial}
main{max-width:760px;margin:auto;padding:18px}
header{display:flex;align-items:center;gap:12px;padding:12px 0 20px}
.logo{background:#176bb4;border-radius:15px;padding:12px;font-size:23px}
h1{font-size:22px;margin:0}
small,.muted{color:var(--muted)}
.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:16px;margin:12px 0}
input,button,textarea{font:inherit;border-radius:10px;padding:12px;width:100%;border:1px solid var(--line);background:#0c1728;color:#fff;margin:5px 0}
button{background:var(--blue);border:0;font-weight:650;cursor:pointer}
button.secondary{background:#263750}
.row{display:flex;gap:8px}
.row>*{flex:1;min-width:0}
.hidden{display:none!important}
#chatlist button{background:#1a2b43;text-align:left;margin:4px 0}
.msg{padding:10px 12px;border-radius:14px;margin:8px 0;max-width:85%;background:#23344d;white-space:pre-wrap;overflow-wrap:anywhere}
.mine{margin-left:auto;background:#176bb4}
#messages{height:42vh;min-height:220px;overflow:auto;border:1px solid var(--line);border-radius:12px;padding:10px}
.pill{display:inline-block;padding:3px 8px;border-radius:20px;background:#203b58;color:#b9dcff;font-size:12px}
.notice{font-size:13px;color:var(--muted);line-height:1.5}
.status{min-height:20px;color:#9bd4ff}
</style>
</head>
<body>
<main>

<header>
<div class="logo">🔐</div>
<div>
<h1>TEXTPRESS</h1>
<small>Private conversations • Contact codes • Live chat</small>
</div>
</header>

<div class="card notice">
TEXTPRESS is a starter messaging app. Messages are sent through a hosted database; they are not end-to-end encrypted. Only share messages with people you trust. Never share passwords or verification codes.
</div>

<section id="setup" class="card">
<h3>Connect your TEXTPRESS service</h3>
<p class="notice">Paste your Supabase Project URL and anon/public key.</p>
<input id="supabaseUrl" placeholder="Supabase Project URL">
<input id="supabaseKey" placeholder="Supabase anon / publishable key">
<button id="connect">Connect</button>
<div class="status" id="setupStatus"></div>
</section>

<section id="auth" class="card hidden">
<h3>Sign in or create account</h3>
<input id="email" type="email" placeholder="Email address">
<input id="password" type="password" placeholder="Password (at least 8 characters)">
<div class="row">
<button id="signup">Create account</button>
<button class="secondary" id="login">Sign in</button>
</div>
<div class="status" id="authStatus"></div>
</section>

<section id="app" class="hidden">

<div class="card">
<div class="row" style="align-items:center">
<div>
<b id="who"></b>
<div class="notice">Your invite code: <span class="pill" id="mycode">…</span></div>
</div>
<button class="secondary" id="logout" style="max-width:110px">Sign out</button>
</div>
</div>

<div class="card">
<h3>Add a contact</h3>
<p class="notice">Ask the other person for their TEXTPRESS invite code. Only add people you know.</p>
<div class="row">
<input id="invite" placeholder="Enter invite code">
<button id="sendRequest" style="max-width:120px">Send</button>
</div>
<div class="status" id="contactStatus"></div>
</div>

<div class="card">
<h3>Contact requests</h3>
<div id="requests" class="notice">No requests loaded.</div>
</div>

<div class="card">
<h3>Your contacts</h3>
<div id="chatlist" class="notice">No contacts yet.</div>
</div>

<div id="chat" class="card hidden">
<div class="row" style="align-items:center">
<h3 id="chatTitle">Conversation</h3>
<button class="secondary" id="back" style="max-width:90px">Close</button>
</div>
<div id="messages"></div>
<textarea id="messageText" rows="2" placeholder="Write a message…"></textarea>
<div class="row">
<button id="sendMessage">Send message</button>
<button class="secondary" id="encodeToggle">Encode text</button>
</div>
<div class="notice" id="chatStatus"></div>
</div>

</section>

<div class="notice" style="padding:12px 2px">
Safety: use a unique password, don't share personal information with strangers, and only communicate with people you trust. This starter does not include blocking, reporting, or end-to-end encryption yet.
</div>

</main>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>

let sb=null,user=null,current=null,channel=null,contacts=[];

const $=id=>document.getElementById(id);
const show=(id,on=true)=>$(id).classList.toggle('hidden',!on);

function status(id,msg){
 $(id).textContent=msg;
}

function esc(s){
 return String(s).replace(/[&<>"']/g,c=>({
 '&':'&amp;',
 '<':'&lt;',
 '>':'&gt;',
 '"':'&quot;',
 "'":'&#39;'
 }[c]));
}

$('connect').onclick=async()=>{
 const url=$('supabaseUrl').value.trim();
 const key=$('supabaseKey').value.trim();

 if(!url||!key){
   status('setupStatus','Enter both project settings.');
   return;
 }

 try{
   sb=window.supabase.createClient(url,key);
   let {data,error}=await sb.auth.getSession();
   if(error)throw error;

   localStorage.setItem('cl_url',url);
   localStorage.setItem('cl_key',key);

   show('auth');
   show('setup',false);

   status('authStatus','Service connected. Sign in or create an account.');

   if(data.session){
     user=data.session.user;
     await startApp();
   }

 }catch(e){
   status('setupStatus',e.message);
 }
};

if(localStorage.getItem('cl_url')&&localStorage.getItem('cl_key')){
 $('supabaseUrl').value=localStorage.getItem('cl_url');
 $('supabaseKey').value=localStorage.getItem('cl_key');
}

$('signup').onclick=async()=>{
 if(!sb)return;

 let {data,error}=await sb.auth.signUp({
   email:$('email').value.trim(),
   password:$('password').value
 });

 status('authStatus',error?error.message:
   (data.session?'Account created.':'Account created. Check your email to confirm, then sign in.'));
};

$('login').onclick=async()=>{
 if(!sb)return;

 let {data,error}=await sb.auth.signInWithPassword({
   email:$('email').value.trim(),
   password:$('password').value
 });

 if(error){
   status('authStatus',error.message);
   return;
 }

 user=data.user;
 await startApp();
};

$('logout').onclick=async()=>{
 if(channel)await sb.removeChannel(channel);

 await sb.auth.signOut();

 user=null;
 current=null;

 show('app',false);
 show('auth');
};

async function startApp(){

 show('auth',false);
 show('app');

 $('who').textContent=user.email||'TEXTPRESS user';

 let {data:profile,error}=await sb.from('profiles')
   .select('invite_code,username')
   .eq('id',user.id)
   .single();

 if(error){
   status('contactStatus','Profile not ready. Check your database setup.');
   return;
 }

 $('mycode').textContent=profile.invite_code;

 await loadRequests();
 await loadContacts();

 sb.channel('cl-incoming-'+user.id)
   .on('postgres_changes',{
     event:'*',
     schema:'public',
     table:'friend_requests',
     filter:'receiver_id=eq.'+user.id
   },()=>loadRequests())
   .subscribe();

 sb.channel('cl-contacts-'+user.id)
   .on('postgres_changes',{
     event:'*',
     schema:'public',
     table:'contacts',
     filter:'user_id=eq.'+user.id
   },()=>loadContacts())
   .subscribe();
}

$('sendRequest').onclick=async()=>{

 let code=$('invite').value.trim().toUpperCase();

 if(!code)return;

 let {data:p,error}=await sb.from('profiles')
   .select('id')
   .eq('invite_code',code)
   .single();

 if(error||!p){
   status('contactStatus','Invite code not found. Check it with your contact.');
   return;
 }

 if(p.id===user.id){
   status('contactStatus','You cannot add yourself.');
   return;
 }

 let {error:e}=await sb.from('friend_requests').insert({
   sender_id:user.id,
   receiver_id:p.id
 });

 status('contactStatus',e?e.message:'Contact request sent.');

 if(!e)$('invite').value='';
};

async function loadRequests(){

 let {data,error}=await sb.from('friend_requests')
   .select('id,sender_id,profiles!friend_requests_sender_id_fkey(username)')
   .eq('receiver_id',user.id)
   .eq('status','pending');

 if(error){
   $('requests').textContent='Requests unavailable: '+error.message;
   return;
 }

 $('requests').innerHTML=data.length
 ?data.map(r=>`<div class="row">
     <span>${esc(r.profiles?.username||'TEXTPRESS user')}</span>
     <button data-accept="${r.id}" style="max-width:110px">Accept</button>
   </div>`).join('')
 :'No pending requests.';

 document.querySelectorAll('[data-accept]').forEach(b=>{
   b.onclick=async()=>{

     let {error}=await sb.from('friend_requests')
       .update({status:'accepted'})
       .eq('id',b.dataset.accept);

     if(error){
       status('contactStatus',error.message);
     }else{
       await loadRequests();
       await loadContacts();
       status('contactStatus','Contact added successfully.');
     }
   };
 });
}

async function loadContacts(){

 let {data,error}=await sb.from('contacts')
   .select('contact_id,profiles!contacts_contact_id_fkey(id,username)')
   .eq('user_id',user.id);

 if(error){
   $('chatlist').textContent='Contacts unavailable: '+error.message;
   return;
 }

 contacts=(data||[]).map(x=>x.profiles).filter(Boolean);

 $('chatlist').innerHTML=contacts.length
 ?contacts.map(c=>`<button data-contact="${c.id}">💬 ${esc(c.username||'TEXTPRESS contact')}</button>`).join('')
 :'No contacts yet. Share your invite code or add someone using theirs.';

 document.querySelectorAll('[data-contact]').forEach(b=>{
   b.onclick=()=>openChat(contacts.find(c=>c.id===b.dataset.contact));
 });
}

async function openChat(c){

 if(!c)return;

 current=c;
 show('chat');

 $('chatTitle').textContent=c.username||'Conversation';

 await loadMessages();

 if(channel)await sb.removeChannel(channel);

 channel=sb.channel('cl-chat-'+user.id+'-'+c.id)
   .on('postgres_changes',{
     event:'INSERT',
     schema:'public',
     table:'messages'
   },p=>{
     if(
       (p.new.sender_id===user.id&&p.new.receiver_id===c.id)||
       (p.new.sender_id===c.id&&p.new.receiver_id===user.id)
     ){
       loadMessages();
     }
   })
   .subscribe();
}

async function loadMessages(){

 if(!current)return;

 let {data,error}=await sb.from('messages')
   .select('id,sender_id,receiver_id,body,created_at')
   .or(`and(sender_id.eq.${user.id},receiver_id.eq.${current.id}),and(sender_id.eq.${current.id},receiver_id.eq.${user.id})`)
   .order('created_at');

 if(error){
   $('messages').textContent=error.message;
   return;
 }

 $('messages').innerHTML=(data||[]).map(m=>
   `<div class="msg ${m.sender_id===user.id?'mine':''}">
     ${esc(m.body)}
     <div class="notice">${new Date(m.created_at).toLocaleString()}</div>
   </div>`
 ).join('');

 $('messages').scrollTop=$('messages').scrollHeight;
}

$('sendMessage').onclick=async()=>{

 let body=$('messageText').value.trim();

 if(!body||!current)return;

 if(body.length>2000){
   status('chatStatus','Please keep messages under 2,000 characters.');
   return;
 }

 let {error}=await sb.from('messages').insert({
   sender_id:user.id,
   receiver_id:current.id,
   body
 });

 if(error){
   status('chatStatus',error.message);
 }else{
   $('messageText').value='';
   status('chatStatus','Sent.');
   await loadMessages();
 }
};

$('encodeToggle').onclick=()=>{

 let s=$('messageText').value;

 if(!s)return;

 let shift=3;

 $('messageText').value=s.replace(/[a-z]/gi,c=>
   String.fromCharCode(
     (c.charCodeAt(0)<=90?65:97)+
     (c.charCodeAt(0)-(c.charCodeAt(0)<=90?65:97)+shift)%26
   )
 );

 status('chatStatus','Encoded with shift 3. Tell your contact the same key.');
};

$('back').onclick=async()=>{

 show('chat',false);
 current=null;

 if(channel){
   await sb.removeChannel(channel);
   channel=null;
 }
};

</script>
</body>
</html>

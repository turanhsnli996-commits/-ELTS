<!doctype html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>English Exam A1–C2</title>
<style>
body{font:17px/1.5 system-ui,sans-serif;max-width:620px;margin:auto;padding:16px;background:#fff;color:#111}
.c{border:2px solid #ccd;border-radius:12px;padding:12px;margin:10px 0}
button,input[type=text]{font:inherit;padding:10px;margin:5px 0;width:100%;box-sizing:border-box}
label{display:block}
</style>
<main id="m"></main>
<script>
const T=[
["Səviyyə","Dil","Başla","Sualların sayı","Mətn","Qrammatika","Bitir","Nəticə","Ana menyu"],
["Seviye","Dil","Başla","Soru sayısı","Metin","Dil bilgisi","Bitir","Sonuç","Ana menü"],
["Уровень","Язык","Начать","Число вопросов","Текст","Грамматика","Завершить","Результат","Главное меню"]];
const LANG=["Azərbaycanca","Türkcə","Русский"],LV=["A1","A2","B1","B2","C1","C2"];
const NAMES="Tom,Anna,Leyla,Murad,Emma,Jack,Nigar,Omar,Sara,Daniel,Aysel,Lucas".split(",");
/* sentence ~ question ~ possible values ({} = value, @ = name) */
const FACTS={
A:`@ is {} years old.~How old is @?~nine,ten,eleven,twelve,thirteen
@ lives in a {} house.~What colour is @'s house?~white,green,blue,yellow,red
The house is near a {}.~What is the house near?~park,school,river,shop,bank
@ gets up at {} o'clock.~When does @ get up (… o'clock)?~six,seven,eight,nine
For breakfast @ eats {}.~What does @ eat for breakfast?~eggs,bread,cheese,rice,soup
@ drinks {} in the morning.~What does @ drink?~milk,tea,water,juice,cocoa
@ goes to school by {}.~How does @ go to school?~bus,car,bike,train,metro
@'s favourite lesson is {}.~What is @'s favourite lesson?~maths,music,art,history,science
@ has a pet {}.~What pet does @ have?~cat,dog,rabbit,parrot,fish
The pet's name is {}.~What is the pet's name?~Max,Luna,Bella,Rocky,Coco
@'s mother is a {}.~What is @'s mother's job?~doctor,teacher,nurse,cook,pilot
@'s father is a {}.~What is @'s father's job?~driver,farmer,dentist,painter,builder
@ has {} cousins.~How many cousins does @ have?~two,three,four,five,six
On Sunday @ visits a {}.~Where does @ go on Sunday?~museum,zoo,farm,market,library
@ likes playing {}.~What does @ like playing?~football,chess,tennis,volleyball,basketball
@'s favourite fruit is the {}.~Which fruit does @ like best?~apple,banana,orange,pear,peach
@ has a {} bag.~What colour is @'s bag?~black,pink,brown,purple,grey
In summer @ goes to the {}.~Where does @ go in summer?~sea,mountains,village,forest,lake
@'s birthday is in {}.~In which month is @'s birthday?~May,June,July,March,April
In the evening @ reads a {}.~What does @ read in the evening?~book,magazine,comic,newspaper,poem
@ can play the {}.~What can @ play?~piano,guitar,violin,drum,flute
@'s best friend is {}.~Who is @'s best friend?~Ali,Mia,Kamal,Lily,Nina
@ goes to bed at {} o'clock.~When does @ go to bed (… o'clock)?~nine,ten,eleven,eight`,
B:`@ moved to {} last year.~Where did @ move?~London,Istanbul,Madrid,Berlin,Rome
Before moving, @ had lived in a small {}.~Where had @ lived before?~village,town,port,valley,suburb
@ works as a {}.~What is @'s job?~journalist,engineer,translator,architect,photographer
The office is on the {} floor.~Which floor is the office on?~second,third,fourth,fifth,sixth
@ usually commutes by {}.~How does @ commute?~tram,bicycle,ferry,metro,bus
The journey takes {} minutes.~How many minutes does the journey take?~fifteen,twenty,thirty,forty,fifty
At first, the biggest difficulty was the {}.~What was the biggest difficulty at first?~language,weather,noise,traffic,food
A colleague called {} offered to help.~Who offered to help?~David,Elena,Marco,Julia,Peter
Together they joined a {} club.~What kind of club did they join?~hiking,cooking,photography,chess,drama
The club meets every {}.~On which day does the club meet?~Monday,Tuesday,Thursday,Friday,Saturday
@ has been saving money to buy a {}.~What is @ saving for?~camera,laptop,scooter,piano,tent
To relax, @ enjoys {}.~What does @ do to relax?~gardening,swimming,painting,jogging,baking
@ recently gave up {}.~What did @ give up recently?~coffee,sugar,television,smoking,snacks
Next spring @ plans to visit {}.~Which country does @ plan to visit?~Japan,Norway,Egypt,Brazil,Canada
@ is taking an evening course in {}.~What is @ studying in the evenings?~economics,design,Spanish,programming,biology
The course lasts {} months.~How many months does the course last?~three,four,six,eight,nine
The neighbours are very {}.~How are the neighbours described?~friendly,quiet,curious,generous,helpful
The flat has a view of the {}.~What can be seen from the flat?~harbour,castle,cathedral,stadium,gardens
@ once lost a {} on the way to work.~What did @ once lose?~wallet,passport,umbrella,phone,key
A {} returned it the next day.~Who returned it?~stranger,student,waiter,policeman,neighbour
The best thing about the city is its {}.~What is the best thing about the city?~museums,markets,parks,theatres,cafés
@ phones home every {}.~How often does @ phone home?~day,evening,weekend,week,fortnight
In the future @ hopes to open a {}.~What does @ hope to open?~bakery,studio,bookshop,school,restaurant`,
C:`Dr @ specialises in {}.~What is Dr @'s field?~ecology,linguistics,neuroscience,archaeology,astronomy
The current project is funded by a {}.~Who funds the project?~university,charity,foundation,ministry,consortium
It was launched in {}.~In which year was it launched?~2015,2017,2019,2021,2023
The team initially consisted of {} researchers.~How many researchers were there initially?~four,five,seven,nine,twelve
Fieldwork was carried out in {}.~Where was the fieldwork carried out?~Iceland,Peru,Mongolia,Kenya,Chile
The principal obstacle proved to be {}.~What was the principal obstacle?~bureaucracy,funding,weather,contamination,scepticism
Early findings were regarded as {}.~How were early findings regarded?~inconclusive,controversial,promising,implausible,trivial
The data were gathered through {}.~How were the data gathered?~interviews,sensors,surveys,excavations,satellites
Dr @ insists that any conclusion remain {}.~What should conclusions remain, according to Dr @?~provisional,transparent,cautious,testable,impartial
The first paper was rejected owing to a {} sample.~What kind of sample led to rejection?~small,biased,narrow,flawed,dated
A rival group had reached the {} conclusion.~How did the rival group's conclusion compare?~opposite,identical,similar,contrary,same
The turning point was an {} discovery.~The turning point was an … discovery.~unexpected,accidental,overlooked,inadvertent,unforeseen
Public reaction was largely {}.~What was the public reaction?~indifferent,enthusiastic,hostile,ambivalent,supportive
Critics questioned the study's {}.~What did critics question?~methodology,ethics,relevance,accuracy,objectivity
The results have implications for {}.~Which area do the results affect?~education,healthcare,agriculture,conservation,policy
A follow-up will last a further {} years.~How many more years will the follow-up last?~two,three,five,six,ten
Dr @ regards collaboration as {}.~How does Dr @ regard collaboration?~indispensable,challenging,rewarding,overrated,essential
The equipment was borrowed from a {}.~Where was the equipment borrowed from?~museum,hospital,laboratory,observatory,company
The archive had been {} for decades.~What had happened to the archive for decades?~neglected,sealed,forgotten,restricted,misplaced
Volunteers contributed mainly by {} records.~What did volunteers mainly do with records?~transcribing,sorting,scanning,verifying,translating
The final report is due in {}.~In which month is the final report due?~January,March,June,September,November
Its tone is deliberately {}.~What tone does the report take?~measured,optimistic,critical,neutral,modest
Dr @'s next ambition is to write a {}.~What does Dr @ want to write next?~monograph,textbook,memoir,manual,documentary`};
const G=[
"I ___ a pupil.|am|is|are;She ___ two cats.|has|have|is;They ___ at home.|are|is|am;This is ___ egg.|an|a|two;He ___ tea.|likes|like|liking;There ___ a pen here.|is|are|be;___ you swim?|Can|Are|Is",
"We ___ TV yesterday.|watched|watch|watching;She is ___ than me.|taller|tall|tallest;Look! He ___.|is running|runs|run;How ___ milk is there?|much|many|few;I ___ to Baku last week.|went|go|gone;You ___ wear a helmet.|must|are|has;He ___ born in May.|was|is being|were",
"I have ___ here for years.|lived|live|living;If it rains, we ___ inside.|will stay|stayed|would stay;This house ___ in 1990.|was built|built|has build;She asked where I ___.|lived|do live|am live;I enjoy ___.|reading|to read|read;He has worked here ___ 2020.|since|for|from;You ___ see a doctor.|should|would to|ought",
"If I ___ rich, I would travel.|were|am|will be;By noon we ___ finished.|had|have been|were;She said she ___ tired.|was|is being|has;The road ___ now.|is being repaired|is repairing|repairs;I wish I ___ more time.|had|have|will have;He is used to ___ early.|getting up|get up|got up;The man ___ car was stolen left.|whose|who|which",
"Not only ___ late, but he forgot.|was he|he was|he is;Had I known, I ___ come.|would have|will have|had;I'd rather you ___ now.|left|leave|will leave;She is said ___ abroad.|to have moved|that moved|moving;Hardly ___ sat down when it rang.|had I|I had|did I;It's high time we ___.|went|go|will go;___ the rain, we went out.|Despite|Although|However",
"___ it not for you, I'd fail.|Were|Was|If;So absurd ___ that all laughed.|was the claim|the claim was|did the claim;I insist that he ___ present.|be|will be|being;Seldom ___ such skill.|have I seen|I have seen|I saw;Come what ___, we will go.|may|will|might be;Little ___ what awaited her.|did she know|she knew|knew she;Lest he ___ late, he ran.|be|will be|would be"];
const $=document.getElementById("m");
let lg=0,lv="A1";
const t=i=>T[lg][i];
const mix=a=>a.map(v=>[Math.random(),v]).sort((x,y)=>x[0]-y[0]).map(x=>x[1]);
function el(tag,text,cls,to=$){const e=document.createElement(tag);e.textContent=text||"";if(cls)e.className=cls;to.append(e);return e}
function btn(text,fn){el("button",text).onclick=fn}
function pick(title,list,fn){$.textContent="";el("h2",title);list.forEach((v,i)=>btn(v,()=>fn(v,i)));btn("← "+t(8),menu)}
function menu(){$.textContent="";el("h2","🎓 English Exam");
btn(t(0)+": "+lv,()=>pick(t(0),LV,v=>{lv=v;menu()}));
btn(t(1)+": "+LANG[lg],()=>pick(t(1),LANG,(v,i)=>{lg=i;menu()}));
btn(t(2),()=>pick(t(3),[20,30,50],start))}
function start(n){$.textContent="";scrollTo(0,0);
const open=Math.round(n/4),people=mix(NAMES).slice(0,2),all=[];
const facts=FACTS[lv[0]].split("\n").map(r=>r.split("~"));
[n-5-Math.floor((n-5)/2),Math.floor((n-5)/2)].forEach((count,p)=>{
const name=people[p];
const made=mix(facts).slice(0,count).map(([s,q,v])=>{const vals=mix(v.split(","));
return{s:s.replaceAll("@",name).replace("{}",vals[0]),q:q.replaceAll("@",name),key:vals[0],opts:mix(vals.slice(0,3)),part:p}});
all.push(...made)});
const openSet=new Set(mix(all).slice(0,open));
mix(G[LV.indexOf(lv)].split(";")).slice(0,5).forEach(r=>{const[q,key,...w]=r.split("|");all.push({q,key,opts:mix([key,...w]),part:2})});
let num=0;
const list=[];
[0,1,2].forEach(p=>{
el("h3",p<2?t(4)+" "+(p+1)+": "+people[p]:t(5));
const qs=all.filter(x=>x.part===p);
if(p<2)el("div",qs.map(x=>x.s).join(" "),"c");
mix(qs).forEach(x=>{const box=el("div","","c");el("b",++num+". "+x.q,"",box);
let get;
if(openSet.has(x)){const i=el("input","","",box);i.type="text";get=()=>i.value}
else{const rs=x.opts.map(o=>{const l=el("label","","",box),r=el("input","","",l);r.type="radio";r.name="q"+num;r.value=o;l.append(" "+o);return r});get=()=>rs.find(r=>r.checked)?.value||""}
list.push({x,box,get})})});
const done=el("button",t(6));
done.onclick=()=>{let s=0;
list.forEach(({x,box,get})=>{const ok=get().trim().toLowerCase()===x.key.toLowerCase();if(ok)s++;box.style.borderColor=ok?"green":"red";el("p",(ok?"✓ ":"✗ ")+x.key,"",box);box.querySelectorAll("input").forEach(i=>i.disabled=true)});
done.remove();el("h2",t(7)+": "+s+"/"+n+" ("+Math.round(s/n*100)+"%)").scrollIntoView();btn(t(8),menu)}}
menu();
</script>

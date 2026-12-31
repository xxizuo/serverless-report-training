# Code browser · read-only preview of the archive

## alternate/data/seed.json

````json
{"jobs":[{"id":"seed-001","values":[3,5,8],"simulateFailure":false,"status":"done","attempts":1,"completionCount":1,"result":{"count":3,"sum":16,"min":3,"max":8},"error":null}],"keys":{}}
````

## alternate/functions.test.mjs

````js
import test from 'node:test';import assert from 'node:assert/strict';
import {createStore} from './lib/store.mjs';import{createService}from'./lib/service.mjs';import{createApiHandler}from'./functions/api.mjs';import{createWorkerHandler}from'./functions/worker.mjs';
test('API Gateway and queue records run outside HTTP adapter',async()=>{
 const queued=[];const svc=createService(createStore(null),id=>queued.push(id),{delay:1}),api=createApiHandler(svc),worker=createWorkerHandler(svc);
 const r=await api({rawPath:'/api/jobs',requestContext:{http:{method:'POST'}},headers:{'Idempotency-Key':'contract'},body:JSON.stringify({values:[2,3,5],simulateFailure:true})});
 assert.equal(r.statusCode,202);const j=JSON.parse(r.body);assert.deepEqual(queued,[j.id]);
 const event={Records:[{messageId:'m1',body:JSON.stringify({jobId:j.id})}]};
 const fail=await worker(event);assert.deepEqual(fail.batchItemFailures,[{itemIdentifier:'m1'}]);assert.equal(svc.get(j.id).status,'failed');
 svc.retry(j.id);const good=await worker(event);assert.deepEqual(good.batchItemFailures,[]);assert.equal(svc.get(j.id).result.sum,10);
 await worker(event);assert.equal(svc.get(j.id).completionCount,1);
});
````

## alternate/functions/api.mjs

````js
import {fail} from '../lib/service.mjs';
const json=(statusCode,data)=>({statusCode,headers:{'content-type':'application/json; charset=utf-8','cache-control':'no-store'},body:JSON.stringify(data)});
export function createApiHandler(service){
 return async event=>{
  try{
   const method=event.requestContext?.http?.method??event.httpMethod;
   const p=event.rawPath??event.path;
   const headers=Object.fromEntries(Object.entries(event.headers??{}).map(([k,v])=>[k.toLowerCase(),v]));
   if(method==='GET'&&p==='/api/jobs')return json(200,{jobs:service.list()});
   if(method==='POST'&&p==='/api/jobs'){
    let payload;try{payload=JSON.parse(event.body??'');}catch{throw fail(400,'Invalid JSON.');}
    return json(202,service.create(payload,headers['idempotency-key']));
   }
   const match=/^\/api\/jobs\/([A-Za-z0-9_-]{1,100})(\/retry)?$/.exec(p);
   if(match&&method==='GET'&&!match[2])return json(200,service.get(match[1]));
   if(match&&method==='POST'&&match[2])return json(202,service.retry(match[1]));
   return json(404,{error:'Route not found.'});
  }catch(e){return json(e.status??500,{error:e.status?e.message:'Unexpected server failure.'});}
 };
}
````

## alternate/functions/worker.mjs

````js
export function createWorkerHandler(service){
 return async event=>{
  if(!Array.isArray(event.Records))throw new Error('Queue event requires Records array.');
  const results=await Promise.all(event.Records.map(async (record)=>{
   try{
    const {jobId}=JSON.parse(record.body);
    const {statusCode,job}=await service.consume(jobId);
    return {messageId:record.messageId,statusCode,job};
   }catch(error){return {messageId:record.messageId,statusCode:error.status??400,error:error.status?error.message:'Malformed queue record.'};}
  }));
  return {results,batchItemFailures:results.filter(x=>x.statusCode>=500).map(x=>({itemIdentifier:x.messageId}))};
 };
}
````

## alternate/lib/service.mjs

````js
// Alternate implementation: separate keyed transition functions and explicit accumulation.
import {randomUUID} from 'node:crypto';
export function fail(status,message){return Object.assign(new Error(message),{status});}
function byId(state,id){const indexed=new Map(state.jobs.map(j=>[j.id,j]));const job=indexed.get(id);if(!job)throw fail(404,'Job not found.');return job;}
function normalized(raw,key){
 if(typeof key!=='string'||key.length<1||key.length>100||/[^-\w]/.test(key))throw fail(400,'Valid Idempotency-Key required.');
 if(!raw||typeof raw!=='object'||Array.isArray(raw))throw fail(400,'Object required.');
 const xs=raw.values,flag=raw.simulateFailure===undefined?false:raw.simulateFailure;
 if(!Array.isArray(xs)||xs.length===0||xs.length>100||typeof flag!=='boolean')throw fail(400,'Invalid report input.');
 for(const n of xs)if(typeof n!=='number'||Math.trunc(n)!==n||n<0||n>1e6)throw fail(400,'Invalid report input.');
 return {values:[...xs],simulateFailure:flag};
}
function stats(values){let sum=0,min=Infinity,max=-Infinity;for(const v of values){sum+=v;if(v<min)min=v;if(v>max)max=v;}return{count:values.length,sum,min,max};}
export function createService(store,enqueue,{delay=120}={}){
 const get=id=>store.read(s=>byId(s,id)),list=()=>store.read(s=>s.jobs);
 const create=(raw,key)=>{
  const input=normalized(raw,key),fingerprint=JSON.stringify(input);
  const step=store.transaction(s=>{
   const keys=new Map(Object.entries(s.keys)),previous=keys.get(key);
   if(previous){if(previous.fingerprint!==fingerprint)throw fail(409,'Idempotency conflict.');return {job:byId(s,previous.id),send:false};}
   const id=randomUUID(),job={id,...input,status:'queued',attempts:0,completionCount:0,result:null,error:null};
   s.jobs.push(job);keys.set(key,{id,fingerprint});s.keys=Object.fromEntries(keys);return{job,send:true};
  });
  if(step.send)enqueue(step.job.id);return step.job;
 };
 const retry=id=>{
  const step=store.transaction(s=>{const j=byId(s,id);const send=j.status==='failed';if(send){j.status='queued';j.error=null;}return{job:j,send};});
  if(step.send)enqueue(id);return step.job;
 };
 const consume=async id=>{
  const claim=store.transaction(s=>{const j=byId(s,id);if(j.status!=='queued')return null;j.attempts++;j.status='running';return j.attempts;});
  if(claim===null)return{statusCode:200,job:get(id)};
  await new Promise(resolve=>setTimeout(resolve,delay));
  return store.transaction(s=>{
   const j=byId(s,id);let statusCode=200;
   if(j.attempts===claim&&j.status==='running'){
    if(j.simulateFailure&&claim===1){statusCode=503;j.status='failed';j.error='Temporary worker failure; retry report.';}
    else{j.result=stats(j.values);j.status='done';j.error=null;j.completionCount++;}
   }
   return{statusCode,job:j};
  });
 };
 const recover=()=>store.transaction(s=>{const queue=[];for(const j of s.jobs){if(['queued','running'].includes(j.status)){j.status='queued';queue.push(j.id);}}return queue;});
 return{get,list,create,retry,consume,recover};
}
````

## alternate/lib/store.mjs

````js
import fs from 'node:fs';import path from 'node:path';
const init=JSON.parse(fs.readFileSync(new URL('../data/seed.json',import.meta.url),'utf8'));
export function createStore(file){
 let items=new Map(),keys=new Map();
 const load=s=>{items=new Map(s.jobs.map(j=>[j.id,j]));keys=new Map(Object.entries(s.keys));};
 load(file&&fs.existsSync(file)?JSON.parse(fs.readFileSync(file,'utf8')):structuredClone(init));
 const snapshot=()=>({jobs:structuredClone([...items.values()]),keys:structuredClone(Object.fromEntries(keys))});
 return {read(fn){return structuredClone(fn(snapshot()));},transaction(fn){const next=snapshot(),output=fn(next);
 if(file){fs.mkdirSync(path.dirname(file),{recursive:true});fs.writeFileSync(file+'.new',JSON.stringify(next));fs.renameSync(file+'.new',file);}
 load(next);return structuredClone(output);}};
}
````

## alternate/package-lock.json

````json
{
  "name": "async-report-training-alternate",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "async-report-training-alternate",
      "version": "1.0.0",
      "engines": {
        "node": ">=22"
      }
    }
  }
}
````

## alternate/package.json

````json
{
  "name": "async-report-training-alternate",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=22"
  },
  "scripts": {
    "start": "node server.mjs",
    "test": "node --test functions.test.mjs"
  }
}
````

## alternate/public/app.js

````js
const $=id=>document.getElementById(id);
let selected=null,last=null,timer=null,generation=0;
async function call(url,options={}){
 const res=await fetch(url,options);const json=await res.json();if(!res.ok)throw Object.assign(new Error(json.error??('HTTP '+res.status)),{httpStatus:res.status});return json;
}
function show(j){
 $('selected').hidden=true;$('details').hidden=false;
 $('job-id').textContent=j.id;$('job-state').textContent=j.status;$('job-attempts').textContent=j.attempts;
 $('job-result').textContent=j.result?('Total '+j.result.sum+' · Count '+j.result.count+' · Min '+j.result.min+' · Max '+j.result.max):'—';
 $('job-error').textContent=j.error??'';$('retry').hidden=j.status!=='failed';
}
async function refreshHistory(){
 const {jobs}=await call('/api/jobs');const body=$('history');body.replaceChildren();
 for(const j of jobs){
  const tr=document.createElement('tr');
  for(const value of [j.id,j.status,j.result?.sum??'—']){const td=document.createElement('td');td.textContent=value;tr.append(td);}
  const td=document.createElement('td'),button=document.createElement('button');button.textContent='View';button.type='button';button.addEventListener('click',()=>select(j.id));td.append(button);tr.append(td);body.append(tr);
 }
}
async function poll(id,token){
 if(token!==generation)return;
 try{
  const j=await call('/api/jobs/'+encodeURIComponent(id));if(token!==generation)return;show(j);
  if(j.status==='queued'||j.status==='running')timer=setTimeout(()=>poll(id,token),80);
  else await refreshHistory();
 }catch(e){if(token!==generation)return;$('job-error').textContent='Unable to refresh: '+e.message;timer=setTimeout(()=>poll(id,token),500);}
}
function select(id){selected=id;clearTimeout(timer);const token=++generation;poll(id,token);}
function values(){const parts=$('values').value.split(',').map(p=>p.trim());if(parts.some(p=>!/^\d+$/.test(p)))throw new Error('Use comma-separated nonnegative integers.');return parts.map(Number);}
async function submit(repeat){
 const submit=$('submit'),again=$('repeat');submit.disabled=true;again.disabled=true;
 try{
  const payload={values:values(),simulateFailure:$('simulate').checked};
  let key=repeat&&last?last.key:crypto.randomUUID();
  // Preserve the key on ambiguous network failures, and retain it for intentional retries.
  if(!repeat && last?.uncertain && JSON.stringify(last.payload)===JSON.stringify(payload))key=last.key;
  last={key,payload,uncertain:true};
  const j=await call('/api/jobs',{method:'POST',headers:{'content-type':'application/json','idempotency-key':key},body:JSON.stringify(payload)});
  last.uncertain=false;$('message').textContent='Accepted report '+j.id;select(j.id);await refreshHistory();
 }catch(e){if(last&&e.httpStatus!==undefined)last.uncertain=false;$('message').textContent=e.message;}
 finally{submit.disabled=false;again.disabled=!last;}
}
$('create-form').addEventListener('submit',e=>{e.preventDefault();submit(false);});
$('repeat').addEventListener('click',()=>submit(true));
$('retry').addEventListener('click',async()=>{if(!selected)return;const id=selected;$('retry').disabled=true;try{await call('/api/jobs/'+encodeURIComponent(id)+'/retry',{method:'POST'});select(id);}catch(e){$('job-error').textContent=e.message;}finally{$('retry').disabled=false;}});
refreshHistory().catch(e=>$('message').textContent=e.message);
````

## alternate/public/index.html

````html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Report queue | Demo workbench</title><link rel="stylesheet" href="/style.css"></head>
<body><main><header><div><span class="eyebrow">DEMO DATA · LOCAL WORKBENCH</span><h1>Report queue</h1><p>Submit a batch of numbers, watch the report progress and recover a temporary worker failure.</p></div><span class="pill">Local simulation</span></header>
<section class="card"><h2>New report</h2><form id="create-form"><label for="values">Values (comma-separated integers)</label><input id="values" value="2, 3, 5" required autocomplete="off"><label class="check"><input id="simulate" type="checkbox"> Simulate one temporary failure</label><div class="actions"><button type="submit" id="submit">Create report</button><button type="button" id="repeat" class="secondary" disabled>Repeat last submission</button></div></form><p id="message" role="status" aria-live="polite">Enter numbers from 0 to 1,000,000.</p></section>
<section class="card"><h2>Selected report</h2><p id="selected">No report selected.</p><dl id="details" hidden><dt>Job ID</dt><dd id="job-id"></dd><dt>Status</dt><dd id="job-state" aria-live="polite"></dd><dt>Attempts</dt><dd id="job-attempts"></dd><dt>Result</dt><dd id="job-result"></dd></dl><p id="job-error" role="alert"></p><button type="button" id="retry" hidden>Retry report</button></section>
<section class="card"><h2>Report history</h2><p>Previously generated reports remain available.</p><table><thead><tr><th>Job ID</th><th>Status</th><th>Total</th><th>Action</th></tr></thead><tbody id="history"></tbody></table></section></main><script type="module" src="/app.js"></script></body></html>
````

## alternate/public/style.css

````css
:root{font:16px/1.55 system-ui,sans-serif;color:#1b2834;background:#f2f5f6}*{box-sizing:border-box}main{max-width:890px;margin:32px auto;padding:0 18px}header{display:flex;justify-content:space-between;gap:18px;align-items:start;margin-bottom:22px}h1{font-size:34px;margin:5px 0}h2{font-size:20px;margin-top:0}p{margin:8px 0 14px;color:#516374}.eyebrow{font-weight:700;font-size:12px;letter-spacing:1.5px;color:#17685b}.pill{white-space:nowrap;background:#dff0e9;color:#17685b;padding:5px 12px;border-radius:16px;font-size:13px}.card{background:white;border:1px solid #dbe4e7;border-radius:14px;padding:22px;margin:14px 0}label{display:block;font-weight:600;margin:11px 0}input#values{font:inherit;border:1px solid #b7c7cf;border-radius:8px;width:100%;padding:10px}button{font:inherit;font-weight:600;border:0;border-radius:9px;padding:10px 15px;background:#17685b;color:white;cursor:pointer}button.secondary{background:#e6efed;color:#17483f}button:disabled{opacity:.45;cursor:not-allowed}.actions{display:flex;gap:10px;flex-wrap:wrap}dl{display:grid;grid-template-columns:100px minmax(0,1fr);gap:8px 12px}dd{margin:0;overflow-wrap:anywhere}#job-error{color:#973d2c}table{border-collapse:collapse;width:100%;font-size:14px;table-layout:fixed}th,td{text-align:left;border-bottom:1px solid #e3eaec;padding:8px;overflow-wrap:anywhere}th:first-child{width:46%}td button{padding:6px 9px;font-size:12px}[hidden]{display:none!important}@media(max-width:580px){header{display:block}h1{font-size:27px}main{margin:16px auto}.card{padding:14px}table{font-size:12px}th:first-child{width:40%}}
````

## alternate/server.mjs

````js
import http from 'node:http';
import fs from 'node:fs';
import path from 'node:path';
import {randomUUID} from 'node:crypto';
import {createStore} from './lib/store.mjs';
import {createService} from './lib/service.mjs';
import {createApiHandler} from './functions/api.mjs';
import {createWorkerHandler} from './functions/worker.mjs';
const manual=process.env.QUEUE_MODE==='manual';
const store=createStore(process.env.STORE_FILE || (process.env.STORE_MODE==='memory'?null:path.resolve('.runtime/jobs.json')));
let worker;
const queueEvent=id=>({Records:[{messageId:randomUUID(),body:JSON.stringify({jobId:id})}]});
const enqueue=id=>{if(!manual)setTimeout(()=>worker(queueEvent(id)).catch(e=>console.error('worker error:',e.message)),60);};
const service=createService(store,enqueue,{delay:Number(process.env.WORK_DELAY_MS??120)});
const api=createApiHandler(service);worker=createWorkerHandler(service);
for(const id of service.recover())enqueue(id);
const staticFiles={'/':['index.html','text/html; charset=utf-8'],'/app.js':['app.js','text/javascript; charset=utf-8'],'/style.css':['style.css','text/css; charset=utf-8']};
const send=(res,code,data)=>{res.writeHead(code,{'content-type':'application/json; charset=utf-8','cache-control':'no-store'});res.end(JSON.stringify(data));};
const server=http.createServer(async(req,res)=>{
 try{
  const pathname=new URL(req.url,'http://localhost').pathname;
  if(req.method==='GET'&&staticFiles[pathname]){
   const [file,type]=staticFiles[pathname];res.writeHead(200,{'content-type':type,'cache-control':'no-store'});return res.end(fs.readFileSync(new URL('./public/'+file,import.meta.url)));
  }
  let size=0,body='';
  for await(const piece of req){
   size+=piece.length;if(size>65536)return send(res,413,{error:'Request too large.'});
   body+=piece.toString('utf8');
  }
  // Local-only deterministic queue event injection; disabled in normal mode.
  if(manual&&req.method==='POST'&&pathname==='/_local/queue'){
   let event;try{event=JSON.parse(body);}catch{return send(res,400,{error:'Invalid JSON.'});}
   const outcome=await worker(event);
   return send(res,outcome.results.some(r=>r.statusCode===503)?503:200,outcome);
  }
  const out=await api({version:'2.0',rawPath:pathname,requestContext:{http:{method:req.method}},headers:req.headers,body});
  res.writeHead(out.statusCode,out.headers);res.end(out.body);
 }catch(e){send(res,500,{error:'Unexpected server failure.'});}
});
server.listen(Number(process.env.PORT??4173),'127.0.0.1',()=>console.log('LISTENING http://127.0.0.1:'+server.address().port+' QUEUE_MODE='+(manual?'manual':'auto')));
````

## reference/data/seed.json

````json
{"jobs":[{"id":"seed-001","values":[3,5,8],"simulateFailure":false,"status":"done","attempts":1,"completionCount":1,"result":{"count":3,"sum":16,"min":3,"max":8},"error":null}],"keys":{}}
````

## reference/functions.test.mjs

````js
import test from 'node:test';import assert from 'node:assert/strict';
import {createStore} from './lib/store.mjs';import{createService}from'./lib/service.mjs';import{createApiHandler}from'./functions/api.mjs';import{createWorkerHandler}from'./functions/worker.mjs';
test('API Gateway and queue records run outside HTTP adapter',async()=>{
 const queued=[];const svc=createService(createStore(null),id=>queued.push(id),{delay:1}),api=createApiHandler(svc),worker=createWorkerHandler(svc);
 const r=await api({rawPath:'/api/jobs',requestContext:{http:{method:'POST'}},headers:{'Idempotency-Key':'contract'},body:JSON.stringify({values:[2,3,5],simulateFailure:true})});
 assert.equal(r.statusCode,202);const j=JSON.parse(r.body);assert.deepEqual(queued,[j.id]);
 const event={Records:[{messageId:'m1',body:JSON.stringify({jobId:j.id})}]};
 const fail=await worker(event);assert.deepEqual(fail.batchItemFailures,[{itemIdentifier:'m1'}]);assert.equal(svc.get(j.id).status,'failed');
 svc.retry(j.id);const good=await worker(event);assert.deepEqual(good.batchItemFailures,[]);assert.equal(svc.get(j.id).result.sum,10);
 await worker(event);assert.equal(svc.get(j.id).completionCount,1);
});
````

## reference/functions/api.mjs

````js
import {fail} from '../lib/service.mjs';
const json=(statusCode,data)=>({statusCode,headers:{'content-type':'application/json; charset=utf-8','cache-control':'no-store'},body:JSON.stringify(data)});
export function createApiHandler(service){
 return async event=>{
  try{
   const method=event.requestContext?.http?.method??event.httpMethod;
   const p=event.rawPath??event.path;
   const headers=Object.fromEntries(Object.entries(event.headers??{}).map(([k,v])=>[k.toLowerCase(),v]));
   if(method==='GET'&&p==='/api/jobs')return json(200,{jobs:service.list()});
   if(method==='POST'&&p==='/api/jobs'){
    let payload;try{payload=JSON.parse(event.body??'');}catch{throw fail(400,'Invalid JSON.');}
    return json(202,service.create(payload,headers['idempotency-key']));
   }
   const match=/^\/api\/jobs\/([A-Za-z0-9_-]{1,100})(\/retry)?$/.exec(p);
   if(match&&method==='GET'&&!match[2])return json(200,service.get(match[1]));
   if(match&&method==='POST'&&match[2])return json(202,service.retry(match[1]));
   return json(404,{error:'Route not found.'});
  }catch(e){return json(e.status??500,{error:e.status?e.message:'Unexpected server failure.'});}
 };
}
````

## reference/functions/worker.mjs

````js
export function createWorkerHandler(service){
 return async event=>{
  if(!Array.isArray(event.Records))throw new Error('Queue event requires Records array.');
  const results=await Promise.all(event.Records.map(async (record)=>{
   try{
    const {jobId}=JSON.parse(record.body);
    const {statusCode,job}=await service.consume(jobId);
    return {messageId:record.messageId,statusCode,job};
   }catch(error){return {messageId:record.messageId,statusCode:error.status??400,error:error.status?error.message:'Malformed queue record.'};}
  }));
  return {results,batchItemFailures:results.filter(x=>x.statusCode>=500).map(x=>({itemIdentifier:x.messageId}))};
 };
}
````

## reference/lib/service.mjs

````js
import {randomUUID} from 'node:crypto';
export const fail=(status,message)=>Object.assign(new Error(message),{status});
const find=(s,id)=>{const j=s.jobs.find(x=>x.id===id);if(!j)throw fail(404,'Job not found.');return j;};
const snapshot=j=>({id:j.id,values:j.values,simulateFailure:j.simulateFailure,status:j.status,attempts:j.attempts,completionCount:j.completionCount,result:j.result,error:j.error});
function validate(payload,key){
  if(typeof key!=='string'||!/^[A-Za-z0-9_-]{1,100}$/.test(key))throw fail(400,'Valid Idempotency-Key required.');
  if(!payload||Array.isArray(payload)||typeof payload!=='object')throw fail(400,'Object required.');
  const {values,simulateFailure=false}=payload;
  if(!Array.isArray(values)||values.length<1||values.length>100||values.some(n=>!Number.isInteger(n)||n<0||n>1000000)||typeof simulateFailure!=='boolean')throw fail(400,'Provide 1–100 integers from 0 to 1000000 and a boolean simulateFailure.');
  return {values,simulateFailure};
}
export function createService(store,enqueue,{delay=120}={}){
  const get=id=>store.read(s=>snapshot(find(s,id)));
  const list=()=>store.read(s=>s.jobs.map(snapshot));
  function create(payload,key){
    const input=validate(payload,key);
    const old=store.transaction(s=>{
      const fingerprint=JSON.stringify(input);
      if(Object.hasOwn(s.keys,key)){
        const record=s.keys[key];
        if(record.fingerprint!==fingerprint)throw fail(409,'Idempotency key already used with different content.');
        return {job:snapshot(find(s,record.id)),created:false};
      }
      const j={id:randomUUID(),...input,status:'queued',attempts:0,completionCount:0,result:null,error:null};
      s.jobs.push(j);
      Object.defineProperty(s.keys,key,{value:{id:j.id,fingerprint},enumerable:true,writable:true,configurable:true});
      return {job:snapshot(j),created:true};
    });
    if(old.created)enqueue(old.job.id);
    return old.job;
  }
  function retry(id){
    const r=store.transaction(s=>{
      const j=find(s,id);
      if(j.status==='done'||j.status==='queued'||j.status==='running')return {job:snapshot(j),schedule:false};
      j.status='queued';j.error=null;return {job:snapshot(j),schedule:true};
    });
    if(r.schedule)enqueue(id);return r.job;
  }
  async function consume(id){
    const claim=store.transaction(s=>{
      const j=find(s,id);
      if(j.status!=='queued')return {claimed:false,job:snapshot(j)};
      j.status='running';j.attempts+=1;return {claimed:true,job:snapshot(j)};
    });
    if(!claim.claimed)return {statusCode:200,job:claim.job};
    await new Promise(resolve=>setTimeout(resolve,delay));
    const result=store.transaction(s=>{
      const j=find(s,id);
      // Compare claim generation: a stale delivery may never overwrite a newer attempt.
      if(j.status!=='running'||j.attempts!==claim.job.attempts)return {statusCode:200,job:snapshot(j)};
      if(j.simulateFailure&&j.attempts===1){j.status='failed';j.error='Temporary report worker failure. Please retry.';return {statusCode:503,job:snapshot(j)};}
      const {values}=j;
      j.result={count:values.length,sum:values.reduce((a,b)=>a+b,0),min:Math.min(...values),max:Math.max(...values)};
      j.status='done';j.error=null;j.completionCount+=1;
      return {statusCode:200,job:snapshot(j)};
    });
    return result;
  }
  // Recover jobs interrupted between claim and completion when the local process restarts.
  function recover(){
    return store.transaction(s=>s.jobs.filter(j=>j.status==='queued'||j.status==='running').map(j=>{j.status='queued';return j.id;}));
  }
  return {create,get,list,retry,consume,recover};
}
````

## reference/lib/store.mjs

````js
import fs from 'node:fs';
import path from 'node:path';
const seed=JSON.parse(fs.readFileSync(new URL('../data/seed.json',import.meta.url),'utf8'));
export function createStore(file){
  let state=file && fs.existsSync(file) ? JSON.parse(fs.readFileSync(file,'utf8')) : structuredClone(seed);
  return {
    read(fn){ return structuredClone(fn(state)); },
    transaction(fn){
      const candidate=structuredClone(state);
      const result=fn(candidate);
      if(file){fs.mkdirSync(path.dirname(file),{recursive:true});const tmp=file+'.tmp';fs.writeFileSync(tmp,JSON.stringify(candidate));fs.renameSync(tmp,file);}
      state=candidate;
      return structuredClone(result);
    }
  };
}
````

## reference/package-lock.json

````json
{
  "name": "async-report-training-reference",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "async-report-training-reference",
      "version": "1.0.0",
      "engines": {
        "node": ">=22"
      }
    }
  }
}
````

## reference/package.json

````json
{"name":"async-report-training-reference","version":"1.0.0","private":true,"type":"module","engines":{"node":">=22"},"scripts":{"start":"node server.mjs","test":"node --test functions.test.mjs"}}
````

## reference/public/app.js

````js
const $=id=>document.getElementById(id);
let selected=null,last=null,timer=null,generation=0;
async function call(url,options={}){
 const res=await fetch(url,options);const json=await res.json();if(!res.ok)throw Object.assign(new Error(json.error??('HTTP '+res.status)),{httpStatus:res.status});return json;
}
function show(j){
 $('selected').hidden=true;$('details').hidden=false;
 $('job-id').textContent=j.id;$('job-state').textContent=j.status;$('job-attempts').textContent=j.attempts;
 $('job-result').textContent=j.result?('Total '+j.result.sum+' · Count '+j.result.count+' · Min '+j.result.min+' · Max '+j.result.max):'—';
 $('job-error').textContent=j.error??'';$('retry').hidden=j.status!=='failed';
}
async function refreshHistory(){
 const {jobs}=await call('/api/jobs');const body=$('history');body.replaceChildren();
 for(const j of jobs){
  const tr=document.createElement('tr');
  for(const value of [j.id,j.status,j.result?.sum??'—']){const td=document.createElement('td');td.textContent=value;tr.append(td);}
  const td=document.createElement('td'),button=document.createElement('button');button.textContent='View';button.type='button';button.addEventListener('click',()=>select(j.id));td.append(button);tr.append(td);body.append(tr);
 }
}
async function poll(id,token){
 if(token!==generation)return;
 try{
  const j=await call('/api/jobs/'+encodeURIComponent(id));if(token!==generation)return;show(j);
  if(j.status==='queued'||j.status==='running')timer=setTimeout(()=>poll(id,token),80);
  else await refreshHistory();
 }catch(e){if(token!==generation)return;$('job-error').textContent='Unable to refresh: '+e.message;timer=setTimeout(()=>poll(id,token),500);}
}
function select(id){selected=id;clearTimeout(timer);const token=++generation;poll(id,token);}
function values(){const parts=$('values').value.split(',').map(p=>p.trim());if(parts.some(p=>!/^\d+$/.test(p)))throw new Error('Use comma-separated nonnegative integers.');return parts.map(Number);}
async function submit(repeat){
 const submit=$('submit'),again=$('repeat');submit.disabled=true;again.disabled=true;
 try{
  const payload={values:values(),simulateFailure:$('simulate').checked};
  let key=repeat&&last?last.key:crypto.randomUUID();
  // Preserve the key on ambiguous network failures, and retain it for intentional retries.
  if(!repeat && last?.uncertain && JSON.stringify(last.payload)===JSON.stringify(payload))key=last.key;
  last={key,payload,uncertain:true};
  const j=await call('/api/jobs',{method:'POST',headers:{'content-type':'application/json','idempotency-key':key},body:JSON.stringify(payload)});
  last.uncertain=false;$('message').textContent='Accepted report '+j.id;select(j.id);await refreshHistory();
 }catch(e){if(last&&e.httpStatus!==undefined)last.uncertain=false;$('message').textContent=e.message;}
 finally{submit.disabled=false;again.disabled=!last;}
}
$('create-form').addEventListener('submit',e=>{e.preventDefault();submit(false);});
$('repeat').addEventListener('click',()=>submit(true));
$('retry').addEventListener('click',async()=>{if(!selected)return;const id=selected;$('retry').disabled=true;try{await call('/api/jobs/'+encodeURIComponent(id)+'/retry',{method:'POST'});select(id);}catch(e){$('job-error').textContent=e.message;}finally{$('retry').disabled=false;}});
refreshHistory().catch(e=>$('message').textContent=e.message);
````

## reference/public/index.html

````html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Report queue | Demo workbench</title><link rel="stylesheet" href="/style.css"></head>
<body><main><header><div><span class="eyebrow">DEMO DATA · LOCAL WORKBENCH</span><h1>Report queue</h1><p>Submit a batch of numbers, watch the report progress and recover a temporary worker failure.</p></div><span class="pill">Local simulation</span></header>
<section class="card"><h2>New report</h2><form id="create-form"><label for="values">Values (comma-separated integers)</label><input id="values" value="2, 3, 5" required autocomplete="off"><label class="check"><input id="simulate" type="checkbox"> Simulate one temporary failure</label><div class="actions"><button type="submit" id="submit">Create report</button><button type="button" id="repeat" class="secondary" disabled>Repeat last submission</button></div></form><p id="message" role="status" aria-live="polite">Enter numbers from 0 to 1,000,000.</p></section>
<section class="card"><h2>Selected report</h2><p id="selected">No report selected.</p><dl id="details" hidden><dt>Job ID</dt><dd id="job-id"></dd><dt>Status</dt><dd id="job-state" aria-live="polite"></dd><dt>Attempts</dt><dd id="job-attempts"></dd><dt>Result</dt><dd id="job-result"></dd></dl><p id="job-error" role="alert"></p><button type="button" id="retry" hidden>Retry report</button></section>
<section class="card"><h2>Report history</h2><p>Previously generated reports remain available.</p><table><thead><tr><th>Job ID</th><th>Status</th><th>Total</th><th>Action</th></tr></thead><tbody id="history"></tbody></table></section></main><script type="module" src="/app.js"></script></body></html>
````

## reference/public/style.css

````css
:root{font:16px/1.55 system-ui,sans-serif;color:#1b2834;background:#f2f5f6}*{box-sizing:border-box}main{max-width:890px;margin:32px auto;padding:0 18px}header{display:flex;justify-content:space-between;gap:18px;align-items:start;margin-bottom:22px}h1{font-size:34px;margin:5px 0}h2{font-size:20px;margin-top:0}p{margin:8px 0 14px;color:#516374}.eyebrow{font-weight:700;font-size:12px;letter-spacing:1.5px;color:#17685b}.pill{white-space:nowrap;background:#dff0e9;color:#17685b;padding:5px 12px;border-radius:16px;font-size:13px}.card{background:white;border:1px solid #dbe4e7;border-radius:14px;padding:22px;margin:14px 0}label{display:block;font-weight:600;margin:11px 0}input#values{font:inherit;border:1px solid #b7c7cf;border-radius:8px;width:100%;padding:10px}button{font:inherit;font-weight:600;border:0;border-radius:9px;padding:10px 15px;background:#17685b;color:white;cursor:pointer}button.secondary{background:#e6efed;color:#17483f}button:disabled{opacity:.45;cursor:not-allowed}.actions{display:flex;gap:10px;flex-wrap:wrap}dl{display:grid;grid-template-columns:100px minmax(0,1fr);gap:8px 12px}dd{margin:0;overflow-wrap:anywhere}#job-error{color:#973d2c}table{border-collapse:collapse;width:100%;font-size:14px;table-layout:fixed}th,td{text-align:left;border-bottom:1px solid #e3eaec;padding:8px;overflow-wrap:anywhere}th:first-child{width:46%}td button{padding:6px 9px;font-size:12px}[hidden]{display:none!important}@media(max-width:580px){header{display:block}h1{font-size:27px}main{margin:16px auto}.card{padding:14px}table{font-size:12px}th:first-child{width:40%}}
````

## reference/server.mjs

````js
import http from 'node:http';
import fs from 'node:fs';
import path from 'node:path';
import {randomUUID} from 'node:crypto';
import {createStore} from './lib/store.mjs';
import {createService} from './lib/service.mjs';
import {createApiHandler} from './functions/api.mjs';
import {createWorkerHandler} from './functions/worker.mjs';
const manual=process.env.QUEUE_MODE==='manual';
const store=createStore(process.env.STORE_FILE || (process.env.STORE_MODE==='memory'?null:path.resolve('.runtime/jobs.json')));
let worker;
const queueEvent=id=>({Records:[{messageId:randomUUID(),body:JSON.stringify({jobId:id})}]});
const enqueue=id=>{if(!manual)setTimeout(()=>worker(queueEvent(id)).catch(e=>console.error('worker error:',e.message)),60);};
const service=createService(store,enqueue,{delay:Number(process.env.WORK_DELAY_MS??120)});
const api=createApiHandler(service);worker=createWorkerHandler(service);
for(const id of service.recover())enqueue(id);
const staticFiles={'/':['index.html','text/html; charset=utf-8'],'/app.js':['app.js','text/javascript; charset=utf-8'],'/style.css':['style.css','text/css; charset=utf-8']};
const send=(res,code,data)=>{res.writeHead(code,{'content-type':'application/json; charset=utf-8','cache-control':'no-store'});res.end(JSON.stringify(data));};
const server=http.createServer(async(req,res)=>{
 try{
  const pathname=new URL(req.url,'http://localhost').pathname;
  if(req.method==='GET'&&staticFiles[pathname]){
   const [file,type]=staticFiles[pathname];res.writeHead(200,{'content-type':type,'cache-control':'no-store'});return res.end(fs.readFileSync(new URL('./public/'+file,import.meta.url)));
  }
  let size=0,body='';
  for await(const piece of req){
   size+=piece.length;if(size>65536)return send(res,413,{error:'Request too large.'});
   body+=piece.toString('utf8');
  }
  // Local-only deterministic queue event injection; disabled in normal mode.
  if(manual&&req.method==='POST'&&pathname==='/_local/queue'){
   let event;try{event=JSON.parse(body);}catch{return send(res,400,{error:'Invalid JSON.'});}
   const outcome=await worker(event);
   return send(res,outcome.results.some(r=>r.statusCode===503)?503:200,outcome);
  }
  const out=await api({version:'2.0',rawPath:pathname,requestContext:{http:{method:req.method}},headers:req.headers,body});
  res.writeHead(out.statusCode,out.headers);res.end(out.body);
 }catch(e){send(res,500,{error:'Unexpected server failure.'});}
});
server.listen(Number(process.env.PORT??4173),'127.0.0.1',()=>console.log('LISTENING http://127.0.0.1:'+server.address().port+' QUEUE_MODE='+(manual?'manual':'auto')));
````

## starter/data/seed.json

````json
{"jobs":[{"id":"seed-001","values":[3,5,8],"simulateFailure":false,"status":"done","attempts":1,"completionCount":1,"result":{"count":3,"sum":16,"min":3,"max":8},"error":null}],"keys":{}}
````

## starter/functions.test.mjs

````js
import test from 'node:test';import assert from 'node:assert/strict';
import{createStore}from'./lib/store.mjs';import{createService}from'./lib/service.mjs';import{createApiHandler}from'./functions/api.mjs';
test('existing history and missing job behaviour remain runnable',async()=>{
 const svc=createService(createStore(null),()=>{}),api=createApiHandler(svc);
 const a=await api({rawPath:'/api/jobs',httpMethod:'GET'});assert.equal(a.statusCode,200);assert.equal(JSON.parse(a.body).jobs[0].result.sum,16);
 const b=await api({rawPath:'/api/jobs/missing',httpMethod:'GET'});assert.equal(b.statusCode,404);
});
````

## starter/functions/api.mjs

````js
import {fail} from '../lib/service.mjs';
const json=(statusCode,data)=>({statusCode,headers:{'content-type':'application/json; charset=utf-8','cache-control':'no-store'},body:JSON.stringify(data)});
export function createApiHandler(service){
 return async event=>{
  try{
   const method=event.requestContext?.http?.method??event.httpMethod;
   const p=event.rawPath??event.path;
   const headers=Object.fromEntries(Object.entries(event.headers??{}).map(([k,v])=>[k.toLowerCase(),v]));
   if(method==='GET'&&p==='/api/jobs')return json(200,{jobs:service.list()});
   if(method==='POST'&&p==='/api/jobs'){
    let payload;try{payload=JSON.parse(event.body??'');}catch{throw fail(400,'Invalid JSON.');}
    return json(202,service.create(payload,headers['idempotency-key']));
   }
   const match=/^\/api\/jobs\/([A-Za-z0-9_-]{1,100})(\/retry)?$/.exec(p);
   if(match&&method==='GET'&&!match[2])return json(200,service.get(match[1]));
   if(match&&method==='POST'&&match[2])return json(202,service.retry(match[1]));
   return json(404,{error:'Route not found.'});
  }catch(e){return json(e.status??500,{error:e.status?e.message:'Unexpected server failure.'});}
 };
}
````

## starter/functions/worker.mjs

````js
export function createWorkerHandler(service){
 return async event=>{
  if(!Array.isArray(event.Records))throw new Error('Queue event requires Records array.');
  const results=await Promise.all(event.Records.map(async (record)=>{
   try{
    const {jobId}=JSON.parse(record.body);
    const {statusCode,job}=await service.consume(jobId);
    return {messageId:record.messageId,statusCode,job};
   }catch(error){return {messageId:record.messageId,statusCode:error.status??400,error:error.status?error.message:'Malformed queue record.'};}
  }));
  return {results,batchItemFailures:results.filter(x=>x.statusCode>=500).map(x=>({itemIdentifier:x.messageId}))};
 };
}
````

## starter/lib/service.mjs

````js
export const fail=(status,message)=>Object.assign(new Error(message),{status});
const find=(s,id)=>{const job=s.jobs.find(j=>j.id===id);if(!job)throw fail(404,'Job not found.');return job;};
// Existing history/read path is working. Extend these functions per task.md.
export function createService(store,enqueue,{delay=120}={}){
 const get=id=>store.read(s=>find(s,id));
 const list=()=>store.read(s=>s.jobs);
 function create(payload,key){throw fail(501,'TODO: create and enqueue an idempotent asynchronous report.');}
 function retry(id){get(id);throw fail(501,'TODO: retry failed job safely.');}
 async function consume(id){get(id);throw fail(501,'TODO: claim, process and complete queue event.');}
 function recover(){return [];}
 return {get,list,create,retry,consume,recover};
}
````

## starter/lib/store.mjs

````js
import fs from 'node:fs';
import path from 'node:path';
const seed=JSON.parse(fs.readFileSync(new URL('../data/seed.json',import.meta.url),'utf8'));
export function createStore(file){
  let state=file && fs.existsSync(file) ? JSON.parse(fs.readFileSync(file,'utf8')) : structuredClone(seed);
  return {
    read(fn){ return structuredClone(fn(state)); },
    transaction(fn){
      const candidate=structuredClone(state);
      const result=fn(candidate);
      if(file){fs.mkdirSync(path.dirname(file),{recursive:true});const tmp=file+'.tmp';fs.writeFileSync(tmp,JSON.stringify(candidate));fs.renameSync(tmp,file);}
      state=candidate;
      return structuredClone(result);
    }
  };
}
````

## starter/package-lock.json

````json
{
  "name": "async-report-training-starter",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "async-report-training-starter",
      "version": "1.0.0",
      "engines": {
        "node": ">=22"
      }
    }
  }
}
````

## starter/package.json

````json
{
  "name": "async-report-training-starter",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=22"
  },
  "scripts": {
    "start": "node server.mjs",
    "test": "node --test functions.test.mjs"
  }
}
````

## starter/public/app.js

````js
const $=id=>document.getElementById(id);
async function call(url,options={}){
 const response=await fetch(url,options);const body=await response.json();if(!response.ok)throw new Error(body.error||'HTTP '+response.status);return body;
}
function show(j){
 $('selected').hidden=true;$('details').hidden=false;$('job-id').textContent=j.id;$('job-state').textContent=j.status;
 $('job-attempts').textContent=j.attempts;$('job-result').textContent=j.result?'Total '+j.result.sum:'—';
}
async function refreshHistory(){
 const {jobs}=await call('/api/jobs');const body=$('history');body.replaceChildren();
 for(const j of jobs){
  const row=document.createElement('tr');for(const value of [j.id,j.status,j.result?.sum??'—']){const cell=document.createElement('td');cell.textContent=value;row.append(cell);}
  const td=document.createElement('td'),btn=document.createElement('button');btn.type='button';btn.textContent='View';btn.addEventListener('click',()=>show(j));td.append(btn);row.append(td);body.append(row);
 }
}
$('create-form').addEventListener('submit',e=>{e.preventDefault();$('message').textContent='TODO: wire form submission, status polling and error recovery.';});
refreshHistory().catch(e=>$('message').textContent=e.message);
// TODO: implement client submission, repeat, polling, retry, and regression behaviour.
````

## starter/public/index.html

````html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Report queue | Demo workbench</title><link rel="stylesheet" href="/style.css"></head>
<body><main><header><div><span class="eyebrow">DEMO DATA · LOCAL WORKBENCH</span><h1>Report queue</h1><p>Submit a batch of numbers, watch the report progress and recover a temporary worker failure.</p></div><span class="pill">Local simulation</span></header>
<section class="card"><h2>New report</h2><form id="create-form"><label for="values">Values (comma-separated integers)</label><input id="values" value="2, 3, 5" required autocomplete="off"><label class="check"><input id="simulate" type="checkbox"> Simulate one temporary failure</label><div class="actions"><button type="submit" id="submit">Create report</button><button type="button" id="repeat" class="secondary" disabled>Repeat last submission</button></div></form><p id="message" role="status" aria-live="polite">Enter numbers from 0 to 1,000,000.</p></section>
<section class="card"><h2>Selected report</h2><p id="selected">No report selected.</p><dl id="details" hidden><dt>Job ID</dt><dd id="job-id"></dd><dt>Status</dt><dd id="job-state" aria-live="polite"></dd><dt>Attempts</dt><dd id="job-attempts"></dd><dt>Result</dt><dd id="job-result"></dd></dl><p id="job-error" role="alert"></p><button type="button" id="retry" hidden>Retry report</button></section>
<section class="card"><h2>Report history</h2><p>Previously generated reports remain available.</p><table><thead><tr><th>Job ID</th><th>Status</th><th>Total</th><th>Action</th></tr></thead><tbody id="history"></tbody></table></section></main><script type="module" src="/app.js"></script></body></html>
````

## starter/public/style.css

````css
:root{font:16px/1.55 system-ui,sans-serif;color:#1b2834;background:#f2f5f6}*{box-sizing:border-box}main{max-width:890px;margin:32px auto;padding:0 18px}header{display:flex;justify-content:space-between;gap:18px;align-items:start;margin-bottom:22px}h1{font-size:34px;margin:5px 0}h2{font-size:20px;margin-top:0}p{margin:8px 0 14px;color:#516374}.eyebrow{font-weight:700;font-size:12px;letter-spacing:1.5px;color:#17685b}.pill{white-space:nowrap;background:#dff0e9;color:#17685b;padding:5px 12px;border-radius:16px;font-size:13px}.card{background:white;border:1px solid #dbe4e7;border-radius:14px;padding:22px;margin:14px 0}label{display:block;font-weight:600;margin:11px 0}input#values{font:inherit;border:1px solid #b7c7cf;border-radius:8px;width:100%;padding:10px}button{font:inherit;font-weight:600;border:0;border-radius:9px;padding:10px 15px;background:#17685b;color:white;cursor:pointer}button.secondary{background:#e6efed;color:#17483f}button:disabled{opacity:.45;cursor:not-allowed}.actions{display:flex;gap:10px;flex-wrap:wrap}dl{display:grid;grid-template-columns:100px minmax(0,1fr);gap:8px 12px}dd{margin:0;overflow-wrap:anywhere}#job-error{color:#973d2c}table{border-collapse:collapse;width:100%;font-size:14px;table-layout:fixed}th,td{text-align:left;border-bottom:1px solid #e3eaec;padding:8px;overflow-wrap:anywhere}th:first-child{width:46%}td button{padding:6px 9px;font-size:12px}[hidden]{display:none!important}@media(max-width:580px){header{display:block}h1{font-size:27px}main{margin:16px auto}.card{padding:14px}table{font-size:12px}th:first-child{width:40%}}
````

## starter/server.mjs

````js
import http from 'node:http';
import fs from 'node:fs';
import path from 'node:path';
import {randomUUID} from 'node:crypto';
import {createStore} from './lib/store.mjs';
import {createService} from './lib/service.mjs';
import {createApiHandler} from './functions/api.mjs';
import {createWorkerHandler} from './functions/worker.mjs';
const manual=process.env.QUEUE_MODE==='manual';
const store=createStore(process.env.STORE_FILE || (process.env.STORE_MODE==='memory'?null:path.resolve('.runtime/jobs.json')));
let worker;
const queueEvent=id=>({Records:[{messageId:randomUUID(),body:JSON.stringify({jobId:id})}]});
const enqueue=id=>{if(!manual)setTimeout(()=>worker(queueEvent(id)).catch(e=>console.error('worker error:',e.message)),60);};
const service=createService(store,enqueue,{delay:Number(process.env.WORK_DELAY_MS??120)});
const api=createApiHandler(service);worker=createWorkerHandler(service);
for(const id of service.recover())enqueue(id);
const staticFiles={'/':['index.html','text/html; charset=utf-8'],'/app.js':['app.js','text/javascript; charset=utf-8'],'/style.css':['style.css','text/css; charset=utf-8']};
const send=(res,code,data)=>{res.writeHead(code,{'content-type':'application/json; charset=utf-8','cache-control':'no-store'});res.end(JSON.stringify(data));};
const server=http.createServer(async(req,res)=>{
 try{
  const pathname=new URL(req.url,'http://localhost').pathname;
  if(req.method==='GET'&&staticFiles[pathname]){
   const [file,type]=staticFiles[pathname];res.writeHead(200,{'content-type':type,'cache-control':'no-store'});return res.end(fs.readFileSync(new URL('./public/'+file,import.meta.url)));
  }
  let size=0,body='';
  for await(const piece of req){
   size+=piece.length;if(size>65536)return send(res,413,{error:'Request too large.'});
   body+=piece.toString('utf8');
  }
  // Local-only deterministic queue event injection; disabled in normal mode.
  if(manual&&req.method==='POST'&&pathname==='/_local/queue'){
   let event;try{event=JSON.parse(body);}catch{return send(res,400,{error:'Invalid JSON.'});}
   const outcome=await worker(event);
   return send(res,outcome.results.some(r=>r.statusCode===503)?503:200,outcome);
  }
  const out=await api({version:'2.0',rawPath:pathname,requestContext:{http:{method:req.method}},headers:req.headers,body});
  res.writeHead(out.statusCode,out.headers);res.end(out.body);
 }catch(e){send(res,500,{error:'Unexpected server failure.'});}
});
server.listen(Number(process.env.PORT??4173),'127.0.0.1',()=>console.log('LISTENING http://127.0.0.1:'+server.address().port+' QUEUE_MODE='+(manual?'manual':'auto')));
````

## verifier/mutations.mjs

````js
import {mkdtemp,cp,readFile,writeFile,rm} from 'node:fs/promises';
import {spawnSync} from 'node:child_process';import {tmpdir} from 'node:os';import path from 'node:path';
const reference=path.resolve(process.argv[2]||'reference');
const root=await mkdtemp(path.join(tmpdir(),'report-mutants-'));
const variants=[
 ['missing-idempotency','if(Object.hasOwn(s.keys,key)){','if(false){','V02'],
 ['fixed-result','sum:values.reduce((a,b)=>a+b,0)','sum:10','V07'],
 ['swallowed-failure','if(j.simulateFailure&&j.attempts===1)','if(false)','V08'],
 ['duplicate-side-effect',"if(j.status!=='queued')return {claimed:false,job:snapshot(j)};","if(j.status==='running'||j.status==='failed')return {claimed:false,job:snapshot(j)};",'V09']
];
let rejected=0;
try{
 for(const [name,original,replacement,expected] of variants){
  const dest=path.join(root,name);await cp(reference,dest,{recursive:true,filter:s=>!s.includes('/.runtime')&&!s.includes('/node_modules')});
  const file=path.join(dest,'lib/service.mjs');const s=await readFile(file,'utf8');if(!s.includes(original))throw new Error('Mutation anchor missing: '+name);
  await writeFile(file,s.replace(original,replacement));
  const r=spawnSync(process.execPath,[path.resolve('verifier/verify.mjs'),dest],{encoding:'utf8',timeout:60000});
  console.log('=== '+name+' exit='+r.status+' ===');console.log(r.stdout);if(r.stderr)console.log(r.stderr);
  if(r.status===1&&r.stdout.includes('FAIL '+expected)){console.log('REJECTED '+name+' by '+expected);rejected++;}
  else {console.log('MUTATION NOT PROVEN '+name);process.exitCode=1;}
 }
 console.log('SUMMARY rejected='+rejected+'/'+variants.length);
 if(rejected!==variants.length)process.exitCode=1;
}finally{await rm(root,{recursive:true,force:true});}
````

## verifier/requirements-ui.txt

````text
playwright==1.62.0
````

## verifier/trace.mjs

````js
import {spawn} from 'node:child_process';import {mkdtemp,rm} from 'node:fs/promises';import {tmpdir} from 'node:os';import path from 'node:path';import assert from 'node:assert/strict';
const work=path.resolve(process.argv[2]||'reference'),dir=await mkdtemp(path.join(tmpdir(),'report-trace-'));
const child=spawn(process.execPath,['server.mjs'],{cwd:work,env:{...process.env,PORT:'0',QUEUE_MODE:'manual',STORE_FILE:path.join(dir,'state.json')},stdio:['ignore','pipe','pipe']});
try{
 const base=await new Promise((res,rej)=>{let t='';const timeout=setTimeout(()=>rej(new Error('Startup timed out')),8000);child.stdout.on('data',b=>{t+=b;const m=t.match(/LISTENING (http:\/\/127\.0\.0\.1:\d+)/);if(m){clearTimeout(timeout);console.log(t.trim());res(m[1]);}});child.once('exit',code=>{clearTimeout(timeout);rej(new Error('Server exited '+code));});});
 async function req(method,url,body,key){
  const headers={};if(body!==undefined)headers['content-type']='application/json';if(key)headers['idempotency-key']=key;
  console.log('\n>>> '+method+' '+base+url+' '+JSON.stringify(headers)+(body!==undefined?' '+JSON.stringify(body):''));
  const r=await fetch(base+url,{method,headers,body:body===undefined?undefined:JSON.stringify(body)}),raw=await r.text();console.log('<<< HTTP '+r.status+' '+raw);return{code:r.status,data:JSON.parse(raw)};
 }
 const create=await req('POST','/api/jobs',{values:[4,6,13],simulateFailure:true},'trace-key');assert.equal(create.code,202);
 const id=create.data.id,ev={Records:[{messageId:'trace-first',body:JSON.stringify({jobId:id})}]};
 const repeat=await req('POST','/api/jobs',{values:[4,6,13],simulateFailure:true},'trace-key');assert.equal(repeat.data.id,id);
 assert.equal((await req('POST','/api/jobs',{values:[4,6,14],simulateFailure:true},'trace-key')).code,409);
 assert.equal((await req('GET','/api/jobs/'+id)).data.status,'queued');
 assert.equal((await req('POST','/_local/queue',ev)).code,503);
 assert.equal((await req('GET','/api/jobs/'+id)).data.status,'failed');
 assert.equal((await req('POST','/api/jobs/'+id+'/retry')).code,202);
 assert.equal((await req('POST','/_local/queue',ev)).code,200);
 const done=await req('GET','/api/jobs/'+id);assert.equal(done.data.result.sum,23);assert.equal(done.data.attempts,2);
 await req('POST','/_local/queue',ev);
 assert.deepEqual((await req('GET','/api/jobs/'+id)).data,done.data);
 assert.equal((await req('GET','/api/jobs/missing')).code,404);
 assert.equal((await req('POST','/api/jobs',{values:[-1]},'trace-invalid')).code,400);
 console.log('\nTRACE assertions passed');
}finally{if(child.exitCode===null&&child.signalCode===null){const exit=new Promise(r=>child.once('exit',r));child.kill();await exit;}await rm(dir,{recursive:true,force:true});}
````

## verifier/ui_verify.py

````python
"""Black-box browser checks. Requires playwright and installed Chromium."""
import os, pathlib, re, subprocess, sys, tempfile, time
from playwright.sync_api import sync_playwright, expect
workspace=pathlib.Path(sys.argv[1] if len(sys.argv)>1 else "reference").resolve()
with tempfile.TemporaryDirectory(prefix="report-ui-") as d:
    env={**os.environ,"PORT":"0","QUEUE_MODE":"auto","STORE_FILE":str(pathlib.Path(d)/"state.json"),"WORK_DELAY_MS":"220"}
    proc=subprocess.Popen(["node","server.mjs"],cwd=workspace,env=env,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,text=True)
    try:
        line=proc.stdout.readline().strip()
        print("[server]",line,flush=True)
        base=re.search(r"LISTENING (http://127\.0\.0\.1:\d+)",line).group(1)
        checks=0
        with sync_playwright() as p:
            executable=os.environ.get("CHROMIUM_PATH")
            browser=p.chromium.launch(**({"executable_path":executable} if executable else {}),headless=True)
            page=browser.new_page(viewport={"width":1000,"height":850})
            page.set_default_timeout(5000)
            errors=[]
            page.on("pageerror",lambda err:errors.append(str(err)))
            page.goto(base)
            expect(page.locator("#history")).to_contain_text("seed-001")
            page.locator("#history").get_by_role("button",name="View").click()
            expect(page.locator("#job-result")).to_contain_text("Total 16")
            print("PASS U01 history and existing report view"); checks+=1
            page.locator("#values").fill("4, 7, 11")
            page.get_by_role("button",name="Create report").click()
            expect(page.locator("#job-state")).to_have_text(re.compile("queued|running|done"))
            expect(page.locator("#job-state")).to_have_text("done")
            expect(page.locator("#job-result")).to_contain_text("Total 22")
            id1=page.locator("#job-id").inner_text()
            print("PASS U02 form -> HTTP -> auto queue -> polling -> result"); checks+=1
            page.get_by_role("button",name="Repeat last submission").click()
            expect(page.locator("#job-state")).to_have_text("done")
            expect(page.locator("#job-id")).to_have_text(id1)
            expect(page.locator("#history").get_by_text(id1,exact=True)).to_have_count(1)
            print("PASS U03 repeated submission same report, no duplicated history"); checks+=1
            page.locator("#values").fill("6, 1")
            page.get_by_role("button",name="Repeat last submission").click()
            expect(page.locator("#message")).to_contain_text(re.compile("conflict|different",re.I))
            page.get_by_role("button",name="Create report").click()
            expect(page.locator("#job-result")).to_contain_text("Total 7")
            assert page.locator("#job-id").inner_text()!=id1
            print("PASS U04 old-key conflict displayed; new submission recovers"); checks+=1
            page.locator("#values").fill("-1, 4")
            page.get_by_role("button",name="Create report").click()
            expect(page.locator("#message")).to_contain_text("nonnegative integers")
            print("PASS U05 invalid values display validation feedback"); checks+=1
            page.locator("#values").fill("9, 2, 6")
            page.get_by_label("Simulate one temporary failure").check()
            page.get_by_role("button",name="Create report").click()
            expect(page.locator("#job-state")).to_have_text("failed")
            expect(page.locator("#job-error")).to_contain_text(re.compile("failure",re.I))
            expect(page.get_by_role("button",name="Retry report")).to_be_visible()
            page.get_by_role("button",name="Retry report").click()
            expect(page.locator("#job-state")).to_have_text("done")
            expect(page.locator("#job-result")).to_contain_text("Total 17")
            expect(page.locator("#job-attempts")).to_have_text("2")
            expect(page.get_by_role("button",name="Retry report")).to_be_hidden()
            print("PASS U06 temporary failure -> retry button -> successful report"); checks+=1
            expect(page.locator("#history")).to_contain_text("seed-001")
            expect(page.locator("#history")).to_contain_text(id1)
            expect(page.locator("#history")).to_contain_text("17")
            assert not errors, errors
            print("PASS U07 history regression and no uncaught page errors"); checks+=1
            if os.environ.get("UI_SCREENSHOT"):
                page.screenshot(path=os.environ["UI_SCREENSHOT"],full_page=True)
            browser.close()
        print("SUMMARY pass="+str(checks)+" fail=0 workspace="+workspace.name)
    finally:
        proc.terminate()
        proc.wait(timeout=10)
````

## verifier/verify.mjs

````js
import assert from 'node:assert/strict';import {spawn} from 'node:child_process';
import {mkdtemp,rm} from 'node:fs/promises';import {tmpdir} from 'node:os';import path from 'node:path';
const workspace=path.resolve(process.argv[2]||'reference');const dir=await mkdtemp(path.join(tmpdir(),'report-verifier-'));
let proc,base,passes=0,fails=0;
async function stop(){if(proc&&!proc.killed&&proc.exitCode===null&&proc.signalCode===null){const exited=new Promise(r=>proc.once('exit',r));proc.kill();await exited;}proc=null;}
async function boot(mode='manual'){
 proc=spawn(process.execPath,['server.mjs'],{cwd:workspace,env:{...process.env,PORT:'0',QUEUE_MODE:mode,STORE_FILE:path.join(dir,'jobs.json'),WORK_DELAY_MS:'150'},stdio:['ignore','pipe','pipe']});
 base=await new Promise((resolve,reject)=>{let text='';const timeout=setTimeout(()=>reject(new Error('Startup timeout: '+text)),8000);
 proc.stdout.on('data',x=>{text+=x;const m=text.match(/LISTENING (http:\/\/127\.0\.0\.1:\d+)/);if(m){clearTimeout(timeout);console.log('[server] '+text.trim());resolve(m[1]);}});
 proc.stderr.on('data',x=>{text+=x;});proc.once('error',e=>{clearTimeout(timeout);reject(e);});proc.once('exit',code=>{clearTimeout(timeout);reject(new Error('Server exit '+code+': '+text));});});
}
async function req(method,p,body,key){
 const headers={};if(body!==undefined)headers['content-type']='application/json';if(key!==undefined)headers['idempotency-key']=key;
 const r=await fetch(base+p,{method,headers,body:body===undefined?undefined:JSON.stringify(body),signal:AbortSignal.timeout(5000)});
 const data=r.headers.get('content-type')?.includes('json')?await r.json():await r.text();return {code:r.status,data};
}
async function create(values,key,simulateFailure=false){return req('POST','/api/jobs',{values,simulateFailure},key);}
async function get(id){const r=await req('GET','/api/jobs/'+id);assert.equal(r.code,200);return r.data;}
async function retry(id){return req('POST','/api/jobs/'+id+'/retry');}
const event=(id,suffix='a')=>({Records:[{messageId:'msg-'+suffix,body:JSON.stringify({jobId:id})}]});
async function consume(id,suffix){return req('POST','/_local/queue',event(id,suffix));}
async function check(name,fn){try{await fn();console.log('PASS '+name);passes++;}catch(e){console.log('FAIL '+name+' — '+e.message);fails++;}}
function result(values){return{count:values.length,sum:values.reduce((s,x)=>s+x,0),min:Math.min(...values),max:Math.max(...values)};}
try{
 await boot();
 await check('V01 initial page and history regression',async()=>{
  const page=await req('GET','/');assert.equal(page.code,200);assert.match(page.data,/Report queue/);
  const r=await req('GET','/api/jobs');assert.equal(r.code,200);assert.equal(r.data.jobs.find(x=>x.id==='seed-001').result.sum,16);
 });
 await check('V02 create + queued + same idempotency key returns same job',async()=>{
  const a=await create([2,3,5],'idempotent');assert.equal(a.code,202);assert.equal(a.data.status,'queued');assert.equal(a.data.result,null);
  const b=await create([2,3,5],'idempotent');assert.equal(b.code,202);assert.equal(b.data.id,a.data.id);
  const list=await req('GET','/api/jobs');assert.equal(list.data.jobs.filter(j=>j.id===a.data.id).length,1);
 });
 await check('V03 changed payload with same key conflicts without changing original',async()=>{
  const a=await create([8,2],'conflict');assert.equal(a.code,202);const b=await create([8,3],'conflict');assert.equal(b.code,409);assert.deepEqual((await get(a.data.id)).values,[8,2]);
 });
 await check('V04 validates invalid input, missing key and malformed JSON',async()=>{
  for(const [i,v] of [[],[-1],[1.5],['1'],[1000001],Array(101).fill(1),null].entries()){const x=await create(v,'bad-'+i);assert.equal(x.code,400);}
  assert.equal((await req('POST','/api/jobs',{values:[1],simulateFailure:'false'},'badflag')).code,400);
  assert.equal((await create([1],undefined)).code,400);assert.equal((await create([1],'bad key')).code,400);
  const broken=await fetch(base+'/api/jobs',{method:'POST',headers:{'idempotency-key':'malformed','content-type':'application/json'},body:'{'});assert.equal(broken.status,400);
 });
 await check('V05 unknown job and retry return 404',async()=>{
  assert.equal((await req('GET','/api/jobs/not-found')).code,404);assert.equal((await retry('not-found')).code,404);
 });
 await check('V06 concurrent same-key submissions atomic / distinct keys independent',async()=>{
  const batch=await Promise.all(Array.from({length:20},()=>create([7,4,9],'concurrent')));
  assert(batch.every(r=>r.code===202));assert.equal(new Set(batch.map(r=>r.data.id)).size,1);
  const ids=await Promise.all(Array.from({length:5},(_,i)=>create([i,1],'distinct-'+i)));assert.equal(new Set(ids.map(r=>r.data.id)).size,5);
  const list=await req('GET','/api/jobs');assert.equal(list.data.jobs.filter(j=>j.id===batch[0].data.id).length,1);
 });
 await check('V07 queue event transitions + correct result over varied deterministic inputs',async()=>{
  let seed=171;for(let i=0;i<6;i++){
   const values=Array.from({length:i+2},()=>{seed=(seed*48271)%2147483647;return seed%101;});
   const a=await create(values,'generated-'+i);assert.equal(a.code,202);const proc=consume(a.data.id,'g'+i);
   let seenRunning=false;for(let j=0;j<8;j++){const state=await get(a.data.id);if(state.status==='running'){seenRunning=true;break;}await new Promise(r=>setTimeout(r,10));}
   assert(seenRunning,'running state not observed');const e=await proc;assert.equal(e.code,200);
   const done=await get(a.data.id);assert.equal(done.status,'done');assert.deepEqual(done.result,result(values));assert.equal(done.attempts,1);assert.equal(done.completionCount,1);
  }
 });
 await check('V08 temporary worker failure 503, explicit user retry, recompute and complete',async()=>{
  const a=await create([11,0,4,9],'failure',true);assert.equal(a.code,202);const e=await consume(a.data.id,'fail');assert.equal(e.code,503);
  assert.deepEqual(e.data.batchItemFailures,[{itemIdentifier:'msg-fail'}]);const failed=await get(a.data.id);assert.equal(failed.status,'failed');assert.equal(failed.result,null);assert(failed.error);assert.equal(failed.completionCount,0);
  const retries=await Promise.all([retry(a.data.id),retry(a.data.id)]);assert(retries.every(r=>r.code===202&&r.data.id===a.data.id));
  assert.equal((await consume(a.data.id,'retry')).code,200);const done=await get(a.data.id);
  assert.equal(done.status,'done');assert.deepEqual(done.result,result([11,0,4,9]));assert.equal(done.attempts,2);assert.equal(done.error,null);assert.equal(done.completionCount,1);
 });
 await check('V09 concurrent duplicate queue delivery and completed retry do not duplicate effects',async()=>{
  const a=await create([10,20],'duplicate');assert.equal(a.code,202);
  await Promise.all([consume(a.data.id,'d1'),consume(a.data.id,'d2'),consume(a.data.id,'d3')]);await consume(a.data.id,'d4');
  const done=await get(a.data.id);assert.equal(done.status,'done');assert.equal(done.attempts,1);assert.equal(done.completionCount,1);assert.deepEqual(done.result,result([10,20]));
  assert.equal((await retry(a.data.id)).code,202);await consume(a.data.id,'d5');assert.deepEqual(await get(a.data.id),done);
 });
 await check('V10 prototype-like key behaves normally and is not confused with inherited properties',async()=>{
  const a=await create([9],'__proto__');assert.equal(a.code,202);const b=await create([9],'__proto__');assert.equal(b.data.id,a.data.id);assert.equal((await create([10],'__proto__')).code,409);
 });
 await check('V11 clean restart preserves completed report, seed, and idempotency',async()=>{
  const a=await create([0,18,13],'restart');assert.equal(a.code,202);await consume(a.data.id,'r');const done=await get(a.data.id);assert.equal(done.status,'done');
  await stop();await boot();assert.deepEqual(await get(a.data.id),done);assert.equal((await create([0,18,13],'restart')).data.id,a.data.id);assert.equal((await get('seed-001')).result.sum,16);
 });
 await check('V12 automatic queue mode and bounded local completion',async()=>{
  await stop();await boot('auto');const start=performance.now();const a=await create([7,13,2],'auto');assert.equal(a.code,202);
  let j;do{j=await get(a.data.id);if(j.status==='done')break;await new Promise(r=>setTimeout(r,25));}while(performance.now()-start<3000);
  assert.equal(j.status,'done');assert.deepEqual(j.result,result([7,13,2]));console.log('  auto completion ms='+Math.round(performance.now()-start));
 });
 await check('V13 regression after failure: history and selected result remain available',async()=>{
  const r=await req('GET','/api/jobs');assert.equal(r.code,200);assert.equal(r.data.jobs.find(j=>j.id==='seed-001').result.sum,16);assert(r.data.jobs.some(j=>j.result?.sum===24&&j.attempts===2));
 });
}catch(e){console.log('FATAL '+e.stack);fails++;}
finally{await stop();await rm(dir,{recursive:true,force:true});}
console.log('SUMMARY pass='+passes+' fail='+fails+' workspace='+path.basename(workspace));process.exitCode=fails?1:0;
````


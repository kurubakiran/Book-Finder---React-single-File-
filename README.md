import React, { useEffect, useState, useRef } from "react";
{selected && selected.type === "favs" && (
<div style={styles.drawer} onClick={() => setSelected(null)}>
<div style={styles.drawerContent} onClick={(e) => e.stopPropagation()}>
<button style={styles.closeBtn} onClick={() => setSelected(null)}>Close</button>
<h2>Favorites ({favorites.length})</h2>
{favorites.length === 0 && <p>No favorites yet — add some from the results.</p>}
<ul style={{paddingLeft:0, listStyle:'none'}}>
{favorites.map((f) => (
<li key={f.key} style={{display:'flex',gap:12,alignItems:'center',padding:'8px 0',borderBottom:'1px solid #eee'}}>
{f.cover_i ? <img src={coverUrl(f.cover_i)} alt="cv" style={{width:48,height:72,objectFit:'cover',borderRadius:4}}/> : <div style={{width:48,height:72,display:'flex',alignItems:'center',justifyContent:'center',background:'#f4f4f4',borderRadius:4}}>—</div>}
<div style={{flex:1}}>
<div style={{fontWeight:700}}>{f.title}</div>
<div style={{fontSize:12,color:'#555'}}>{f.author_name.join(', ')}</div>
</div>
<div>
<button style={styles.btn} onClick={() => setSelected({type:'details', book:f})}>Open</button>
<button style={styles.btnAlt} onClick={() => toggleFavorite(f)}>Remove</button>
</div>
</li>
))}
</ul>
</div>
</div>
)}


<footer style={styles.footer}>Made for the take-home challenge — Open Library API</footer>
</div>
);
}


const styles = {
page: {fontFamily: 'Inter, system-ui, -apple-system, Roboto, "Helvetica Neue", Arial', padding:14, background:'#fafafa', minHeight:'100vh', color:'#111'},
header: {textAlign:'left', marginBottom:12},
title: {margin:0, fontSize:22},
subtitle: {margin:0, color:'#555', fontSize:13},
container: {display:'grid', gridTemplateColumns:'1fr 320px', gap:18, alignItems:'start', marginTop:12},
searchSection: {background:'#fff', padding:14, borderRadius:10, boxShadow:'0 1px 3px rgba(0,0,0,0.06)'} ,
side: {background:'#fff', padding:14, borderRadius:10, boxShadow:'0 1px 3px rgba(0,0,0,0.06)'} ,
label: {fontSize:13, color:'#333'},
searchRow: {display:'flex', gap:8, marginTop:8},
input: {flex:1, padding:'10px 12px', borderRadius:8, border:'1px solid #ddd', outline:'none'},
clearBtn: {padding:'8px 10px', borderRadius:8, border:'1px solid #ddd', background:'#fff', cursor:'pointer'},
infoRow: {display:'flex', justifyContent:'space-between', marginTop:8, alignItems:'center'},
favToggle: {background:'#f3f4f6', border:'1px solid #e5e7eb', padding:'6px 10px', borderRadius:8, cursor:'pointer'},
resultsArea: {marginTop:12},
message: {padding:12, background:'#fff7ed', border:'1px solid #ffe4b5', borderRadius:8},
grid: {display:'grid', gridTemplateColumns:'repeat(auto-fill,minmax(180px,1fr))', gap:12, padding:0, listStyle:'none', margin:0},
card: {background:'#fff', borderRadius:10, overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.04)', display:'flex', flexDirection:'column'},
cardTop: {height:200, display:'flex', alignItems:'center', justifyContent:'center', background:'#fafafa'},
cover: {maxWidth:'100%', maxHeight:'100%', objectFit:'cover', borderRadius:4},
noCover: {fontSize:12, color:'#777'},
cardBody: {padding:10, display:'flex', flexDirection:'column', gap:6, flex:1},
cardTitle: {fontWeight:700, fontSize:14},
cardAuthor: {fontSize:12, color:'#555'},
cardMeta: {fontSize:12, color:'#777'},
cardActions: {marginTop:'auto', display:'flex', gap:8},
btn: {padding:'6px 8px', borderRadius:8, border:'1px solid #e5e7eb', background:'#fff', cursor:'pointer'},
btnAlt: {padding:'6px 8px', borderRadius:8, border:'1px solid #e5e7eb', background:'#f8fafc', cursor:'pointer'},
drawer: {position:'fixed', inset:0, background:'rgba(0,0,0,0.35)', display:'flex', alignItems:'center', justifyContent:'center', zIndex:40},
drawerContent: {background:'#fff', padding:18, borderRadius:10, width:'min(720px,94%)', maxHeight:'90vh', overflow:'auto', position:'relative'},
closeBtn: {position:'absolute', right:12, top:12, border:'none', background:'transparent', cursor:'pointer'},
footer: {marginTop:18, textAlign:'center', color:'#666', fontSize:13}
};
